# n8n-hubspot-inbound-chat-bot-handoff-transcript-summarizer

Captures abandoned or human-escalated HubSpot live-chat and AI-bot conversations, scrubs sensitive PII before LLM inference, extracts structured buyer intent and technical questions, and creates a pre-enriched callback task for the assigned SDR in HubSpot CRM.

```text
+-----------------------+     +-----------------------+
| HubSpot Chat Webhook  |     | 5-Min Idle Sweeper    |
+-----------+-----------+     +-----------+-----------+
            |                             |
            +--------------+--------------+
                           |
                           v
          +--------------------------------+
          | Normalize Config & Filter      |
          | (Escalated or Idle > N mins)   |
          +----------------+---------------+
                           |
             +-------------+-------------+
             |                           |
             v                           v
+-------------------------+   +-------------------------+
| GET Thread Metadata v3  |   | GET Thread Messages v3  |
+------------+------------+   +------------+------------+
             |                           |
             +-------------+-------------+
                           |
                           v
          +--------------------------------+
          | Chronological Sort, PII Scrub  |
          | & Static-Data Dedupe Check     |
          +----------------+---------------+
                           |
                           v
          +--------------------------------+
          | Enrich Contact, Company & Deal |
          | + Resolve Assigned SDR Owner   |
          +----------------+---------------+
                           |
                           v
          +--------------------------------+
          | LLM Intent & Tech Extractor    |
          | (Strict JSON + Safe Fallback)  |
          +----------------+---------------+
                           |
                           v
          +--------------------------------+
          | Safety Gate                    |
          | (SANDBOX_MODE / DRY_RUN Check) |
          +-------+----------------+-------+
                  |                |
        [False/False]        [True (Default)]
                  |                |
                  v                v
   +---------------------------+  +---------------------------+
   | POST CRM Task v3          |  | Log Simulated Payload     |
   | + Slack SDR Alert         |  | (Zero CRM/Slack Writes)   |
   | + Commit Dedupe Key       |  |                           |
   +---------------------------+  +---------------------------+
```

```mermaid
flowchart TD
    A["HubSpot Chat Webhook"] --> C["Normalize Config and Trigger Payload"]
    B["Abandoned Thread Sweeper 5m"] --> C
    C --> D{"Route: Webhook vs Sweeper"}
    D -- "Webhook" --> E["Respond 200 OK to Webhook"]
    D -- "Webhook" --> F["Filter Eligible Handoff or Abandoned Threads"]
    D -- "Sweeper" --> G["Fetch Open Threads Sweeper"]
    G --> F
    F --> H["Get Thread Metadata"]
    F --> I["Get Thread Messages"]
    H --> J["Merge Thread and Messages"]
    I --> J
    J --> K["Build Sanitized Transcript and Dedupe Check"]
    K --> L{"Has Associated Contact"}
    L -- "Yes" --> M["Enrich Contact and Associations"]
    L -- "No" --> N["Resolve SDR Owner and CRM Context"]
    M --> N
    N --> O["LLM Summarize Intent and Tech Questions"]
    O --> P["Build Enriched HubSpot Task Payload"]
    P --> Q{"Safety Gate: Production Write Allowed"}
    Q -- "Yes" --> R["Create HubSpot Callback Task"]
    R --> S["Post SDR Handoff Alert to Slack"]
    S --> T["Commit Idempotency Ledger"]
    Q -- "No" --> U["Sandbox or Dry-Run Audit Output"]
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

High-intent prospects frequently trigger a live-chat or AI-bot handoff, ask technical architecture questions, and leave the browser before a human SDR joins the thread. Standard HubSpot notifications either alert reps with no context or force reps to read 30+ bot messages manually before dialing.

| Engineering Concern | Failure Mode in Naive Workflows | Architectural Solution in This Workflow |
| :--- | :--- | :--- |
| **Dual Ingestion Reliability** | Relying solely on webhooks misses threads where a visitor simply closes the tab after a bot prompt without firing a handoff property update. | Combines real-time `HubSpot Chat Webhook` ingestion with a `5-minute Abandoned Thread Sweeper` polling open, unassigned threads idle past `ABANDONMENT_THRESHOLD_MINUTES`. |
| **Idempotency & Deduplication** | Multiple webhook events (`newMessage` + `propertyChange`) or overlapping sweeper runs create duplicate CRM tasks for the same conversation. | Computes a composite `dedupeKey` (`threadId::lastMessageId`) checked against `$getWorkflowStaticData('global')` with a 7-day rolling retention window. |
| **PII & Secret Exposure to LLM** | Raw chat transcripts often contain visitor emails, phone numbers, SSNs, or pasted API keys that should not be transmitted to external LLM APIs. | `Build Sanitized Transcript & Dedupe Check` runs regex redaction (`[REDACTED_EMAIL]`, `[REDACTED_PHONE]`, `[REDACTED_SSN]`, `[REDACTED_SECRET]`) prior to LLM inference. |
| **Production Write Safety** | Importing and activating a workflow immediately mutates live HubSpot tasks and floods SDR Slack channels. | Ships with `SANDBOX_MODE=true` and `DRY_RUN=true` defaults. All production mutations sit behind `Safety Gate: Production Write Allowed?`. |
| **LLM Schema Drift & Outages** | Malformed JSON or OpenAI 429/5xx errors abort the workflow and drop high-intent leads silently. | Uses `response_format: { type: "json_object" }`, `onError: "continueRegularOutput"`, and a deterministic fallback task template so the SDR still receives a callback task. |
| **Association Integrity** | Orphaned HubSpot tasks not linked to the Contact, Company, or Deal disappear from rep queues and attribution reports. | Resolves and attaches HubSpot v3 association type IDs (`204` Contact, `192` Company, `216` Deal) directly inside `POST /crm/v3/objects/tasks`. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### Stage 1: Ingestion & Configuration Normalization
- **`HubSpot Chat Webhook` (`POST /webhook/hubspot-chat-handoff`)**: Accepts incoming HubSpot App webhook batches (`conversation.newMessage`, `conversation.propertyChange`) and immediately acknowledges with `200 OK` via `Respond 200 OK to Webhook` to prevent HubSpot webhook retry storms.
- **`Abandoned Thread Sweeper (5m)`**: Scheduled trigger running every 5 minutes to catch conversations abandoned mid-bot flow where no explicit escalation event fired.
- **`Normalize Config & Trigger Payload`**: Reads `$env` parameters, coerces booleans safely (`SANDBOX_MODE` and `DRY_RUN` default to `true`), and normalizes webhook arrays versus scheduled runs.

### Stage 2: Candidate Filtering & Thread Hydration
- **`Fetch Open Threads (Sweeper)`**: Queries `GET /conversations/v3/conversations/threads?threadStatus=OPEN&limit=25&sort=-latestMessageTimestamp`.
- **`Filter Eligible Handoff / Abandoned Threads`**: Filters webhook events for `status`, `assignedTo`, or `botHandoffStatus` changes, or sweeper threads that are unassigned and idle longer than `ABANDONMENT_THRESHOLD_MINUTES`. Deduplicates thread IDs within the execution batch.
- **`Get Thread Metadata` & `Get Thread Messages`**: Executes parallel `GET` calls to retrieve channel metadata, `associatedContactId`, `assignedTo`, and up to `MAX_TRANSCRIPT_MESSAGES` chronological messages.

### Stage 3: Chronological Assembly, PII Scrubbing & Deduplication
- **`Merge Thread & Messages`**: Combines thread metadata and message arrays by position.
- **`Build Sanitized Transcript & Dedupe Check`**:
  1. Filters for `MESSAGE` and `WELCOME_MESSAGE` records and sorts ascending by `createdAt`.
  2. Verifies the thread is `OPEN` and either the last message came from a visitor (`V-*`) or an explicit bot handoff occurred.
  3. Checks `$getWorkflowStaticData('global').processedThreads` for `threadId::lastMessageId`.
  4. Scrubs PII and credentials before formatting `[timestamp] ROLE: text` lines.

### Stage 4: CRM Enrichment & Owner Resolution
- **`Has Associated Contact?` & `Enrich Contact & Associations`**: Fetches `firstname`, `lastname`, `email`, `phone`, `company`, `jobtitle`, `lifecyclestage`, `hubspot_owner_id`, `hs_lead_status`, plus associated `companies` and `deals`.
- **`Resolve SDR Owner & CRM Context`**: Prioritizes `contact.hubspot_owner_id`, falls back to `thread.assignedTo`, and finally falls back to `HUBSPOT_FALLBACK_OWNER_ID`. Handles anonymous visitors gracefully when `associatedContactId` is empty.

### Stage 5: LLM Summarization & Payload Construction
- **`LLM Summarize Intent & Tech Questions`**: Calls `POST https://api.openai.com/v1/chat/completions` with `temperature: 0.1` and strict JSON output enforcement.
- **`Build Enriched HubSpot Task Payload`**: Validates LLM JSON fields, applies deterministic fallback copy if the LLM call errored or returned invalid JSON, formats the structured SDR handoff brief, and constructs the HubSpot CRM v3 Task payload with association mappings.

### Stage 6: Safety Gate, Production Mutations & Ledger Commit
- **`Safety Gate: Production Write Allowed?`**: Evaluates `sandboxMode === false && dryRun === false`.
  - **False (Default)**: Routes to `Sandbox / Dry-Run Audit Output`, emitting the complete simulated HubSpot Task payload and LLM extraction without mutating external systems.
  - **True (Production)**: Creates the task via `POST /crm/v3/objects/tasks`, posts a Block Kit alert via `POST https://slack.com/api/chat.postMessage`, and writes the `dedupeKey` into static data via `Commit Idempotency Ledger`.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime
- **n8n**: Version `1.50.0` or higher (self-hosted or n8n Cloud).
- **Node Settings**: Ensure `$env` access is enabled in your n8n instance (`N8N_BLOCK_ENV_ACCESS_IN_NODE=false` on self-hosted deployments).

### HubSpot Private App Scopes
Create a HubSpot Private App (or OAuth App for webhook subscriptions) with the following minimum scopes:

| Scope | Access Type | Purpose |
| :--- | :--- | :--- |
| `conversations.read` | Read | Read conversation threads, status, assignment, and message transcripts. |
| `crm.objects.contacts.read` | Read | Retrieve visitor contact properties, lifecycle stage, and owner assignment. |
| `crm.objects.companies.read` | Read | Resolve associated company IDs for task association. |
| `crm.objects.deals.read` | Read | Resolve associated open deal IDs for task association. |
| `crm.objects.owners.read` | Read | Validate SDR owner IDs in HubSpot. |
| `crm.objects.tasks.write` | Write | Create pre-enriched callback tasks (`POST /crm/v3/objects/tasks`). |

### External Credentials Required in n8n
1. **HubSpot App Token (`hubspotAppToken`)**: Mapped to `YOUR_HUBSPOT_CREDENTIAL`.
2. **OpenAI API (`openAiApi`)**: Mapped to `YOUR_OPENAI_CREDENTIAL` (or compatible endpoint).
3. **Slack API (`slackApi`)**: Mapped to `YOUR_SLACK_CREDENTIAL` with `chat:write` scope and invited to `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Phase 1: Import & Configure Safe Defaults
1. Copy `.env.example` to `.env` and populate your non-production/staging identifiers (`HUBSPOT_FALLBACK_OWNER_ID`, `SLACK_ALERT_CHANNEL`). Keep `SANDBOX_MODE=true` and `DRY_RUN=true`.
2. Import `workflow.json` into n8n via **Workflows > Import from File**.
3. Bind your n8n credentials to the placeholder slots (`YOUR_HUBSPOT_CREDENTIAL`, `YOUR_OPENAI_CREDENTIAL`, `YOUR_SLACK_CREDENTIAL`).

### Phase 2: Sandbox Simulation (Zero CRM Writes)
1. Activate the workflow in n8n while `SANDBOX_MODE=true` and `DRY_RUN=true`.
2. Send a synthetic test payload to your n8n test webhook URL using a `zzz_TEST_` contact in your HubSpot developer sandbox:

```bash
curl -X POST "https://your-n8n-instance.example/webhook-test/hubspot-chat-handoff" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "objectId": "100000001",
      "subscriptionType": "conversation.propertyChange",
      "propertyName": "botHandoffStatus",
      "propertyValue": "ESCALATED"
    }
  ]'
```

3. Inspect the output of **`Sandbox / Dry-Run Audit Output`**. Verify:
   - PII in the transcript was replaced with `[REDACTED_*]` tokens.
   - `summary.buyer_intent_score`, `summary.urgency_tier`, and `summary.technical_questions` accurately reflect the conversation.
   - `simulatedHubspotTaskPayload.properties.hubspot_owner_id` resolves to the expected SDR owner ID.

### Phase 3: Staged Production Cutover
1. Configure your HubSpot App webhook subscription to point to `https://your-n8n-instance.example/webhook/hubspot-chat-handoff` for `conversation.newMessage` and `conversation.propertyChange`.
2. Set `SANDBOX_MODE=false` and keep `DRY_RUN=true` for 24 hours to observe live production thread matching without creating tasks.
3. Once verified, set `DRY_RUN=false` to enable live HubSpot task creation and Slack SDR alerts.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | Boolean | `true` | Master safety switch. When `true`, blocks all CRM writes and Slack messages and routes to `Sandbox / Dry-Run Audit Output`. |
| `DRY_RUN` | Boolean | `true` | Secondary execution gate. Runs full read hydration and LLM summarization against live data without executing `POST` mutations. |
| `ABANDONMENT_THRESHOLD_MINUTES` | Integer | `5` | Minimum idle duration (in minutes) before the 5-minute sweeper flags an open, unassigned thread as abandoned. |
| `MAX_TRANSCRIPT_MESSAGES` | Integer | `40` | Maximum number of historical messages fetched per thread (`limit` query param on Conversations v3 API). |
| `HUBSPOT_FALLBACK_OWNER_ID` | String | `YOUR_FALLBACK_OWNER_ID` | HubSpot Owner ID assigned to the callback task when neither the Contact nor the Chat Thread has an owner. |
| `TASK_DUE_OFFSET_MINUTES` | Integer | `30` | Minutes added to execution time to calculate `hs_timestamp` (task due date/time). |
| `LLM_MODEL` | String | `gpt-4o-mini` | OpenAI-compatible chat completion model used for structured intent extraction. |
| `LLM_TEMPERATURE` | Float | `0.1` | Sampling temperature for deterministic JSON schema adherence. |
| `REDACT_PII_BEFORE_LLM` | Boolean | `true` | Enables regex scrubbing of emails, phone numbers, SSNs, and API tokens prior to sending transcripts to the LLM. |
| `SANDBOX_TEST_PREFIX` | String | `zzz_TEST_` | Prefix used to identify synthetic test contacts during sandbox validation runs. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name or channel ID for real-time SDR handoff notifications. |

---

## Data / Payload / Field / Assertion Reference

### LLM Output JSON Contract
The `LLM Summarize Intent & Tech Questions` node enforces the following JSON schema via `response_format: { type: "json_object" }`:

```json
{
  "intent_summary": "Prospect evaluating enterprise API rate limits and HubSpot bi-directional sync for a 45-seat sales team.",
  "buyer_intent_score": 86,
  "urgency_tier": "HIGH",
  "technical_questions": [
    "Does the webhook sync support custom objects in HubSpot Enterprise?",
    "What is the burst rate limit per 10 seconds?"
  ],
  "product_interest": [
    "Enterprise CRM Sync",
    "Custom Object API"
  ],
  "recommended_callback_opener": "Hi Alex, I saw you were asking our chat assistant about HubSpot custom object sync and burst rate limits for your 45-seat team.",
  "objections_or_blockers": [
    "Needs SOC 2 Type II documentation before security review"
  ]
}
```

### HubSpot CRM v3 Task Payload & Association Mapping

| Target Field / Path | Value / Expression | Notes |
| :--- | :--- | :--- |
| `properties.hs_task_subject` | `[Chat Handoff - {URGENCY}] Callback: {Name} ({Company})` | Scannable subject line in SDR task queues. |
| `properties.hs_task_body` | Structured plain-text brief | Contains intent score, summary, technical questions, opener, and `threadId`. |
| `properties.hs_timestamp` | Epoch milliseconds (`now + TASK_DUE_OFFSET_MINUTES`) | Sets SLA due time for the callback. |
| `properties.hs_task_status` | `"NOT_STARTED"` | Initializes task as open in SDR queue. |
| `properties.hs_task_priority` | `"HIGH"`, `"MEDIUM"`, or `"LOW"` | Mapped directly from LLM `urgency_tier`. |
| `properties.hs_task_type` | `"CALL"` | Categorizes engagement as an outbound callback. |
| `properties.hubspot_owner_id` | Resolved SDR Owner ID | Priority: Contact Owner > Thread Agent > Fallback Owner. |
| `associations[].associationTypeId` | `204` (Contact), `192` (Company), `216` (Deal) | Standard HubSpot-defined Task-to-Object association IDs. |

---

## Error Handling, Rate Limits & Edge Cases

- **HTTP Retries & Backoff**: All HubSpot, OpenAI, and Slack HTTP Request nodes are configured with `maxTries: 3` and `waitBetweenTries: 2000` (2 seconds) with a `15000ms`–`25000ms` timeout to absorb transient `429 Too Many Requests` and `502/503` gateway errors.
- **LLM Graceful Degradation**: `LLM Summarize Intent & Tech Questions` uses `onError: "continueRegularOutput"`. If OpenAI times out or returns unparseable text, `Build Enriched HubSpot Task Payload` catches the exception, flags `llm_fallback_used: true`, and still creates a valid callback task directing the SDR to the HubSpot thread ID.
- **Slack Non-Blocking Failure**: `Post SDR Handoff Alert to Slack` uses `onError: "continueRegularOutput"` so a Slack outage never prevents `Commit Idempotency Ledger` from recording the already-created HubSpot task.
- **Anonymous Website Visitors**: If a visitor abandons chat before providing an email address (`associatedContactId` is empty), `Has Associated Contact?` bypasses Contact enrichment and creates an unassociated callback task assigned to `HUBSPOT_FALLBACK_OWNER_ID` with the visitor's transcript context.
- **Static Data Bloat Prevention**: `Commit Idempotency Ledger` automatically prunes `processedThreads` entries older than 7 days on every write execution.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Workflow executes successfully, but no task appears in HubSpot. | `SANDBOX_MODE` or `DRY_RUN` is still set to `true`. | Check `Sandbox / Dry-Run Audit Output`. Set both `SANDBOX_MODE=false` and `DRY_RUN=false` in `.env` when ready for production writes. |
| HubSpot returns `403 Forbidden` on `Get Thread Metadata`. | Missing `conversations.read` scope on the Private App token. | Add `conversations.read` to your HubSpot Private App scopes and regenerate/re-bind the credential. |
| HubSpot returns `400 Bad Request` on `Create HubSpot Callback Task`. | Invalid `hubspot_owner_id` or deactivated user ID in `HUBSPOT_FALLBACK_OWNER_ID`. | Verify the owner ID via `GET /crm/v3/owners` and ensure the user is active with Sales/Service seat permissions. |
| Duplicate tasks created during rapid testing. | Testing with different `lastMessage.id` values or resetting workflow static data. | Expected behavior when a new visitor message arrives on an open thread; in production, `threadId::lastMessageId` blocks duplicates for the same message state. |
| `$env` variables evaluate as `undefined` in Code nodes. | Self-hosted n8n has environment variable access blocked by default. | Set `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` in your n8n server environment and restart n8n. |

---

## Repository Layout

```text
n8n-hubspot-inbound-chat-bot-handoff-transcript-summarizer/
├── workflow.json                         # Complete importable n8n workflow definition
├── README.md                             # Full architectural, setup, and operational documentation
├── DISCLAIMER.md                         # Standalone liability limitation and CRM automation risk notice
├── LICENSE                               # MIT License (2026 dhRobin Systems)
├── CHANGELOG.md                          # Version history following Keep a Changelog format
├── .env.example                          # Safe environment variable template with placeholders
├── .gitignore                            # Ignore rules for secrets, local env files, and test logs
└── examples/
    ├── 01-sanitized-transcript.txt       # Example chronological transcript after PII scrubbing
    ├── 02-llm-intent-summary.json        # Example structured JSON returned by the LLM node
    └── 03-hubspot-task-payload.json      # Example HubSpot CRM v3 callback task creation payload
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-inbound-chat-bot-handoff-transcript-summarizer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.

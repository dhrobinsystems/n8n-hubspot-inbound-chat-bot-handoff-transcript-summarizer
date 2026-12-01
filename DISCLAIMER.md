# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-inbound-chat-bot-handoff-transcript-summarizer`  
**Copyright:** © 2026 dhRobin Systems

Use at your own risk. The code, workflows, JSON definitions, prompts, and documentation provided in this repository are supplied strictly for educational, reference, and architectural demonstration purposes.

## 1. No Warranty & Limitation of Liability

THE SOFTWARE AND WORKFLOW CONFIGURATIONS ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR, CONTRIBUTORS, OR DHROBIN SYSTEMS BE LIABLE FOR ANY CLAIM, DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, WITHOUT LIMITATION, LOSS OF REVENUE, LOSS OF LEADS, CORRUPTED CRM RECORDS, API OVERAGE CHARGES, OR BUSINESS INTERRUPTION) ARISING IN ANY WAY OUT OF THE USE, MISUSE, OR INABILITY TO USE THIS REPOSITORY, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## 2. CRM Mutation, Lead Routing & Notification Risks

Automated Revenue Operations workflows interact directly with live customer records, sales rep task queues, and real-time messaging channels. Improper configuration can cause severe operational disruption, including:

- **Duplicate or Spam Tasks:** Disabling or clearing n8n static data deduplication keys, or misconfiguring webhook subscriptions, may generate duplicate callback tasks across SDR queues.
- **Mis-Routed Leads & SLA Breaches:** Incorrect `HUBSPOT_FALLBACK_OWNER_ID` values, missing HubSpot owner permissions, or misconfigured `TASK_DUE_OFFSET_MINUTES` settings can assign leads to inactive users or distort SLA reporting.
- **API Rate-Limit Exhaustion:** Lowering the sweeper interval below recommended thresholds or increasing `MAX_TRANSCRIPT_MESSAGES` on high-volume portals may trigger HubSpot (`429`) or OpenAI rate limits.
- **Slack Channel Flooding:** Connecting `DRY_RUN=false` and `SANDBOX_MODE=false` to a busy live chat inbox without filtering test or spam conversations may flood SDR Slack channels.

Always validate end-to-end execution with `SANDBOX_MODE=true` and `DRY_RUN=true` against a HubSpot Developer Sandbox before enabling production writes.

## 3. Third-Party LLM & Data Privacy Compliance

This workflow transmits conversation transcripts to a third-party Large Language Model (LLM) API for summarization. While a regex-based PII redaction step (`REDACT_PII_BEFORE_LLM=true`) is included to mask common patterns (emails, phone numbers, SSNs, and API tokens), regex redaction cannot guarantee 100% removal of all sensitive personal or proprietary information shared in free-text chat.

You are solely responsible for:
1. Ensuring your use of LLM providers complies with your organization's Data Processing Agreements (DPAs), zero-data-retention policies, and regional privacy statutes (including GDPR, CCPA/CPRA, PIPEDA, and CASL).
2. Obtaining appropriate visitor consent and maintaining accurate privacy disclosures on your live-chat widget.
3. Complying with all applicable employment and workplace-monitoring regulations when generating rep-level task assignments or SLA alerts.
4. Adhering to the API Terms of Service and Acceptable Use Policies of HubSpot, OpenAI, Slack, and n8n.
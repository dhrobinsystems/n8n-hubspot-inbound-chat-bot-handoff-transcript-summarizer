# Changelog

All notable changes to `n8n-hubspot-inbound-chat-bot-handoff-transcript-summarizer` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- **Dual-Trigger Ingestion:** Real-time HubSpot Conversations webhook listener (`POST /webhook/hubspot-chat-handoff`) paired with a 5-minute `Abandoned Thread Sweeper` for idle, unassigned chat sessions.
- **Safety-First Execution Gates:** Default `SANDBOX_MODE=true` and `DRY_RUN=true` guards preventing unintended HubSpot CRM mutations or Slack notifications on initial import.
- **PII & Secret Redaction:** Pre-LLM regex scrubbing layer masking emails, phone numbers, SSNs, and bearer/API tokens before external model inference.
- **Structured LLM Intent Extraction:** OpenAI-compatible JSON-mode prompt extracting `intent_summary`, `buyer_intent_score`, `urgency_tier`, `technical_questions`, `product_interest`, `recommended_callback_opener`, and `objections_or_blockers` with deterministic fallback handling.
- **CRM Enrichment & Multi-Object Task Creation:** Resolves Contact owner assignment, associates HubSpot v3 Callback Tasks (`CALL`) with Contact (`204`), Company (`192`), and Deal (`216`) records, and posts Block Kit alerts to Slack.
- **Rolling Idempotency Ledger:** Static-data deduplication keyed by `threadId::lastMessageId` with automatic 7-day pruning.
# Sample Execution Output & Payloads

This document illustrates an end-to-end execution trace for a synthetic test prospect (`zzz_TEST_Jordan_Mercer`) who escalated an AI-bot chat session and abandoned before a live SDR connected.

---

## 1. Incoming Webhook Event (HubSpot Conversations)

```json
[
  {
    "objectId": "900000001",
    "subscriptionType": "conversation.propertyChange",
    "propertyName": "botHandoffStatus",
    "propertyValue": "ESCALATED",
    "occurredAt": 1796133600000
  }
]
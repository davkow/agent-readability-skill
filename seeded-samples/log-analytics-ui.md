<!-- SEEDED FLAWS:
1. UI-Dependent Content: Relies on visual cues ("purple gear icon in the top-right corner", "green toggle switch").
2. Hidden Content: Uses a <details>/<summary> HTML accordion to hide critical API rate-limit values.
3. Unlabeled Command Syntax: Inline CLI command (`cb-cli logs --tail --filter="error"`) buried in a paragraph instead of a fenced code block.
4. Unlabeled Code Block: Fenced code block for the JSON payload is missing a language identifier (``` instead of ```json).
-->

---
title: Enable Real-Time Log Streaming
product: CloudBridge Gateway
---

# Enable Real-Time Log Streaming

You can stream gateway diagnostics directly to your external SIEM provider.

## Activate the connector

Log in to the CloudBridge portal and click the **purple gear icon in the top-right corner**. Navigate to Diagnostics and flip the **green toggle switch** next to External Streaming. 

Once enabled, you can test the stream locally by running cb-cli logs --tail --filter="error" in your terminal window to confirm packets are flowing.

## Configure the webhook payload

Send a test payload to your endpoint using the structure below:


{
"source": "cloudbridge-gw-01",
"severity": "WARN",
"timestamp": "2026-11-23T15:00:00Z"
}
<details>
<summary>Click to view ingestion rate limits</summary>
The streaming endpoint enforces a strict limit of 500 events per second. Payloads exceeding 256 KB will be silently dropped with a 413 status code.
</details>

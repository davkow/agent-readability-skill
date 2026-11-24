---
title: Enable Real-Time Log Streaming
product: CloudBridge Gateway
---

# Enable Real-Time Log Streaming

You can stream gateway diagnostics directly to your external SIEM provider.

## Activate the connector

To activate the external SIEM log streaming connector for CloudBridge Gateway in the CloudBridge portal, log in to the CloudBridge portal and open **Settings > Diagnostics**, then enable **External Streaming**.

Once **External Streaming** is enabled, test the CloudBridge Gateway log stream locally in your terminal using the CloudBridge CLI (`cb-cli`) to confirm packets are flowing:

```bash
cb-cli logs --tail --filter="error"
```

## Configure the webhook payload

Send a test JSON payload to your CloudBridge Gateway external log streaming webhook endpoint using the structure below:

```json
{
"source": "cloudbridge-gw-01",
"severity": "WARN",
"timestamp": "2026-11-23T15:00:00Z"
}
```

### Ingestion rate limits

> **Note:** The CloudBridge Gateway external log streaming endpoint enforces a strict limit of 500 events per second. Payloads exceeding 256 KB will be silently dropped with a 413 status code.

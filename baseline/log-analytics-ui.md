---
title: Enable Real-Time Log Streaming
product: CloudBridge Gateway
---

# Enable Real-Time Log Streaming

You can stream CloudBridge Gateway diagnostics in real time directly to your external SIEM provider.

## Activate the connector

To enable real-time log streaming in the CloudBridge portal:

1. Log in to the CloudBridge portal and open **Settings**.
2. Navigate to **Diagnostics**.
3. Enable the **External Streaming** toggle.

Once **External Streaming** is enabled, test the log stream locally from your terminal using the CloudBridge CLI (`cb-cli`) to confirm log packets are flowing:

```bash
cb-cli logs --tail --filter="error"
```

## Configure the webhook payload

Send a test JSON payload to your external streaming webhook endpoint using the following structure:

```json
{
  "source": "cloudbridge-gw-01",
  "severity": "WARN",
  "timestamp": "2026-11-23T15:00:00Z"
}
```

### Ingestion rate limits

> **Important:** The CloudBridge Gateway streaming endpoint enforces the following hard limits:
> - **Event throughput:** 500 events per second maximum.
> - **Payload size:** 256 KB maximum. Payloads exceeding 256 KB are silently dropped with an HTTP `413` status code.

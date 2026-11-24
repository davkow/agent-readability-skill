<!-- SEEDED FLAWS:
1. Context-Orphaned Chunk: Top-level warning about GatewaySku compatibility (VpnGw2 or higher required) is never repeated or referenced in the H2 sections below.
2. Context-Orphaned Chunk: Prerequisite environment variable ($RG_NAME) is defined in Overview, but used blindly in H2 sections without context.
3. Ambiguous Pronouns Across Boundaries: "## Configure the tunnel" starts with "To set this up..." without naming the IPsec tunnel or Azure VPN Gateway.
4. Ambiguous Pronouns Across Boundaries: "## Verify connection status" starts with "Run the following to check it..." without naming the resource or CLI tool.
-->

---
title: Configure an IPsec Tunnel to Azure
product: CloudBridge Gateway
---

# Configure an IPsec Tunnel to Azure

> **Warning:** This configuration is only supported on **VpnGw2** or higher SKUs. Running these commands on Basic or VpnGw1 gateways will drop active production traffic.

Before starting, ensure you have exported your resource group variable: `export RG_NAME="prod-network-rg"`.

## Configure the tunnel

To set this up, apply the custom IPsec policy parameters to your existing gateway connection. Make sure your pre-shared key matches the on-premises appliance.

```bash
az network vpn-connection ipsec-policy add \
  --resource-group \$RG_NAME \
  --connection-name site-to-site-01 \
  --dh-group DHGroup14 \
  --ike-encryption AES256
```

## Verify connection status

Run the following to check it. If the state returns `NotConnected`, reset the shared key on the remote peer.

```bash
az network vpn-connection show \
  --resource-group \$RG_NAME \
  --name site-to-site-01 \
  --query connectionStatus
```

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

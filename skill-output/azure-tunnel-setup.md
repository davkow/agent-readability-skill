---
title: Configure an IPsec Tunnel to Azure
product: CloudBridge Gateway
---

# Configure an IPsec Tunnel to Azure

> **Warning:** This configuration is only supported on **VpnGw2** or higher SKUs. Running these commands on Basic or VpnGw1 gateways will drop active production traffic.

Before starting, ensure you have exported your resource group variable: `export RG_NAME="prod-network-rg"`.

## Configure the tunnel

To configure an IPsec tunnel for CloudBridge Gateway on an Azure VPN Gateway connection (`site-to-site-01`), apply the custom IPsec policy parameters using the Azure CLI (`az network vpn-connection ipsec-policy add`). Make sure your pre-shared key matches the on-premises appliance.

> **Warning:** This configuration is only supported on **VpnGw2** or higher SKUs. Running this command on Basic or VpnGw1 gateways will drop active production traffic.

Before running the command, ensure you have exported your target resource group variable (`export RG_NAME="prod-network-rg"`):

```bash
az network vpn-connection ipsec-policy add \
  --resource-group \$RG_NAME \
  --connection-name site-to-site-01 \
  --dh-group DHGroup14 \
  --ike-encryption AES256
```

## Verify connection status

To verify the IPsec tunnel connection status for CloudBridge Gateway on Azure VPN Gateway (`site-to-site-01`), run the `az network vpn-connection show` command in Azure CLI.

> **Note:** IPsec policy configuration is only supported on **VpnGw2** or higher SKUs; do not run IPsec policy configuration commands on Basic or VpnGw1 gateways, as doing so will drop active production traffic. Ensure your resource group environment variable (`$RG_NAME`, e.g., `export RG_NAME="prod-network-rg"`) is exported before running this command.

If the state returns `NotConnected`, reset the shared key on the remote peer.

```bash
az network vpn-connection show \
  --resource-group \$RG_NAME \
  --name site-to-site-01 \
  --query connectionStatus
```

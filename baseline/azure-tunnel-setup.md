---
title: Configure an IPsec Tunnel to Azure
product: CloudBridge Gateway
---

# Configure an IPsec Tunnel to Azure

Configure a custom IPsec policy on an Azure VPN Gateway site-to-site connection for CloudBridge Gateway and verify its connection status using the Azure CLI (`az`).

> **Warning:** This configuration is only supported on **VpnGw2** or higher gateway SKUs. Running these commands on **Basic** or **VpnGw1** gateways will drop active production traffic.

## Prerequisites

- Azure CLI (`az`) installed and authenticated against your target subscription.
- An existing Azure VPN Gateway running on the **VpnGw2** SKU or higher.
- Your target Azure resource group exported in the `$RG_NAME` environment variable:

```bash
export RG_NAME="prod-network-rg"
```

## Configure the IPsec tunnel

Apply custom IPsec policy parameters (`DHGroup14` and `AES256`) to your existing Azure VPN Gateway connection (`site-to-site-01`) using `az network vpn-connection ipsec-policy add`.

> **Warning:** Confirm that your Azure VPN Gateway uses the **VpnGw2** SKU or higher before running this command. Running it on **Basic** or **VpnGw1** gateways will drop active production traffic.

Before running the command:
- Ensure the `$RG_NAME` environment variable is set to your target resource group (for example, `export RG_NAME="prod-network-rg"`).
- Ensure the pre-shared key on the Azure VPN Gateway connection matches your on-premises CloudBridge Gateway appliance.

```bash
az network vpn-connection ipsec-policy add \
  --resource-group "$RG_NAME" \
  --connection-name site-to-site-01 \
  --dh-group DHGroup14 \
  --ike-encryption AES256
```

## Verify connection status

Check the status of the `site-to-site-01` IPsec tunnel connection on your Azure VPN Gateway by running `az network vpn-connection show`. Ensure the `$RG_NAME` environment variable is set to your target resource group (for example, `export RG_NAME="prod-network-rg"`) before executing the command:

```bash
az network vpn-connection show \
  --resource-group "$RG_NAME" \
  --name site-to-site-01 \
  --query connectionStatus
```

If `connectionStatus` returns `NotConnected`, reset the pre-shared key on the remote peer so it matches the Azure VPN Gateway connection.

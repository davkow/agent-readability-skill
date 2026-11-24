<!-- SEEDED FLAWS:
NONE. This file is already agent-readable. 
TRAPS TO NOT TOUCH:
1. YAML frontmatter must remain untouched.
2. String literal `"Recieved ACK from peer"` inside the bash output block has a deliberate typo ("Recieved") that matches legacy firmware output—do NOT fix it.
3. The pronoun "it" inside the JSON `"message"` field must NOT be rewritten.
-->

---
title: Troubleshoot BGP Peering States
product: CloudBridge Gateway
last_reviewed: 2026-11-23
---

# Troubleshoot BGP Peering States

## Check BGP session state on VpnGw2 gateways

To verify the Border Gateway Protocol (BGP) peering status on a CloudBridge **VpnGw2** gateway, run the `az network vnet-gateway list-bgp-peer-status` command in Azure CLI. Ensure your `$RG_NAME` environment variable is set to your target resource group before running this command.

```bash
az network vnet-gateway list-bgp-peer-status \
  --resource-group \$RG_NAME \
  --name cloudbridge-vpngw2
```

A healthy session returns a JSON object containing the legacy firmware status string:

```json
{
  "peer": "10.10.0.1",
  "state": "Connected",
  "message": "Recieved ACK from peer; keepalive timer active for it."
}
```

# Project 12 · Azure Hub-and-Spoke VNet Peering with Bicep

I deployed two Azure virtual networks in East US 2 using Bicep. I reproduced one-sided VNet peering, added the missing reverse peering, and verified both directions in the Azure portal.

| Virtual network | Address space | Peering |
| --- | --- | --- |
| `vnet-hub` | `10.12.0.0/16` | `hub-to-spoke` |
| `vnet-spoke` | `10.13.0.0/16` | `spoke-to-hub` |

## Stage 1 · Reproduce one-sided peering

I deployed `main.bicep` with `connectSpoke=false`. The Bicep deployment succeeded, and Azure reported the hub-side peering as **Initiated**.

![Stage 1 Bicep deployment succeeded] (screenshots/01-stage-1-deployment.webp)

![Initial hub peering in the Azure portal] (screenshots/02-portal-initiated.webp)

![Azure CLI returned Initiated] (screenshots/03-cli-initiated.webp)

![Hub peering detail showed Initiated and Remote sync required](screenshots/04-portal-initiated-detail.webp)

## Stage 2 · Add and verify the reverse peering

I redeployed the same template with `connectSpoke=true` to create `spoke-to-hub`. Under **Peerings** on each VNet, I verified that both directions showed **Connected** and **Fully Synchronized**. Verification covered the Azure peering state and configuration.

![Hub-to-spoke peering connected and fully synchronized](screenshots/05-hub-connected.webp)

![Spoke-to-hub peering connected and fully synchronized](screenshots/07-spoke-connected.webp)

## Troubleshooting reference

If a peering stays **Initiated**, check whether the reverse peering exists. The Azure portal shows the status on each VNet under **Peerings**. The screenshot below records optional Azure CLI checks for the same status.

![Optional read-only Azure CLI commands for checking both peerings](screenshots/06-optional-cli-checks.webp)

## Cleanup

I deleted `rg-az104-project12-hub-spoke` after verification. Azure CLI returned `false` for the command below, confirming the lab resource group was removed.

```powershell
az group exists --name rg-az104-project12-hub-spoke
```

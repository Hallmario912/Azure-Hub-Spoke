# Project 12 · Azure Hub-and-Spoke VNet Peering with Bicep

I deployed two Azure virtual networks in East US 2 using Bicep. I reproduced one-sided VNet peering, added the missing reverse peering, and verified both directions in the Azure portal.

| Virtual network | Address space | Peering |
| --- | --- | --- |
| `vnet-hub` | `10.12.0.0/16` | `hub-to-spoke` |
| `vnet-spoke` | `10.13.0.0/16` | `spoke-to-hub` |

## Stage 1 · Reproduce one-sided peering

I deployed `main.bicep` with `connectSpoke=false`. The Bicep deployment succeeded, and Azure reported the hub-side peering as **Initiated**.

![Stage 1 Bicep deployment succeeded]<img width="1912" height="1020" alt="01-stage-1-deployment" src="https://github.com/user-attachments/assets/ddd7e837-b901-4030-9bfb-28c94516c5a3" />


![Initial hub peering in the Azure portal]<img width="1907" height="862" alt="02-portal-initiated" src="https://github.com/user-attachments/assets/0eccbec5-cb8d-438c-8c10-80203e666c35" />

![Azure CLI returned Initiated]<img width="1901" height="973" alt="03-cli-initiated" src="https://github.com/user-attachments/assets/895999ee-e351-47c7-a093-83dd9d10647c" />


![Hub peering detail showed Initiated and Remote sync required]<img width="1907" height="855" alt="04-portal-initiated-detail" src="https://github.com/user-attachments/assets/b42f7732-f31f-4ce3-827b-db308e033385" />

## Stage 2 · Add and verify the reverse peering

I redeployed the same template with `connectSpoke=true` to create `spoke-to-hub`. Under **Peerings** on each VNet, I verified that both directions showed **Connected** and **Fully Synchronized**. Verification covered the Azure peering state and configuration.

![Hub-to-spoke peering connected and fully synchronized]<img width="1902" height="822" alt="05-hub-connected" src="https://github.com/user-attachments/assets/3679e8cb-3362-4b0f-8c32-178879b7e30f" />


![Spoke-to-hub peering connected and fully synchronized]<img width="1917" height="911" alt="07-spoke-connected" src="https://github.com/user-attachments/assets/77bd247c-fd0a-4b97-99d0-37795d6128eb" />


## Troubleshooting reference

If a peering stays **Initiated**, check whether the reverse peering exists. The Azure portal shows the status on each VNet under **Peerings**. The screenshot below records optional Azure CLI checks for the same status.

![Optional read-only Azure CLI commands for checking both peerings] <img width="1057" height="320" alt="06-optional-cli-checks" src="https://github.com/user-attachments/assets/3f85bc7b-edaa-43a1-a06a-509e5e2039e1" />


## Cleanup

I deleted `rg-az104-project12-hub-spoke` after verification. Azure CLI returned `false` for the command below, confirming the lab resource group was removed.

```powershell
az group exists --name rg-az104-project12-hub-spoke
```

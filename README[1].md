# Project 12 · Azure Hub-and-Spoke VNet Peering with Bicep

Deployed two Azure virtual networks with Bicep and used Azure CLI from PowerShell to inspect the initial peering state. The Azure portal confirmed that both peering directions reached **Connected** and **Fully Synchronized**.

## Final verification

| Virtual network | Local peering | Remote network | Peering state | Sync status |
| --- | --- | --- | --- | --- |
| `vnet-hub` | `hub-to-spoke` | `vnet-spoke` | Connected | Fully Synchronized |
| `vnet-spoke` | `spoke-to-hub` | `vnet-hub` | Connected | Fully Synchronized |

Verification covered the Azure peering configuration and status. This lab did not include a workload traffic test.

## Stage 1 · Deploy and inspect the initial state

The `project12-stage1` deployment completed successfully. The Bicep template used a `connectSpoke` condition on the reverse peering resource, which depends on the hub-side peering. With only `hub-to-spoke` in place, Azure reported **Initiated**.

**Stage 1 deployment output.** PowerShell shows `Succeeded` and the command used to query the hub peering.

![Stage 1 Bicep deployment succeeded in PowerShell](screenshots/01-stage-1-deployment.webp)

**Initial hub view.** The Virtual networks list shows both lab VNets. The hub peering shows **Initiated** and **Remote sync required**.

![Azure portal virtual network list and initial hub peering](screenshots/02-portal-initiated.webp)

**CLI confirmation.** Azure CLI returned `Initiated` for `hub-to-spoke`.

![Azure CLI output showing Initiated](screenshots/03-cli-initiated.webp)

**Initial peering detail.** The portal banner directs the operator to the peer virtual network to complete the initiation.

![Hub peering detail with Initiated and Remote sync required](screenshots/04-portal-initiated-detail.webp)

## Stage 2 · Verify both peering directions

With the reciprocal `spoke-to-hub` peering present, I checked **Virtual networks → vnet-hub → Peerings** and **Virtual networks → vnet-spoke → Peerings**.

**Hub-side result.** `hub-to-spoke` shows **Connected** and **Fully Synchronized**.

![Hub-to-spoke peering connected and fully synchronized](screenshots/05-hub-connected.webp)

**Spoke-side result.** `spoke-to-hub` shows **Connected** and **Fully Synchronized**.

![Spoke-to-hub peering connected and fully synchronized](screenshots/07-spoke-connected.webp)

## Troubleshooting reference

If one side still reads **Initiated**, check whether the reverse peering exists and refresh both portal views. These optional, read-only CLI checks show the name, state, and sync level on each side. Run them in the PowerShell session where `$rg` is set to the lab resource group.

```powershell
az network vnet peering list -g $rg --vnet-name vnet-hub --query "[].{Name:name,State:peeringState,Sync:peeringSyncLevel}" -o table
az network vnet peering list -g $rg --vnet-name vnet-spoke --query "[].{Name:name,State:peeringState,Sync:peeringSyncLevel}" -o table
```

**Optional CLI instructions.** This screenshot records the suggested commands. The portal screenshots above provide the final lab evidence.

![Optional read-only Azure CLI troubleshooting commands](screenshots/06-optional-cli-checks.webp)

## Cleanup

Resource-group deletion was initiated by the operator during the walkthrough. Completion is pending verification. After the delete command finishes, check the same Project 12 group in the same subscription.

```powershell
az group exists --name $rg
```

An output of `false` confirms the specified group is absent in that subscription.

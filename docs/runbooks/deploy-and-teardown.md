# Deploy and teardown

[Back to the README](../../README.md)

How to rebuild either lab from the templates, check it, and remove it. Everything is torn down now. The last check, on 12-10-2026, found nothing left ([check](../evidence/check-2026-12-10.txt)).

## Prerequisites

- An Azure subscription with Owner, or Contributor plus User Access Administrator, on the lab resource group.
- Azure CLI 2.90 with Bicep 0.48 (`az bicep install`), PowerShell 7, AzCopy 10.22 or later, and Storage Explorer (both through winget).
- For private endpoints: my [hub-and-spoke network](https://github.com/ChefBoyRJeff/azure-hub-spoke-network) (`rg-hubspoke-lab`, `vnet-spoke1/snet-workload` with private endpoint network policies Disabled) in the same region.

## Core lab

```powershell
az group create -n rg-storage-lab -l eastus --tags project=azure-storage-private-endpoints-lab
# Optional cost guardrail (copy the example to budget.local.bicepparam and set your email; it is gitignored)
az deployment sub create -l eastus --template-file infra/budget.bicep --parameters infra/budget.local.bicepparam

az deployment group what-if -g rg-storage-lab --template-file infra/main.bicep --parameters infra/main.bicepparam
az deployment group create  -g rg-storage-lab --template-file infra/main.bicep --parameters infra/main.bicepparam

# M4 design (billed hourly): blob and file private endpoints, zones and links
az deployment group what-if -g rg-storage-lab --template-file infra/main.bicep --parameters infra/main.bicepparam --parameters deployPrivateEndpoints=true
```

`storageAccountName` must be globally unique, so change it in `main.bicepparam` first. Data roles aren't in the template. Grant them at the narrowest scope, for example Storage Blob Data Reader on one container.

What success looks like: what-if after the deployment shows only the known `staticWebsite` noise (see [`m6-01`](../evidence/m6-01-bicep-whatif.txt)). If it shows anything else, read each line and decide whether it's real drift (fix the code or the resource) or noise (document it).

To check the private path from a VM in the spoke, run [`scripts/m4-probe.ps1`](../../scripts/m4-probe.ps1) with `az vm run-command invoke`. It checks DNS (private IP and the privatelink CNAME), TCP 443 and 445, and a managed-identity blob read. A timeout points to DNS or routing, a 403 to RBAC.

## Lab 7

Two passes from an empty resource group, because the storage account's identity has to hold the Key Vault role before CMK can be turned on:

```powershell
Copy-Item infra/lab7/storage-extras.example.bicepparam infra/lab7/storage-extras.local.bicepparam   # gitignored; fill in names
az deployment group what-if -g rg-storage-lab -f infra/lab7/storage-extras.bicep -p infra/lab7/storage-extras.local.bicepparam
az deployment group create  -g rg-storage-lab -f infra/lab7/storage-extras.bicep -p infra/lab7/storage-extras.local.bicepparam                   # pass 1: useCmk = false
az deployment group create  -g rg-storage-lab -f infra/lab7/storage-extras.bicep -p infra/lab7/storage-extras.local.bicepparam useCmk=true     # pass 2
```

The template doesn't deploy the File Sync server side (VM, agent, registered server, server endpoint) or the roles the portal granted the sync service on the account. Set `deployShare = false` once File Sync owns the share, or a redeploy will erase File Sync's metadata on it. This order was checked with what-if against the live resources, not deployed from scratch.

## Teardown, core lab

The order I used on 11-04-2026 ([`m6-02`](../evidence/m6-02-teardown.txt)):

1. Remove the data role assignments on the containers.
2. Delete `rg-storage-lab`.
3. Verify: the group is gone, 0 resources tagged with the project, 0 private DNS zones, 0 of my role assignments on the account, and nothing left in the spoke subnet.
4. Delete the budget after the last charges post.

Before deleting the group, count Recovery Services vaults and locks in it. A file share created in the portal turns on Azure Backup and adds a `CanNotDelete` lock, which blocks the delete ([RCA-001](../rca/rca-001-unplanned-backup-vault.md)).

## Teardown, Lab 7

File Sync has to come apart in order, and the VM has to be running for the first step ([RCA-004](../rca/rca-004-server-endpoint-delete-offline-server.md)):

1. Delete the server endpoint while the server is running. Poll until it's gone; an accepted DELETE isn't a finished one.
2. Delete the cloud endpoint.
3. Delete the sync group.
4. Unregister the server. If the server is already off or gone, unregister it first instead: that removes its server endpoints in one step.
5. Delete `rg-storage-lab`, which removes the sync service, the VM and the accounts. Don't stop the VM before this point to save money; that's what broke step 1 for me.
6. Verify subscription-wide: 0 sync services, 0 `stl7*` accounts, 0 Recovery Services vaults, 0 VM disks ([`lab7-06`](../evidence/lab7-06-teardown.txt)).

The Key Vault has purge protection, so after the group is deleted it stays soft-deleted for the retention period and its name stays reserved. That costs nothing. The 12-10-2026 check found mine purged.

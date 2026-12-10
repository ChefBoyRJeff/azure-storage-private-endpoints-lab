# Core lab: tiers, access, Azure Files and private endpoints

[Back to the README](../../README.md)

The first pass, M0 to M6, built on 11-03-2026 and 11-04-2026 in `rg-storage-lab` with one account, `stpelabjj1103` (StorageV2, LRS, East US). Every result below links to the evidence file it came from.

## What each milestone showed

| Milestone | Built | Verified result | Evidence |
|---|---|---|---|
| M0 | Scaffold, a look at my network project's live state, a $5 budget, prices | The spoke route `0.0.0.0/0 -> 10.0.1.4` has no appliance behind it; estimate under $1 | [`m0-01`](../evidence/m0-01-p1-network-state.txt), [`m0-02`](../evidence/m0-02-budget.txt), [`m0-03`](../evidence/m0-03-prices.txt) |
| M1 | Blob tiers, rehydration, versioning, soft delete, lifecycle | Archive read -> `BlobArchived` (409); High-priority rehydration about 44 min; overwrite and delete recovered by promoting versions; a deleted container restored; lifecycle moved a blob to Cool about 16 h after the rule was applied | [`m1-01`](../evidence/m1-01-account.txt) to [`m1-05`](../evidence/m1-05-lifecycle.txt) |
| M2 | Keys, SAS, RBAC data roles, shared key off | Owner denied blob data with Entra (no `dataActions`); container-scoped Reader worked after about 1.1 min; user delegation SAS capped by RBAC (403 on write); a stored access policy revoked only its own tokens; disabling shared key suspends key-signed SAS, rotation revokes it (about 15 s) | [`m2-01`](../evidence/m2-01-entra-denied.txt) to [`m2-04`](../evidence/m2-04-shared-key-disabled.txt) |
| M3 | Azure Files share, snapshot, restore | TCP 445 blocked from home (443 OK), so the mount test moved into Azure; [RCA-001](../rca/rca-001-unplanned-backup-vault.md) unplanned backup vault and lock; file restored from a snapshot in the portal and the CLI | [`m3-01`](../evidence/m3-01-port445.txt) to [`m3-04`](../evidence/m3-04-snapshot-restore.txt) |
| M4 | VM in the spoke, blob and file private endpoints, private DNS, public access off | Baseline timeout -> 403 after the private endpoint -> 200 after the VM identity's role; [RCA-002](../rca/rca-002-private-dns-zone-not-linked.md) unlinked zone; workstation refused with a valid key and RBAC; SMB 3.1.1 encrypted mount over the private endpoint | [`m4-01`](../evidence/m4-01-preflight.txt) to [`m4-08`](../evidence/m4-08-teardown.txt) |
| M5 | AzCopy and Storage Explorer | AzCopy reused the `az login` token; Reader upload 403 (job Cancelled); container-scoped Contributor worked in 0.6 min; server-to-server copy; `sync --delete-destination` dry run; Storage Explorer wrote to a Reader-only container, most likely with the account key | [`m5-01`](../evidence/m5-01-tools.txt) to [`m5-04`](../evidence/m5-04-storage-explorer.txt) |
| M6 | Bicep, what-if, docs, teardown | Template written from the live export; what-if found real drift (share soft delete off), fixed by deploying; the final what-if showed only documented noise | [`m6-01`](../evidence/m6-01-bicep-whatif.txt), [`m6-02`](../evidence/m6-02-teardown.txt) |

## Timeout, 403, 200

The M4 probe script ([`scripts/m4-probe.ps1`](../../scripts/m4-probe.ps1)) runs on the VM through Run Command and checks three things: what the name resolves to, whether TCP 443 opens, and whether the VM's managed identity can read a blob. I ran the same script at each step, so the only thing that changed between runs was the one setting I changed.

- Baseline, before any private endpoint: the name resolved to the public IP, and the read timed out. The spoke's route sends public traffic to an appliance that doesn't exist, and the VM's effective route shows next hop `None`.
- Blob private endpoint and private DNS zone added: the name resolved to 10.1.1.5 and the read returned 403. The network path worked; the identity had no data role.
- Storage Blob Data Reader on the `tiers` container for the VM's identity: 200.

## Things I found along the way

- The lifecycle rule saved `tierToCold` instead of Cool, and a portal edit didn't persist. Applying [`infra/lifecycle-policy.json`](../../infra/lifecycle-policy.json) from the CLI fixed it.
- Re-enabling `publicNetworkAccess` left `networkAcls.defaultAction = Deny`, so the data plane stayed blocked until I changed both.
- An SMB write failed from a PowerShell 5.1 drive mapped to a UNC path. My hypothesis is a path bug in my script; the script is fixed but not re-tested.
- Share soft delete was found off at the M6 export. I couldn't confirm the cause: either it was never applied, or it was changed through the data plane, which leaves no control plane event in the activity log.
- Storage Explorer's properties panel held the account keys. Since AzCopy with my Entra token was refused for the same write, my conclusion is that Explorer used a key, which bypasses RBAC. That's why production should set `allowSharedKeyAccess = false`.

## Not done

- The SMB write over the private endpoint wasn't verified (reads, listing and snapshot reads were).
- Service endpoints were covered on paper only, because adding one meant changing my network project's Bicep.
- Central private DNS (zones linked to the hub and every spoke) and DNS Private Resolver for on-premises clients were described, not built.

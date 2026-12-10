# Lab 7: redundancy, replication, encryption and File Sync

[Back to the README](../../README.md)

The second pass, built on 11-06-2026, covered the AZ-104 storage topics the core lab skipped. It ran in a fresh `rg-storage-lab` (the core lab's group had already been deleted) with a source account in East US and a destination in West US, the East US paired region. The full plan, predictions and deviations are in the original [plan](../plan.md).

```mermaid
flowchart LR
    subgraph east["East US (rg-storage-lab)"]
        src[("stl7srcjj1106<br/>LRS (RA-GRS during M1)<br/>CMK: kv-l7-jj1106/cmk-storage<br/>scope: scopefinance (container finance)<br/>share: syncshare")]
        kv["kv-l7-jj1106<br/>RBAC, purge protection"]
        sss["sss-lab7<br/>sync group sg-lab7"]
        vm["vm-sync01<br/>Windows Server 2022<br/>File Sync agent 23.1<br/>C:\SyncData"]
    end
    subgraph west["West US"]
        dst[("stl7dstjj1106<br/>container replica")]
        sec[("RA-GRS secondary<br/>read-only")]
    end
    src -->|"object replication<br/>orders -> replica, prefix inv-"| dst
    src -. "geo-replication (M1 only)" .-> sec
    src -->|"wrap/unwrap via system identity<br/>Crypto Service Encryption User"| kv
    sss -->|cloud endpoint| src
    vm <-->|server endpoint| sss
```

## What each milestone showed

| Milestone | Built | Verified result | Evidence |
|---|---|---|---|
| M0 Preflight | Clean repo, no leftovers, providers, names, prices | `Microsoft.StorageSync` was NotRegistered (registered in M4, free); no File Sync meter in the price lookup | [`lab7-00`](../evidence/lab7-00-preflight.txt) |
| M1 Redundancy | LRS -> RA-GRS -> LRS | The `-secondary` hostname didn't resolve until about 29 min after the change (status `Bootstrap`). Secondary read matched the primary's SHA-256. Secondary write 403 `InsufficientAccountPermissions`. A new blob reached the secondary in 17 s while `lastSyncTime` stayed older. Back on LRS, the secondary disappeared at once | [`lab7-01`](../evidence/lab7-01-redundancy.txt) |
| M2 Object replication | Policy `orders -> replica`, prefix `inv-`, East US -> West US | Without versioning: `RequiredFeatureDisabled`. Copy after 158 s, overwrite after 33 s, a non-matching blob never copied. Deletes are replicated (my prediction was wrong). Recovery from a source previous version, back on the destination after 95 s. Destination writes rejected by the policy; the destination assigns its own version IDs | [`lab7-02`](../evidence/lab7-02-object-replication.txt) |
| M3a Encryption scope | `scopefinance` (infrastructure encryption) as the `finance` container default, override denied | Override upload rejected. Disabling the scope blocked reads only after about 12 min, with 409 `EncryptionScopeNotAvailable` (the docs say 403). Re-enabled in under a minute, then flapped for about 30 min | [`lab7-03`](../evidence/lab7-03-encryption.txt) |
| M3b Customer-managed key | Key Vault (RBAC, purge protection), RSA 2048 key, the account's system identity | Planned failure `KeyVaultAuthenticationFailure` before the vault role. Existing data stayed readable after the switch (only the wrapping key changes). Key disabled: 403 `KeyVaultEncryptionKeyNotFound` after 171 s, while the account still showed `Succeeded`. Data under a scope's own key stayed readable. Recovery took 567 s | [`lab7-03`](../evidence/lab7-03-encryption.txt) |
| M4 Azure File Sync | Sync service, sync group, cloud endpoint, `vm-sync01` server endpoint | Agent installed with Run Command and the server registered with the VM's managed identity (no RDP). Server -> cloud in about 35 s. A file uploaded straight to the share was still absent after 612 s, then arrived 92 s after `triggerChangeDetection`. [RCA-003](../rca/rca-003-backup-auto-enabled-again.md): backup auto-enabled again | [`lab7-04`](../evidence/lab7-04-file-sync.txt) |
| M5 Bicep and teardown | [`infra/lab7/storage-extras.bicep`](../../infra/lab7/storage-extras.bicep) from the live export | What-if run 1 found real drift (sync service `useIdentity`, key rotation policy) and a hazard: redeploying the share would erase File Sync's metadata and stored access policy. Run 2: documented noise only. [RCA-004](../rca/rca-004-server-endpoint-delete-offline-server.md): the server endpoint delete aborted because the VM was off | [`lab7-05`](../evidence/lab7-05-bicep-whatif.txt), [`lab7-06`](../evidence/lab7-06-teardown.txt) |

## What I'd point out

- `lastSyncTime` means everything written before it is on the secondary. Later writes may or may not be there. My new blob was readable on the secondary 17 seconds after upload while `lastSyncTime` was still older, so it's the data-loss bound for a failover, not a measure of how fresh the secondary is.
- Object replication isn't backup. Overwrites and deletes both replicate. Protection against a delete comes from versioning and soft delete on the source.
- The CMK needs two deployments from an empty resource group. The account's system identity only exists after the account does, and it has to hold Key Vault Crypto Service Encryption User before encryption can point at the key. A user-assigned identity, created first, would avoid the second pass.
- A key outage is a data plane outage. With the key disabled, every read failed while the account showed `provisioningState Succeeded`. You'd alert on failed requests in storage logs or metrics, not on resource health.
- File Sync writes its own state onto the share (metadata and a `GhostedRecall` stored access policy). A template that redeploys the share would remove it, so the template has `deployShare = false` once File Sync owns the share.

## Cost

My estimate for Lab 7 was about $1.10 to $1.20, mostly the encryption scope ($1 per scope per month, 30-day minimum, which I missed in the original plan). Cost Management shows $0.35 for `rg-storage-lab` across both labs, with storage at $0.17 ([check](../evidence/check-2026-12-10.txt)). So the $1 minimum either was prorated or I read the pricing wrong; I haven't confirmed which.

## Not done

- No geo failover: the account stayed in `Bootstrap` and `canFailover` was false.
- No ZRS conversion. The portal didn't offer ZRS while the account was RA-GRS, and Microsoft's docs say a zonal conversion can take weeks.
- Cloud tiering was off, because the server endpoint was on the system volume.
- The template was compared with what-if, not deployed from scratch, so the two-pass CMK order is designed but untested. It also doesn't deploy the File Sync server side (VM, agent, registered server, server endpoint) or the roles the portal granted the sync service on the account.

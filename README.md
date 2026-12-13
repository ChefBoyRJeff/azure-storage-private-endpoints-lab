# Azure Storage and Private Endpoints Lab

A storage lab where I worked through what an Azure administrator owns in Azure Storage: access tiers and lifecycle rules, versioning and soft delete, who can read the data (keys, SAS and RBAC), Azure Files, AzCopy and Storage Explorer, and private endpoints with private DNS on my existing [hub-and-spoke network](https://github.com/ChefBoyRJeff/azure-hub-spoke-network). A second pass (Lab 7) added redundancy changes, object replication, an encryption scope, a customer-managed key in Key Vault, and Azure File Sync to a Windows Server VM. I built each piece in the portal and CLI first, broke it on purpose, then wrote it in Bicep and checked it against the live resources with what-if. It's lab work in my own subscription, done while studying for AZ-104.

> **Status:** done (M0 to M6 on 11-03-2026 and 11-04-2026, Lab 7 on 11-06-2026). Everything is torn down. A read-only check on 12-10-2026 found no resource group, no leftover accounts, sync services, vaults or private DNS zones, the Key Vault purged, and an actual cost of $0.35 for both runs ([check](docs/evidence/check-2026-12-10.txt)).

| Area | What I proved | Details |
|---|---|---|
| Tiers and data protection | Archive is offline (409 `BlobArchived`), High-priority rehydration took about 44 minutes, a lifecycle rule acted about 16 hours after I applied it | [Core lab](docs/labs/storage-core.md) |
| Data access | Owner can't read blobs with Entra, a container-scoped role fixed it in about a minute, disabling shared key suspends key-signed SAS while rotating the key revokes it | [Core lab](docs/labs/storage-core.md) |
| Private endpoints | The same probe went from timeout to 403 to 200; an unlinked private DNS zone sent the VM to the public IP | [Core lab](docs/labs/storage-core.md), [RCA-002](docs/rca/rca-002-private-dns-zone-not-linked.md) |
| Redundancy and replication | The RA-GRS secondary appeared about 29 minutes after the change; object replication copied deletes, which I predicted it wouldn't | [Lab 7](docs/labs/storage-extras.md) |
| Encryption | Disabling the customer-managed key blocked data in 171 seconds while the account still showed `Succeeded` | [Lab 7](docs/labs/storage-extras.md) |
| Azure File Sync | A file put straight into the share stayed off the server for over 10 minutes, until change detection ran | [Lab 7](docs/labs/storage-extras.md), [RCA-004](docs/rca/rca-004-server-endpoint-delete-offline-server.md) |

## Why I built it

The scenario: a team keeps files in Azure Storage, hands out account keys, leaves the data reachable from the internet, and doesn't know which access tier or retention it needs. Storage is also where control plane and data plane permissions split, so it's a good place to practice telling a network problem from a permissions problem. I wanted to see each control work, see it fail, and write down how I told the difference.

## Architecture

```mermaid
flowchart LR
    subgraph home["My workstation (outside Azure)"]
        cli["az CLI / AzCopy<br/>Storage Explorer"]
    end

    subgraph p1["rg-hubspoke-lab (reused)"]
        subgraph spoke1["vnet-spoke1 10.1.0.0/16"]
            subgraph snet["snet-workload 10.1.1.0/25<br/>UDR 0.0.0.0/0 -> 10.0.1.4 (no appliance: dropped)"]
                vm["vm-pe-test<br/>10.1.1.4, no public IP<br/>managed identity"]
                peb["PE blob<br/>10.1.1.5"]
                pef["PE file<br/>10.1.1.6"]
            end
        end
        hub["vnet-hub 10.0.0.0/16"]
    end

    subgraph rg["rg-storage-lab"]
        sa[("stpelabjj1103<br/>StorageV2, LRS<br/>containers: tiers, lifecycle, scratch, transfer<br/>share: labshare (SMB 3.1.1, encrypted)")]
        zb["privatelink.blob.core.windows.net"]
        zf["privatelink.file.core.windows.net"]
    end

    spoke1 <-->|peering| hub
    vm -->|HTTPS 443| peb
    vm -->|SMB 445| pef
    peb --> sa
    pef --> sa
    zb -.->|VNet link| spoke1
    zf -.->|VNet link| spoke1
    cli -->|public endpoint, Entra or key<br/>refused once public access was Disabled| sa
```

The VM, private endpoints and zones existed only during M4. The Bicep template can rebuild the private endpoint part with `deployPrivateEndpoints = true`. Lab 7 used two new accounts (East US and West US), a Key Vault, a sync service and a second VM; its diagram is on the [Lab 7 page](docs/labs/storage-extras.md).

## Tiers, versions and lifecycle

Reading an Archive blob failed with `BlobArchived` (409), and High-priority rehydration took about 44 minutes. Versioning and soft delete brought back an overwritten blob, a deleted blob and a deleted container. The lifecycle rule moved its test blob to Cool about 16 hours after I applied it, so lifecycle runs on a schedule, not when a blob qualifies. The rule first saved as `tierToCold` instead of Cool and a portal edit didn't stick, so it now lives in [`infra/lifecycle-policy.json`](infra/lifecycle-policy.json).

## Who can read the data

As subscription Owner, I couldn't list blobs with Entra sign-in. Owner has `actions: *` but no `dataActions`, so reading data needs a Storage Blob Data role. Storage Blob Data Reader on one container worked about 1.1 minutes after I assigned it.

A user delegation SAS can't do more than the RBAC role of the person who signed it (403 on write). Deleting a stored access policy killed only the tokens bound to it. Disabling shared key access suspended a key-signed SAS, and it worked again when I turned shared key back on. Rotating the key revoked it for good, about 15 seconds later.

M5 showed why shared key matters. AzCopy reused my `az login` token, so a Reader upload was refused with 403. Storage Explorer wrote to the same Reader-only container without complaint. Its properties panel held the account keys, which it could fetch because I'm Owner, so my conclusion is that it signed the write with a key, and a key bypasses RBAC. The fix in production is `allowSharedKeyAccess = false`.

## Private endpoints and DNS

I put a test VM in my network project's spoke, where a route sends `0.0.0.0/0` to a firewall address with nothing behind it, so public-bound traffic is dropped. The same probe script ([`scripts/m4-probe.ps1`](scripts/m4-probe.ps1), run through Run Command) showed three different states:

1. Before the private endpoint: timeout. The request never reached storage.
2. With a private endpoint and private DNS: 403. Storage answered and refused the VM's identity.
3. With Storage Blob Data Reader on the container for the VM's managed identity: 200.

A timeout sends you to DNS, routes and firewalls. A 403 sends you to identity and RBAC.

For the planned failure, I deleted the private DNS zone's link to the spoke. The endpoint was healthy and the A record existed, but the VM got the public IP and timed out. The clue was in the DNS answer: the CNAME pointed at `privatelink.blob.core.windows.net`, but the A record was public, which means the zone isn't linked to the client's VNet. I checked the endpoint, then the record, then the links, and the probe returned 200 three seconds after I re-created the link ([RCA-002](docs/rca/rca-002-private-dns-zone-not-linked.md)).

With public network access disabled, my workstation was refused even with a valid key and the right RBAC role. An SMB 3.1.1 encrypted mount worked over the file private endpoint. One surprise: turning public access back on left the firewall's `defaultAction` at `Deny`, so both settings have to be restored together.

## Redundancy, replication and encryption (Lab 7)

I switched an account from LRS to RA-GRS and back. The `-secondary` hostname didn't resolve until about 29 minutes after the change. Once it did, it served the same content (matching SHA-256) and refused writes with 403. A new blob showed up on the secondary 17 seconds after upload while `lastSyncTime` was still older, so `lastSyncTime` is the bound on data loss in a failover, not a freshness indicator.

Object replication copied only `inv-` blobs from East US to West US. Without versioning, the policy was refused (`RequiredFeatureDisabled`). I predicted deletes wouldn't replicate, and I was wrong: they do. I recovered the blob from a previous version on the source. Replication isn't backup.

An encryption scope blocked reads about 12 minutes after I disabled it, with a 409 `EncryptionScopeNotAvailable` where the docs say 403. For the customer-managed key, the account's system identity needed Key Vault Crypto Service Encryption User first (the planned failure was `KeyVaultAuthenticationFailure`). Disabling the key blocked data with 403 after 171 seconds, while the account still showed `provisioningState Succeeded`. Re-enabling it took 567 seconds to restore access. So a key outage doesn't show up in resource health; you'd alert on failed requests.

## Azure File Sync (Lab 7)

I installed the agent on `vm-sync01` with Run Command and registered the server with the VM's managed identity, with no RDP. Files written on the server reached the share in about 35 seconds. A file I uploaded straight to the share was still missing on the server after 612 seconds and arrived 92 seconds after I triggered change detection.

Teardown taught me the order matters. I deallocated the VM first to save money, and the server endpoint delete was accepted but never finished: the workflow aborted at `deleteServerEndpointOnServer`, a step the agent runs on the server. My teardown script was waiting for the endpoint to actually disappear, so it stopped instead of deleting the resource group around it. Unregistering the server in the portal removed the endpoint in under 2 minutes ([RCA-004](docs/rca/rca-004-server-endpoint-delete-offline-server.md)).

## Azure Files with AD DS (AZ-104 gap session)
I joined a storage account to my home Active Directory by hand: a computer account with the `cifs` SPN, AES256 only, its password set to the account's Kerberos key, then AD DS turned on with the domain's details. The storage account's SID matched the computer account, and a synced user got a share-level role. I couldn't mount the share with Kerberos because my ISP blocks port 445, so the test stops at configuration. Everything was reversed and deleted the same day.

Details: [docs/labs/azure-files-ad-ds.md](docs/labs/azure-files-ad-ds.md).

## Bicep and what-if

For both labs, I exported the live resources, wrote Bicep from the export, and ran what-if until it showed only noise I could explain. What-if found real drift each time: share soft delete was off in the core lab, and in Lab 7 the sync service's `useIdentity` and the key rotation policy didn't match. It also showed a hazard: redeploying the share would have erased the metadata and `GhostedRecall` stored access policy File Sync had written onto it, so the template has `deployShare = false` once File Sync owns the share. Deploy steps are in the [runbook](docs/runbooks/deploy-and-teardown.md).

## Problems worth telling

| Report | What happened | Root cause |
|---|---|---|
| [RCA-001](docs/rca/rca-001-unplanned-backup-vault.md) | A Recovery Services vault and a `CanNotDelete` lock appeared after I created a file share | The portal share wizard enables Azure Backup by default |
| [RCA-002](docs/rca/rca-002-private-dns-zone-not-linked.md) | Private endpoint healthy, but the VM resolved the public IP and timed out | The private DNS zone had no link to the client VNet (planned failure) |
| [RCA-003](docs/rca/rca-003-backup-auto-enabled-again.md) | The same vault and lock came back in Lab 7 | Same default. My fix after RCA-001 was a reminder, and a reminder isn't a control. The scripted inventory caught it both times |
| [RCA-004](docs/rca/rca-004-server-endpoint-delete-offline-server.md) | The server endpoint delete was accepted, but the endpoint stayed | The VM was deallocated, so the step that runs on the server aborted |

## Cost and security

Cost Management shows $0.35 for `rg-storage-lab` across both runs: $0.17 storage, $0.16 for the VMs and their Windows licenses, and $0.01 for networking. The private DNS zones and Key Vault rounded to $0.00. I estimated about $1.10 to $1.20 for Lab 7 alone, most of it for the encryption scope ($1 per scope per month with a 30-day minimum). The whole storage line came in at $0.17, so either that charge was prorated or I read the pricing wrong. I haven't confirmed which. A $5 budget covered the lab while it ran.

Anonymous access was off, TLS 1.2 was the minimum, copy scope was limited to my tenant, and data roles were granted at container scope. Shared key stayed on only because M3 used key-based SMB. No keys or SAS tokens are in the repository, keys used in tests were rotated afterward, and the evidence was scanned for key-like strings.

## Repository layout

| Path | Contents |
|---|---|
| `infra/main.bicep`, `main.bicepparam` | Core account, services, containers, share, lifecycle rule, optional private endpoints |
| `infra/modules/private-endpoint.bicep` | Private endpoint, private DNS zone, VNet link (auto-registration off) and zone group |
| `infra/lifecycle-policy.json` | The lifecycle rule, used by the CLI and loaded by Bicep |
| `infra/budget.bicep`, `budget.example.bicepparam` | Cost guardrail |
| `infra/lab7/` | `storage-extras.bicep` (two accounts, object replication, encryption scope, Key Vault and CMK, File Sync cloud side), the replication source module, and an example parameter file |
| `scripts/` | `m4-probe.ps1` (DNS, TCP and managed-identity read from the VM) and `m4-smb-mount.ps1` (SMB mount test) |
| `docs/` | [Core lab](docs/labs/storage-core.md), [Lab 7](docs/labs/storage-extras.md), [Azure Files with AD DS](docs/labs/azure-files-ad-ds.md), [runbook](docs/runbooks/deploy-and-teardown.md), [RCAs](docs/rca/), the original [plan](docs/plan.md), the [interview guide](docs/interview-guide.md), and [evidence](docs/evidence/) for every milestone |

## Limitations

- An SMB write over the private endpoint wasn't verified. Reads, listing and snapshot reads were.
- Role assignments and test data were created by hand, not in code.
- Shared key stayed enabled. Production would turn it off and use Entra Kerberos for Azure Files.
- Central private DNS for every spoke, and DNS Private Resolver for on-premises clients, were described but not built. Service endpoints were covered only on paper, because adding one meant changing my network project's Bicep.
- I didn't run a geo failover (the account never left `Bootstrap`, and `canFailover` was false) or a ZRS conversion.
- The CMK used the account's system identity. A user-assigned identity would allow CMK on the first deployment. Cloud tiering was off, because the server endpoint was on the system volume.
- The Lab 7 template was compared with what-if, not deployed from scratch, so its two-pass CMK order is designed but untested.

Everything ran in my own Azure subscription with test files only, and all of it has been deleted.

# Interview guide

How I talk about this project in an interview. Everything happened in my own lab subscription while I studied for AZ-104, so I call it hands-on lab work, not production experience. The proof is in [`evidence/`](evidence/) and the [root cause reports](rca/).

## The 30-second version
I built the storage controls an Azure administrator owns and broke each one on purpose: access tiers and lifecycle, versioning and soft delete, keys versus SAS versus RBAC, Azure Files, and private endpoints with private DNS on my hub-and-spoke network. A second pass added redundancy, object replication, a customer-managed key and Azure File Sync. I wrote both in Bicep and checked them with what-if. One of my predictions was wrong and one error code didn't match the docs, and I wrote both down. The whole thing cost $0.35.

## 3-5 minute walkthrough
Problem (30 s). A team keeps files in Azure Storage, hands out account keys, leaves the data open to the internet, and doesn't know which tier or retention it needs. I wanted to see each control work and fail, and learn to tell a network problem from a permissions problem.

Access (60 s). As subscription Owner, I couldn't read blobs with Entra sign-in, because Owner has no data actions. A Storage Blob Data Reader role on one container fixed it in about a minute. But Owner can list the keys, and Storage Explorer wrote to a container where I only had Reader, most likely with the account key. Disabling shared key only suspends key-signed SAS tokens; rotating the key revokes them.

Network (90 s). I put a VM in my spoke, where the default route points at a firewall that doesn't exist. The same probe went from timeout, to 403 after the private endpoint, to 200 after I gave the VM's managed identity a role. Then I deleted the private DNS zone's link to the spoke. The endpoint was healthy and the record existed, but the VM got the public IP. The DNS answer gave it away: the CNAME said privatelink, the A record was public. Re-linking fixed it in three seconds.

Lab 7 (60 s). The RA-GRS secondary didn't exist for about 29 minutes after the change. Object replication copied a delete, which I predicted it wouldn't. Disabling the customer-managed key blocked data in under 3 minutes while the account still said Succeeded. And a file put straight into the File Sync share stayed off the server until change detection ran.

Close (20 s). The lessons I'd carry into a job: timeout means network, 403 means identity; a reminder isn't a control, since the backup checkbox caught me twice; and an accepted delete isn't a finished delete.

## 10-minute deep dive (pick by audience)
| Minutes | Topic | Show |
|---|---|---|
| 0-2 | Architecture: the account, the spoke VM, two private endpoints, two zones | README diagram |
| 2-4 | Timeout, 403, 200 with one probe script; effective routes | [`m4-03`](evidence/m4-03-baseline.txt), [`m4-04`](evidence/m4-04-blob-private-endpoint.txt), [Core lab](labs/storage-core.md) |
| 4-5 | The unlinked zone: endpoint, then record, then links | [RCA-002](rca/rca-002-private-dns-zone-not-linked.md), [`m4-05`](evidence/m4-05-dns-link-failure.txt) |
| 5-6 | Control plane versus data plane, SAS revocation, Storage Explorer | [`m2-04`](evidence/m2-04-shared-key-disabled.txt), [`m5-04`](evidence/m5-04-storage-explorer.txt) |
| 6-8 | CMK revoke and restore; replication isn't backup; `lastSyncTime` | [Lab 7](labs/storage-extras.md), [`lab7-01`](evidence/lab7-01-redundancy.txt) to [`lab7-03`](evidence/lab7-03-encryption.txt) |
| 8-9 | What-if triage: real drift versus noise, the File Sync share hazard | [`lab7-05`](evidence/lab7-05-bicep-whatif.txt) |
| 9-10 | Teardown order and RCA-004 | [RCA-004](rca/rca-004-server-endpoint-delete-offline-server.md) |

## Problems worth telling (situation, action, result)
| Story | What happened | What I did | Result |
|---|---|---|---|
| A healthy endpoint nobody could reach | Planned failure: the VM resolved the public IP and timed out | Checked the endpoint state, then the A record, then the VNet links | No link to the spoke; re-linked and got 200 three seconds later ([RCA-002](rca/rca-002-private-dns-zone-not-linked.md)) |
| The same checkbox, twice | A Recovery Services vault and a delete lock appeared after creating a file share, in both labs | A scripted inventory caught it before any backup ran; I removed it in order: stop protection, unregister, vault | No backup was billed. Shares now come from code ([RCA-001](rca/rca-001-unplanned-backup-vault.md), [RCA-003](rca/rca-003-backup-auto-enabled-again.md)) |
| A delete that never finished | The server endpoint DELETE was accepted, but the endpoint stayed | My teardown waited for it to disappear and stopped; I found the workflow aborted at the step that runs on the server | Unregistering the server cleared it in under 2 minutes ([RCA-004](rca/rca-004-server-endpoint-delete-offline-server.md)) |
| A prediction I got wrong | I said object replication wouldn't copy deletes | Tested it: the delete replicated | Recovered from a previous version on the source ([`lab7-02`](evidence/lab7-02-object-replication.txt)) |
| My own scripts lying to me | `@($null).Count` returned 1, a pipe in a JMESPath query broke under `az.cmd`, `Select-Object -First` hid exit codes | Treated a blank or odd result as a question and re-checked with raw output | Corrections are appended in the evidence, never rewritten |

## Questions I expect
**Q: An app in a spoke can't reach a storage account that has a private endpoint. Where do you start?**
Resolve the name from the client. If it returns the public IP with a privatelink CNAME, the private zone isn't linked to that VNet. If it returns the private IP, test TCP 443, then look at authorization. A timeout means the request never arrived, so it's DNS, routing or a firewall. A 403 means storage answered and refused, so it's identity or RBAC. In my lab the unlinked zone gave a timeout, and re-linking fixed it about 3 seconds later.

**Q: Why can't a subscription Owner read blobs with Entra auth?**
Owner has `actions: *` but no `dataActions`, and reading blob data is a data action. It needs a Storage Blob Data role. I gave myself Storage Blob Data Reader on one container, and it worked about 1.1 minutes later. Owner can still list the account keys, which is why key-based access kept working for me, and why shared key should be off.

**Q: How do you revoke a leaked SAS?**
It depends on what signed it. A service SAS tied to a stored access policy: delete the policy, and only those tokens die. A service SAS without a policy: rotate the key that signed it; mine stopped working within about 15 seconds. A user delegation SAS: revoke the user delegation keys or remove the signer's role. Disabling shared key alone only suspends key-signed tokens; mine worked again when I turned shared key back on.

**Q: Archive or Cold?**
Archive is offline: you can read the properties but not the content, and High-priority rehydration took about 44 minutes for me. Standard priority can take up to 15 hours. Cold is online, cheaper to store than Cool, with a 90-day minimum. Pick Archive only for data you can wait hours for.

**Q: You disabled a customer-managed key. What happens, and how fast?**
Reads and writes on data under that key failed with 403 `KeyVaultEncryptionKeyNotFound` after 171 seconds. The account still showed `Succeeded`, so resource health won't tell you; you'd alert on failed requests. Data in an encryption scope with its own Microsoft-managed key stayed readable. Re-enabling took 567 seconds to restore access, so revoking is fast and undoing it is slow.

**Q: A user says a file they put in the Azure file share isn't on the on-premises server.**
That's expected. The server learns about changes made directly in the share only through cloud change detection, which can take up to 24 hours. Mine was still missing after 612 seconds and arrived 92 seconds after I triggered change detection. Write through the server endpoint, or run `Invoke-AzStorageSyncChangeDetection` after direct changes.

**Q: Is object replication a backup?**
No. Overwrites and deletes both replicate; I tested the delete expecting it wouldn't, and it did. Protection against a delete comes from versioning and soft delete on the source, which is where I recovered it from.

**Q: What does what-if not tell you?**
It shows noise, meaning properties Azure returns that you didn't set, and it doesn't see data plane changes. My share soft delete drift had no matching event in the activity log. It also can't tell you that a service has written its own state onto a resource: File Sync had, and redeploying the share would have wiped it.

**Q: What would you change for production?**
`allowSharedKeyAccess = false` with identity-based SMB (Entra Kerberos), enforced by Azure Policy. Central `privatelink` zones linked to every spoke, or DNS Private Resolver for on-premises clients, all in code. ZRS or GZRS instead of LRS, depending on recovery objectives. Diagnostic settings to Log Analytics with alerts on denied requests. Role assignments and the budget in code, deployed by a pipeline. And an Azure Policy audit for Recovery Services vaults in lab resource groups.

## Practice (answer out loud, without notes)
1. Why did the CLI need `--auth-mode login` versus `key`, and which one did AzCopy use?
2. What would change if the spoke had a real firewall at 10.0.1.4?
3. How would you give on-premises users access to the private endpoint?
4. Why is auto-registration off on a privatelink zone link?
5. A service endpoint is free and a private endpoint isn't. Why choose the private endpoint?
6. How do you convert an RA-GRS account to ZRS or GZRS, and why didn't the portal offer ZRS?
7. What does object replication need on the source and the destination?
8. How would you rotate the customer-managed key, and what does an empty key version mean?
9. How would cloud tiering change the File Sync teardown?

### Model answers
Check your own answers against these. Don't memorize them; an answer recited word for word sounds rehearsed.

**1. `--auth-mode login` versus `key`.** With `login`, the CLI uses my Entra token, so it needs a Storage Blob Data role. With `key`, the CLI calls `listKeys` on the control plane (Owner can) and signs the request with the key, which skips RBAC. When I disabled shared key, `key` mode stopped and `login` kept working. AzCopy used my Entra token: with `AZCOPY_AUTO_LOGIN_TYPE=AZCLI` it reused my `az login` session, which is why a Reader upload was refused with 403 ([`m2-04`](evidence/m2-04-shared-key-disabled.txt), [`m5-02`](evidence/m5-02-azcopy-denied.txt)).

**2. A real firewall at 10.0.1.4.** The baseline wouldn't time out. Public-bound traffic would go through the firewall, and whether it reached storage would depend on its rules. Traffic to the private endpoint wouldn't change: 10.1.1.5 is inside the VNet's own address range, and that route is more specific than `0.0.0.0/0`, so it never goes to the firewall.

**3. On-premises users.** They need a network path (VPN or ExpressRoute) and DNS that returns the private IP. The standard pattern is an Azure DNS Private Resolver with an inbound endpoint in a VNet linked to the private zone, and a conditional forwarder on the on-premises DNS server pointing at that inbound endpoint. Microsoft's guidance is to forward the public zone, `blob.core.windows.net`, not the `privatelink` one. I described this but didn't build it.

**4. Auto-registration off.** Auto-registration creates A records for the VMs in a linked VNet. A `privatelink` zone should hold only the private endpoint records, not VM hostnames. Also, a VNet can have auto-registration with only one private zone, so using it here would block it for the zone that should own VM names. My Bicep module sets `registrationEnabled: false` for that reason.

**5. Private endpoint over a service endpoint.** A service endpoint is free, but the account keeps its public IP, the path it opens isn't limited to my account, and it doesn't help on-premises clients. A private endpoint gives one specific account a private IP in my VNet, lets me disable public access entirely, and works from on-premises over VPN or ExpressRoute. It costs an hourly charge plus data processing; mine were about $0.01 per hour each. For data that must not be reachable from the internet, that's worth it.

**6. RA-GRS to ZRS or GZRS.** Per Microsoft's redundancy docs, there's no direct move from RA-GRS to ZRS: you switch to LRS first, then request a conversion to ZRS. Going to RA-GZRS is its own conversion. Zonal conversions have no completion SLA and can take weeks, and archived blobs have to be rehydrated first. That explains why the portal didn't offer ZRS while my account was RA-GRS. I didn't run a conversion.

**7. Object replication prerequisites.** Versioning on both accounts and change feed on the source. Both have to be general-purpose v2 or premium block blob, and it copies block blobs only. When I tried without versioning, the policy was refused with `RequiredFeatureDisabled`. The policy is created on the destination first, then applied to the source with the same policy ID.

**8. Rotating the CMK.** Rotation happens in Key Vault: create a new key version, by hand or with a rotation policy. My account's key reference had no version, which means automatic updates: Azure Storage checks the vault once a day and moves to the newest version. So after rotating, wait 24 hours before disabling the old version. With a pinned version, you'd update the account yourself.

**9. Cloud tiering and teardown.** With tiering on, many files on the server are only stubs, and the data lives in the share. If you delete the server endpoint without recalling them, those stubs become orphaned and unreadable on the server. Microsoft's steps are to disable tiering, recall all files, and wait for a final sync before deleting the endpoint, if the server needs to keep the full data. Mine had tiering off, so this didn't apply, but the docs say tiered files can exist even when tiering was never turned on, so I'd still check.

## Honest limits
- It's a lab: synthetic files, and each pass was torn down within two days of being built.
- I never verified an SMB write over the private endpoint.
- I didn't run a geo failover or a ZRS conversion.
- The Lab 7 template was compared with what-if, not deployed from scratch.
- On-premises DNS and service endpoints are things I can explain, not things I built.

## AZ-104 objectives this covers
| Area | Where | AZ-104 domain |
|---|---|---|
| Storage accounts, redundancy, access tiers, lifecycle, versioning, soft delete | [Core lab](labs/storage-core.md) M1, [Lab 7](labs/storage-extras.md) M1 | Implement and manage storage |
| Keys, SAS, stored access policies, RBAC data roles, Entra auth | Core lab M2, M5 | Implement and manage storage |
| Object replication, encryption scopes, customer-managed keys | Lab 7 M2, M3 | Implement and manage storage |
| Azure Files, snapshots, Azure File Sync | Core lab M3, Lab 7 M4, [RCA-004](rca/rca-004-server-endpoint-delete-offline-server.md) | Implement and manage storage |
| Storage firewall, private endpoints, private DNS, effective routes | Core lab M4, [RCA-002](rca/rca-002-private-dns-zone-not-linked.md) | Implement and manage virtual networking |
| Managed identities, role assignments at container scope | Core lab M4, Lab 7 M3 and M4 | Manage Azure identities and governance |
| Bicep, what-if, budgets, resource locks | M6, Lab 7 M5, [RCA-001](rca/rca-001-unplanned-backup-vault.md) | Deploy and manage Azure compute resources; Manage Azure identities and governance |

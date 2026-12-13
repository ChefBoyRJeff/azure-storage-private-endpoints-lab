# AZ-104 gap session: Azure Files with on-premises AD DS

[Back to the README](../../README.md)

12-12-2026 · Status: configured, verified as far as my network allows, reversed and deleted the same day · Storage account: `stgaps...` in `rg-az104-gaps` · Domain: my home Active Directory, `ad.larkspur.home.arpa` · Evidence: [`gaps-01-azure-files-ad-ds.txt`](../evidence/gaps-01-azure-files-ad-ds.txt)

## Why I did it

The core lab used Entra ID and SAS for blobs, and storage account keys for the file share. Identity-based access to Azure Files was the main storage gap left from my AZ-104 coverage review. I have a real domain at home (domain controller `lark-dc01`, with Entra Connect Sync from one OU), so I could do the on-premises AD DS version instead of reading about it.

## How it works

The storage account joins the domain as a computer account. A user signs in to the domain, gets a Kerberos ticket for `cifs/<account>.file.core.windows.net`, and presents it over SMB. Azure then checks two layers:

1. **Share level:** an Azure RBAC role on the share (for example Storage File Data SMB Share Contributor). It has to be given to a **hybrid** identity, a user synced from AD to Entra ID, because Azure matches the Kerberos ticket's AD SID to that user.
2. **Directory and file level:** normal Windows ACLs on the files.

## What I did

I used the manual method instead of the AzFilesHybrid module (not installed on my PC). The AD cmdlets ran on `lark-dc01` over PowerShell remoting, with credentials I typed into a prompt.

| Step | Result |
|---|---|
| SMB settings | Kerberos allowed (no restriction set, so the default of all methods applies) |
| Kerberos key | `kerb1` created on the storage account (88 characters, never printed) |
| Computer account | `CN=stgaps-files` in a new OU `AzureFiles-Gaps`; SPN `cifs/<account>.file.core.windows.net`; encryption types **16 = AES256 only**; password set to `kerb1` |
| Enable AD DS on the account | Identity source **AD**; domain, NetBIOS name, forest, domain GUID and SID set; the account's SID **matches** the computer account |
| Share-level role | Storage File Data SMB Share Contributor on `share-gaps` for one synced user from `OU=Larkspur Users` |

## What I could test, and what I couldn't

| Check | Result |
|---|---|
| DNS for the file endpoint, from `lark-dc01` | Resolves |
| TCP 443 from `lark-dc01` | Open |
| TCP 445 from `lark-dc01` and from my PC | **Blocked**, as expected. My ISP blocks outbound 445, the same finding as in the core lab |
| `klist get cifs/<account>.file.core.windows.net` on `lark-dc01` | `0x8009030e`, "No credentials are available in the security package" |

So the configuration is proven on both sides (the SIDs match and the identity source is AD), but **I never mounted the share with a Kerberos ticket.** Port 445 is blocked, so a mount from home can't work.

My explanation for the `klist` error is that the remoting session had no Kerberos ticket of its own to request a service ticket with, which is how a remote PowerShell session normally works. A test from an interactive sign-in on a domain-joined machine would settle it. I didn't run one.

To finish the test end to end I'd need a path for port 445: a VPN into Azure, or a domain-joined VM in Azure that can reach the domain controller.

## Reversal

Everything was undone right after the test, in reverse order:

- role assignment removed (0 left at share scope)
- AD DS turned off on the account (identity source back to none)
- computer account and OU deleted from `lark-dc01`
- storage account deleted

## Limitations

- No mount and no directory-level (Windows ACL) test, for the reasons above.
- One user and one role. I didn't test a default share-level permission for all authenticated users.
- Entra Kerberos (the cloud-only option) wasn't tested.

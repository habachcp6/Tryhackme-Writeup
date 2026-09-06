---
type: writeup
platform: TryHackMe
category: Active Directory, Privilege Escalation
tags: [active-directory, acl-abuse, constrained-delegation, bloodhound, impacket]
created: 2026-05-30
---

# Reset (TryHackMe)

## 1. Overview
- **Target**: 10.48.139.162 (thm.corp / HAYSTACK)
- **Goal**: Obtain `user.txt` and `root.txt` flags.
- **Key Concepts**: AS-REP Roasting, BloodHound ACL Analysis, `ForceChangePassword` Abuse, Protocol Transition, Constrained Delegation (S4U2Proxy).

## 2. Attack Chain
1. **Initial Access**: Obtained initial user `TABATHA_BRITT` credentials (`marlboro(1985)`) via AS-REP Roasting and Hashcat.
2. **BloodHound Recon**: Mapped the AD environment. Discovered `TABATHA_BRITT` has `GenericAll` over `SHAWNA_BRAY`.
3. **ACL Abuse (Password Resets)**:
   - Reset `SHAWNA_BRAY`'s password to `Password123!@` using `rpcclient` (GenericAll).
   - `SHAWNA_BRAY` has `ForceChangePassword` on `CRUZ_HALL`. Reset `CRUZ_HALL`'s password.
   - `CRUZ_HALL` has `ForceChangePassword` on `DARLA_WINTERS`. Reset `DARLA_WINTERS`'s password.
4. **Constrained Delegation**:
   - `DARLA_WINTERS` has `TrustedToAuth` (Protocol Transition) enabled and `AllowedToDelegate` to `cifs/HAYSTACK`.
   - Used Impacket's `getST.py` to forge a Service Ticket (S4U2Proxy) impersonating `Administrator` for the `cifs/HAYSTACK` service.
   - Command: `getST.py -spn cifs/HAYSTACK.thm.corp -impersonate Administrator 'thm.corp/DARLA_WINTERS:Password123!@' -dc-ip 10.48.139.162`
5. **Post-Exploitation**:
   - Exported the forged `.ccache` ticket.
   - Used `wmiexec.py -k -no-pass` to read flags from the Domain Controller.
   - Root Flag: `C:\Users\Administrator\Desktop\root.txt`
   - User Flag: `C:\Users\automate\Desktop\user.txt`

## 3. Key Learnings
- **Chain of ACLs**: Sometimes the path to Domain Admin isn't a single jump, but a chained sequence of password resets across multiple users.
- **Protocol Transition**: `TrustedToAuth` is highly dangerous because it allows a user to request tickets on behalf of ANY other user (including Administrator) without needing their password.

## 4. Automation Scripts
See `D:\CTF-test\.agent\scripts\update_technique_index.py` for indexing this writeup into the Vault.

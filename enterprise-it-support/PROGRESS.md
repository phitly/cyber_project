# Enterprise IT Support & Hybrid Identity Lab — Progress Log

Last updated: 2026-11-03

This log preserves dated setup notes and records later user-confirmed milestones. **Observed output** identifies results whose command output was shared in chat. **User-confirmed** identifies results reported by the user without new command output or screenshots committed to this repository. Historical headings use **verified** for user-confirmed configuration and, where quoted, observed command output; they do not imply committed screenshots. **Pending** identifies work not yet confirmed complete. No passwords, recovery keys, tokens, or other secrets are recorded here.

## Dated checkpoints

### 2026-10-26 — Phase 1: server VM (verified)

- Created **DC01** in VirtualBox with **Windows Server 2025 Standard Evaluation (Desktop Experience)**.
- Allocated **4 GB RAM**, **2 CPUs**, and a **60 GB dynamically allocated VDI**.
- Installed VirtualBox Guest Additions; shared clipboard is working.

### 2026-10-26 — Phase 2: network and AD DS preparation (verified)

- **Ethernet** uses VirtualBox NAT and received **10.0.2.15** with a default gateway through NAT.
- **Ethernet 2** uses the VirtualBox **Internal Network** named **Enterprise-Lab** and has **192.168.100.10/24** with no default gateway.
- Both interfaces use **192.168.100.10** as their DNS client address. DNS registration is disabled on the NAT interface and enabled on the internal interface.
- Installed the **Active Directory Domain Services (AD DS)** server role.

### 2026-10-26 — Phase 3: first domain controller (verified)

- Promoted DC01 into a new forest, **corp.example.test**, with NetBIOS name **CORP**; DNS server and Global Catalog were selected. DC01 restarted and the user signed in to the domain.
- Observed `Get-ADDomain | Select-Object DNSRoot,NetBIOSName`: `corp.example.test`, `CORP`.
- Observed `Get-ADDomainController | Select-Object HostName,IPv4Address,IsGlobalCatalog`: `DC01.corp.example.test`, `192.168.100.10`, `True`.
- Observed `Get-Service NTDS,DNS,Netlogon | Select-Object Name,Status`: all three **Running**.
- `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Server 192.168.100.10 -Type SRV` returned `dc01.corp.example.test` on port **389**. The `corp.example.test` and `gc._msdcs.corp.example.test` A lookups both returned **192.168.100.10**.
- Found two `DC01` host A records: **192.168.100.10** and unwanted NAT address **10.0.2.15**. `Get-DnsClient` confirmed registration disabled on Ethernet (NAT) and enabled on Ethernet 2. The user confirmed DNS Manager's server **Interfaces** and the zone **Name Servers** list use **192.168.100.10** only; the unwanted NAT A record was removed. A later `Get-DnsServerResourceRecord -ZoneName corp.example.test -Name DC01 -RRType A` listed only **192.168.100.10**, and `nslookup dc01.corp.example.test 192.168.100.10` returned only **192.168.100.10**. An earlier `Resolve-DnsName` result still showed both addresses; whether that was cached was not established.
- `Get-DnsServerForwarder` reported **fd17:625c:f037:2::3** and `UseRootHint: True`. `Resolve-DnsName example.com -Server 192.168.100.10` returned public A and AAAA answers. External name resolution works; these outputs alone do not establish whether the forwarder or root hints supplied the answer.

### 2026-10-27 — Post-restart verification (verified)

- DC01 restarted after Windows Update; the user reported the update step was handled.
- `dcdiag /test:Advertising` passed after restart.
- `nslookup dc01.corp.example.test 192.168.100.10` returned only **192.168.100.10** after restart. An earlier `Resolve-DnsName` response included **10.0.2.15**, but the refreshed authoritative zone view and direct DNS query did not; the source of the extra local resolution result was not established.
- `net share` showed both **NETLOGON** and **SYSVOL**.
- `dcdiag /test:DNS /DnsRecordRegistration` passed its main DNS test. It warned about the DHCP NAT adapter and missing A registrations on that adapter; DNS registration is intentionally disabled there.

## Planned checks as of 2026-10-27 (historical)

1. If a complete AD inventory is needed, capture the properties not included in the selections above:
   ```powershell
   Get-ADDomain | Select-Object Forest, DomainMode, PDCEmulator
   Get-ADDomainController -Identity DC01 | Select-Object Domain, Forest
   ```
2. Confirm the Windows 11 client can reach **192.168.100.10** and resolve the DC locator SRV record through that DNS server. The client join and OUs, users, groups, and GPOs remain pending.

## Planned next phases as of 2026-10-27 (historical)

- **Windows 11 client — pending at that checkpoint:** attach it to **Enterprise-Lab**, set its DNS server to **192.168.100.10**, verify DC discovery, then join **corp.example.test** and record the result. On the client, after connectivity and DNS checks:
  ```powershell
  Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Server 192.168.100.10 -Type SRV
  Add-Computer -DomainName corp.example.test -Credential (Get-Credential 'CORP\Administrator') -Restart
  ```
  Enter credentials only in the secure prompt; never commit them.
- **Directory structure and policy — pending at that checkpoint:** design and create OUs, users, groups, and GPOs; test and document each result.
- Update this log after each phase with the date, commands run, observed results, and redacted evidence. Do not publish passwords or secrets.

## Earlier Enterprise IT Support checkpoint — user-confirmed by 2026-11-03

The following milestones were reported by the user after the 2026-10-27 checkpoint. Their exact completion dates were not recorded. No new screenshots or command transcripts for these milestones are committed here.

- **Windows 11 domain client:** **WIN11-CLIENT01** successfully joined **corp.example.test**. AD DNS connectivity and a domain sign-in as **Alice** were confirmed by the user.
- **Active Directory organization:** Created the **Employees** OU and an **IT** OU nested beneath it. Created **Alice Johnson** and **Bob Smith**. Alice is a member of the **IT-Staff** global security group; Bob is not.
- **IT share and permissions:** Created `C:\CompanyShares\IT` on DC01 and shared it as `\\DC01\IT`. **IT-Staff** has **NTFS Modify** and **SMB Change/Read** permissions.
- **Access test:** From the Windows 11 client, Alice successfully created and saved `Alice-Test.txt` in the IT share. Bob received **Access Denied** when attempting access. These outcomes are user-confirmed; no file or permission listing has been captured in this repository.
- **Workstation organization:** Created the **Workstations** OU. Moving **WIN11-CLIENT01** into that OU is **unconfirmed**.
- **Phase 6 — Group Policy:** No GPO has been configured or tested yet.

### Next steps at that checkpoint (historical)

1. Confirm the **WIN11-CLIENT01** computer object is inside the **Workstations** OU; move it there if needed.
2. Configure the first workstation GPO in Phase 6, then record the policy settings, scope, and observed client result.
3. Add redacted evidence when available. Do not commit credentials, private keys, or sensitive data.

## 2026-11-03 — Earlier GLPI scope update (historical plan)

GLPI is the planned help desk / ITSM platform for the Enterprise IT Support & Active Directory Lab. Installation/integration and all 15 realistic ticket simulations remain **PLANNED**; no completion is claimed. Tickets will cover identity/access, file sharing, networking/DNS, Group Policy, and Windows troubleshooting using intake → prioritization → investigation → resolution → verification → documentation. See the [project overview](README.md#glpi-help-desk--itsm) for the workflow and planned records. Existing verified and user-confirmed milestones above retain their original evidence status.

## 2026-11-03 — Foundation to GLPI: latest checkpoint

User-confirmed milestones below supersede the earlier pending statuses. No new screenshots or command transcripts are committed.

- **Domain foundation:** DC01 runs Windows Server 2025 with AD DS and DNS for **corp.example.test**.
- **Windows client:** WIN11-CLIENT01 joined the domain; connectivity and Alice's domain sign-in were verified.
- **Users and shared folder:** Alice and Bob accounts and the IT-Staff security group were created. IT folder permissions were verified: Alice could save a file; Bob was denied access.
- **Workstation policy:** Workstations OU created; the **10-minute inactivity lock GPO** was verified on the client.
- **GLPI server:** Ubuntu Server **24.04.5** VM **GLPI-SERVER** uses NAT plus **Enterprise-Lab**, with lab address **192.168.100.30**. SSH access is working.
- **Ticketing platform:** Docker/Compose, **GLPI 12.0.1**, and **MariaDB** deployed. Database setup through the command line completed; GLPI web login from **WIN11-CLIENT01** verified.

### Next steps

1. Change the default GLPI administrator password; completion is **not yet confirmed**.
2. Configure the help desk.
3. Continue Bob's login ticket, which is **started but unresolved**.
4. Simulate and document **15 tickets**; this work is **not yet completed**.

For each ticket, record the issue, checks, fix, and verification before marking it resolved. GLPI domain integration remains unconfirmed. Never commit passwords or `.env` secrets.

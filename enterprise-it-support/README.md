# Enterprise IT Support & Active Directory Lab

Windows Server and client administration lab with GLPI planned as its IT help desk / ITSM ticketing platform. See the [progress log](PROGRESS.md) for dated checkpoints, verification commands, and next steps.

## Status through 2026-10-27

- **Verified:** DC01 runs Windows Server 2025 Standard Evaluation (Desktop Experience) in VirtualBox. NAT Ethernet has 10.0.2.15; internal Ethernet 2 has 192.168.100.10/24. The AD DS role is installed; DC01 was promoted into the corp.example.test forest, restarted, and signed in to the domain. The user confirmed NTDS, DNS, and Netlogon are running.
- **Verified on DC01:** domain name and NetBIOS name, DC01's internal IPv4 address and Global Catalog status, running NTDS/DNS/Netlogon, AD locator SRV record, internal-only DC01 host A record after cleanup, and external DNS resolution. See the progress log for commands and observed results.
- **Verified after restart:** `dcdiag /test:Advertising` passed; `nslookup dc01.corp.example.test 192.168.100.10` returned only 192.168.100.10; NETLOGON and SYSVOL shares were present. The user reported Windows Update was handled.
- **Diagnostic note:** `dcdiag /test:DNS /DnsRecordRegistration` passed its main DNS test but warned that the DHCP NAT adapter lacks A registrations. That adapter is intentionally excluded from DNS registration. The configured IPv6 forwarder and root-hint fallback were observed, but the path used for the successful external lookup was not isolated.
## Current user-confirmed progress through 2026-11-03

The [progress log](PROGRESS.md) records later user-confirmed milestones: WIN11-CLIENT01 joined corp.example.test, reached AD DNS, and signed in as Alice; Employees and nested IT OUs, Alice and Bob accounts, the IT-Staff group, and the IT share were created. Alice could create and save a test file; Bob was denied access. Supporting screenshots or command transcripts for these later milestones are not committed.

The Workstations OU exists; moving the client into it remains unconfirmed. Phase 6 Group Policy configuration and testing remain pending.

## GLPI help desk / ITSM — PLANNED

**GLPI installation and integration: PLANNED. Ticket simulations: PLANNED (15 tickets).** No GLPI deployment, integration, or completed ticket simulations have been verified.

The Enterprise IT Support & Active Directory Lab will use GLPI as its IT help desk / IT service management (ITSM) ticketing platform. After installation and integration, 15 realistic help desk tickets will be managed in GLPI across identity/access, file sharing, networking/DNS, Group Policy, and Windows troubleshooting.

Each ticket will follow the lifecycle **intake → prioritization → investigation → resolution → verification → documentation**. Planned records will capture the reported symptoms and impact, priority, investigation steps and evidence, resolution, verification results, and final documentation. Existing lab configuration and access checks are prerequisites; they do not count as completed GLPI ticket simulations.


## Folders

- [`docs/`](docs/) — verified setup notes and future procedures.
- [`screenshots/`](screenshots/) — future redacted visual evidence.
- [`diagrams/`](diagrams/) — future network and system diagrams.
- [`powershell/`](powershell/) — future tested automation scripts.

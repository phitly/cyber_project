# Enterprise IT Support & Active Directory Lab

Windows Server and client administration lab with GLPI deployed as its IT help desk / ITSM ticketing platform. See the [progress log](PROGRESS.md) for dated checkpoints, verification commands, and next steps.

## Status through 2026-10-27

- **Verified:** DC01 runs Windows Server 2025 Standard Evaluation (Desktop Experience) in VirtualBox. NAT Ethernet has 10.0.2.15; internal Ethernet 2 has 192.168.100.10/24. The AD DS role is installed; DC01 was promoted into the corp.example.test forest, restarted, and signed in to the domain. The user confirmed NTDS, DNS, and Netlogon are running.
- **Verified on DC01:** domain name and NetBIOS name, DC01's internal IPv4 address and Global Catalog status, running NTDS/DNS/Netlogon, AD locator SRV record, internal-only DC01 host A record after cleanup, and external DNS resolution. See the progress log for commands and observed results.
- **Verified after restart:** `dcdiag /test:Advertising` passed; `nslookup dc01.corp.example.test 192.168.100.10` returned only 192.168.100.10; NETLOGON and SYSVOL shares were present. The user reported Windows Update was handled.
- **Diagnostic note:** `dcdiag /test:DNS /DnsRecordRegistration` passed its main DNS test but warned that the DHCP NAT adapter lacks A registrations. That adapter is intentionally excluded from DNS registration. The configured IPv6 forwarder and root-hint fallback were observed, but the path used for the successful external lookup was not isolated.
## Current user-confirmed progress through 2026-11-03

The [progress log](PROGRESS.md) records later user-confirmed milestones: WIN11-CLIENT01 joined corp.example.test, reached AD DNS, and signed in as Alice; Employees and nested IT OUs, Alice and Bob accounts, the IT-Staff group, and the IT share were created. Alice could create and save a test file; Bob was denied access. Supporting screenshots or command transcripts for these later milestones are not committed.

The Workstations OU exists, and the 10-minute inactivity lock GPO was verified on the client.

## GLPI help desk / ITSM

- **Deployed:** Ubuntu Server 24.04.5 VM **GLPI-SERVER**, with NAT and the **Enterprise-Lab** network at **192.168.100.30**.
- **Setup complete:** SSH access, Docker and Compose, **GLPI 12.0.1** with **MariaDB**, and database setup through the command line.
- **Verified:** GLPI web login from **WIN11-CLIENT01**.
- **Next:** Change the default GLPI administrator password (not yet confirmed), then configure the help desk.
- **Tickets:** 15 simulations and their documentation remain unfinished. Bob's login ticket has started and is unresolved.

These milestones are user-confirmed; new screenshots or command transcripts are not committed. GLPI domain integration has not been confirmed. Keep passwords and `.env` secrets out of GitHub.

## Folders

- [`docs/`](docs/) — verified setup notes and future procedures.
- [`screenshots/`](screenshots/) — future redacted visual evidence.
- [`diagrams/`](diagrams/) — future network and system diagrams.
- [`powershell/`](powershell/) — future tested automation scripts.

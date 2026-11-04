# Cyber Project

A hands-on IT support, systems administration, and security lab portfolio. The Enterprise IT Support & Active Directory Lab now has **GLPI** deployed. Help desk setup and 15 ticket simulations are next. This repository records completed configuration separately from planned work so each project reflects its actual state.

## Current status

| Area | Status | Scope |
| --- | --- | --- |
| [Enterprise IT Support](enterprise-it-support/) | In progress | Windows Server 2025 AD/DNS; Windows 11 domain client; OU, group, and share access checks completed; 10-minute inactivity lock GPO verified; GLPI deployed; help desk setup and 15 ticket simulations pending |
| [Linux Administration](linux-administration/) | In progress — Phase 1 complete | Ubuntu Server VM, networking, SSH key login, and package updates; [progress log](linux-administration/PROGRESS.md) |
| [SOC / SIEM Lab](soc-siem-lab/) | Planned | Security monitoring and investigation exercises |

## Lab setup and user-confirmed progress

VirtualBox runs **DC01**, a Windows Server 2025 Standard Evaluation (Desktop Experience) VM with **4 GB RAM**, **2 CPUs**, and a **60 GB dynamic VDI**. Its NAT adapter has **10.0.2.15**; internal **Ethernet 2** has **192.168.100.10/24**. The AD DS role is installed, and DC01 was promoted into the **corp.example.test** forest. The user confirmed domain sign-in and running NTDS, DNS, and Netlogon services.

AD domain and controller identity, services, AD locator SRV, the internal DC01 host record, and external DNS resolution were checked. After a restart on 2026-10-27, DC01 passed the Advertising test; a direct DNS query returned only 192.168.100.10; and NETLOGON and SYSVOL shares were present. The user reported Windows Update was handled. The user confirms that **WIN11-CLIENT01** joined **corp.example.test**, reached AD DNS, and signed in as the domain user Alice. **Employees** and nested **IT** OUs, the **IT-Staff** global security group, and an **IT** share on DC01 are configured. Alice could create and save a test file from the client; Bob was denied access. A **Workstations** OU exists, and the **10-minute inactivity lock GPO** was verified on the client. These newer results are user confirmations; supporting screenshots or command output are not committed. See the [dated progress log](enterprise-it-support/PROGRESS.md).

## GLPI help desk / ITSM

- **Deployed:** Ubuntu Server 24.04.5 VM **GLPI-SERVER**, with NAT and the **Enterprise-Lab** network at **192.168.100.30**.
- **Setup complete:** SSH access, Docker and Compose, **GLPI 12.0.1** with **MariaDB**, and database setup through the command line.
- **Verified:** GLPI web login from **WIN11-CLIENT01**.
- **Next:** Change the default GLPI administrator password (not yet confirmed), then configure the help desk.
- **Tickets:** 15 simulations and their documentation remain unfinished. Bob's login ticket has started and is unresolved.

These milestones are user-confirmed; new screenshots or command transcripts are not committed. GLPI domain integration has not been confirmed. Keep passwords and `.env` secrets out of GitHub.

## Repository layout

- [`enterprise-it-support/`](enterprise-it-support/) — Windows Server lab notes and future evidence.
  - [`PROGRESS.md`](enterprise-it-support/PROGRESS.md) — dated checkpoints and next verification commands.
  - [`docs/`](enterprise-it-support/docs/) — configuration notes and procedures.
  - [`screenshots/`](enterprise-it-support/screenshots/) — future redacted screenshots.
  - [`diagrams/`](enterprise-it-support/diagrams/) — future architecture diagrams.
  - [`powershell/`](enterprise-it-support/powershell/) — future PowerShell scripts.
- [`linux-administration/`](linux-administration/) — Linux Systems Administration & Troubleshooting Lab; [Phase 1 progress](linux-administration/PROGRESS.md).
- [`soc-siem-lab/`](soc-siem-lab/) — planned SOC/SIEM work.

## Documentation standard

Completed items are labeled by their evidence source; later Windows client and access-control milestones are user-confirmed without repository evidence. Planned steps remain labeled as planned until tested and documented. Do not commit credentials, private keys, tokens, or sensitive lab data. Review screenshots and command output before publishing them.

# Cyber Project

A hands-on IT support, systems administration, and security lab portfolio. The Enterprise IT Support & Active Directory Lab plans to use **GLPI** for 15 realistic help desk ticket simulations. GLPI installation/integration and ticket simulations are **PLANNED**. This repository records completed configuration separately from planned work so each project reflects its actual state.

## Current status

| Area | Status | Scope |
| --- | --- | --- |
| [Enterprise IT Support](enterprise-it-support/) | In progress | Windows Server 2025 AD/DNS; Windows 11 domain client; OU, group, and share access checks completed; Phase 6 GPO pending; GLPI installation/integration and 15 ticket simulations PLANNED |
| [Linux Administration](linux-administration/) | In progress — Phase 1 complete | Ubuntu Server VM, networking, SSH key login, and package updates; [progress log](linux-administration/PROGRESS.md) |
| [SOC / SIEM Lab](soc-siem-lab/) | Planned | Security monitoring and investigation exercises |

## Lab setup and user-confirmed progress

VirtualBox runs **DC01**, a Windows Server 2025 Standard Evaluation (Desktop Experience) VM with **4 GB RAM**, **2 CPUs**, and a **60 GB dynamic VDI**. Its NAT adapter has **10.0.2.15**; internal **Ethernet 2** has **192.168.100.10/24**. The AD DS role is installed, and DC01 was promoted into the **corp.example.test** forest. The user confirmed domain sign-in and running NTDS, DNS, and Netlogon services.

AD domain and controller identity, services, AD locator SRV, the internal DC01 host record, and external DNS resolution were checked. After a restart on 2026-10-27, DC01 passed the Advertising test; a direct DNS query returned only 192.168.100.10; and NETLOGON and SYSVOL shares were present. The user reported Windows Update was handled. The user confirms that **WIN11-CLIENT01** joined **corp.example.test**, reached AD DNS, and signed in as the domain user Alice. **Employees** and nested **IT** OUs, the **IT-Staff** global security group, and an **IT** share on DC01 are configured. Alice could create and save a test file from the client; Bob was denied access. A **Workstations** OU exists; moving the client into it has not been confirmed. **Phase 6 Group Policy remains pending.** These newer results are user confirmations; supporting screenshots or command output are not committed. See the [dated progress log](enterprise-it-support/PROGRESS.md).

## GLPI help desk / ITSM — PLANNED

**GLPI installation and integration: PLANNED. Ticket simulations: PLANNED (15 tickets).** No GLPI deployment, integration, or completed ticket simulations have been verified.

The Enterprise IT Support & Active Directory Lab will use GLPI as its IT help desk / IT service management (ITSM) ticketing platform. After installation and integration, 15 realistic help desk tickets will be managed in GLPI across identity/access, file sharing, networking/DNS, Group Policy, and Windows troubleshooting.

Each ticket will follow the lifecycle **intake → prioritization → investigation → resolution → verification → documentation**. Planned records will capture the reported symptoms and impact, priority, investigation steps and evidence, resolution, verification results, and final documentation. Existing lab configuration and access checks are prerequisites; they do not count as completed GLPI ticket simulations.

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

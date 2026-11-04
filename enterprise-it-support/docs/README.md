# Lab Status

See the [dated progress log](../PROGRESS.md) for checkpoints, exact verification commands, and next steps.

## Verified configuration through 2026-10-27

| Component | Current state |
| --- | --- |
| Virtualization | VirtualBox; 4 GB RAM, 2 CPUs, 60 GB dynamic VDI |
| Server OS | Windows Server 2025 Standard Evaluation, Desktop Experience |
| Server name | DC01 |
| NAT adapter | Ethernet, 10.0.2.15, gateway via NAT; DNS registration disabled |
| Internal adapter | Ethernet 2, Enterprise-Lab, 192.168.100.10/24, no gateway; DNS registration enabled |
| DNS client | Both interfaces point to 192.168.100.10 |
| AD DS | Role installed; new corp.example.test forest, CORP NetBIOS; promoted and restarted |
| Domain services | Domain sign-in confirmed; NTDS, DNS, and Netlogon observed running |
| DNS checks | AD locator SRV present; DC01 host A record and domain/GC A records return 192.168.100.10 after unwanted NAT A record removal; external lookup succeeds |
| Guest Additions | Installed; clipboard working |
| Post-restart checks | DC01 passed Advertising; authoritative DC01 A lookup returned only 192.168.100.10; NETLOGON and SYSVOL shares were present; Windows Update handled per user report |

## Pending verification and work

`dcdiag /test:DNS /DnsRecordRegistration` passed its main DNS test with warnings for the intentionally unregistered DHCP NAT adapter. Remaining AD properties and the specific external DNS resolution path remain unverified. The [progress log](../PROGRESS.md) records later user-confirmed Windows 11 domain join, OU/user/group creation, and IT share access checks through 2026-11-03; supporting screenshots or command transcripts for those milestones are not committed. Moving the client into the Workstations OU is unconfirmed, and Phase 6 GPO configuration/testing remains pending.

## GLPI help desk / ITSM — PLANNED

**GLPI installation and integration: PLANNED. Ticket simulations: PLANNED (15 tickets).** No GLPI deployment, integration, or completed ticket simulations have been verified.

The Enterprise IT Support & Active Directory Lab will use GLPI as its IT help desk / IT service management (ITSM) ticketing platform. After installation and integration, 15 realistic help desk tickets will be managed in GLPI across identity/access, file sharing, networking/DNS, Group Policy, and Windows troubleshooting.

Each ticket will follow the lifecycle **intake → prioritization → investigation → resolution → verification → documentation**. Planned records will capture the reported symptoms and impact, priority, investigation steps and evidence, resolution, verification results, and final documentation. Existing lab configuration and access checks are prerequisites; they do not count as completed GLPI ticket simulations.

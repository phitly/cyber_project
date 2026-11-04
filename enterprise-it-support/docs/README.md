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

`dcdiag /test:DNS /DnsRecordRegistration` passed its main DNS test with warnings for the intentionally unregistered DHCP NAT adapter. Remaining AD properties and the specific external DNS resolution path remain unverified. The [progress log](../PROGRESS.md) records later user-confirmed Windows 11 domain join, OU/user/group creation, and IT share access checks through 2026-11-03; supporting screenshots or command transcripts for those milestones are not committed. The Workstations OU exists, and the 10-minute inactivity lock GPO was verified on the client.

## GLPI help desk / ITSM

- **Deployed:** Ubuntu Server 24.04.5 VM **GLPI-SERVER**, with NAT and the **Enterprise-Lab** network at **192.168.100.30**.
- **Setup complete:** SSH access, Docker and Compose, **GLPI 12.0.1** with **MariaDB**, and database setup through the command line.
- **Verified:** GLPI web login from **WIN11-CLIENT01**.
- **Next:** Change the default GLPI administrator password (not yet confirmed), then configure the help desk.
- **Tickets:** 15 simulations and their documentation remain unfinished. Bob's login ticket has started and is unresolved.

These milestones are user-confirmed; new screenshots or command transcripts are not committed. GLPI domain integration has not been confirmed. Keep passwords and `.env` secrets out of GitHub.

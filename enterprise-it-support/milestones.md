# Enterprise IT Lab Milestones

## October 26–27, 2026 · Domain controller and DNS

DC01 is a VirtualBox VM running Windows Server 2025 Standard Evaluation with Desktop Experience, 2 vCPUs, 4 GB RAM, and a 60 GB dynamic disk. Guest Additions enabled clipboard sharing. DC01 was promoted into the `corp.example.test` forest with the CORP NetBIOS name. Both adapters use `192.168.100.10` for DNS. The NAT adapter (`10.0.2.15`) provides the default gateway and has DNS registration disabled. The Enterprise-Lab adapter (`192.168.100.10/24`) registers with DNS and has no default gateway.

| Check | Recorded result |
| --- | --- |
| `Get-ADDomain` and `Get-ADDomainController` | Domain and NetBIOS names matched the lab configuration. DC01 reported the internal address and Global Catalog status. |
| `Get-Service NTDS,DNS,Netlogon` | All three services were running. |
| `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Server 192.168.100.10 -Type SRV` | Located DC01 on LDAP port 389. Domain and Global Catalog A-record queries returned the internal address. |
| `Get-DnsServerResourceRecord -ZoneName corp.example.test -Name DC01 -RRType A` | The zone listed only the internal address after the unwanted NAT record was removed. The DNS listener and zone name server settings used the internal address. |
| `nslookup dc01.corp.example.test 192.168.100.10` | The direct query returned only the internal address after restart. An earlier lookup returned both addresses. The source of the extra result is unresolved. |
| `Resolve-DnsName example.com -Server 192.168.100.10` | External A and AAAA lookups succeeded. DNS had a forwarder and root hints configured. The resolution path was undetermined. |
| `dcdiag /test:Advertising` and `net share` | Advertising passed after restart. NETLOGON and SYSVOL were present. |
| `dcdiag /test:DNS /DnsRecordRegistration` | The main DNS test passed and warned about missing A registrations on the intentionally unregistered NAT adapter. |

These results summarize command output shared during the lab. Windows Update completion was reported by the lab operator.

## November 3, 2026 · Windows client, access controls, and GLPI

These milestones are lab-operator confirmations. Supporting screenshots and transcripts are pending.

- **Domain join.** WIN11-CLIENT01 joined `corp.example.test`. The client reached AD DNS and accepted a domain sign-in.
- **Directory and permissions.** Created the Employees OU with a nested IT OU, two test users, and the IT-Staff global security group. The IT share on DC01 grants IT-Staff NTFS Modify and SMB Change/Read. The member saved a test file from the client. The nonmember received Access Denied.
- **Workstation policy.** Created the Workstations OU and verified the 10-minute inactivity lock on the client. Confirmation of the client object's OU placement is pending.
- **GLPI.** Deployed GLPI 12.0.1 and MariaDB with Docker Compose on an Ubuntu Server 24.04.5 VM. The VM has NAT and an Enterprise-Lab address of `192.168.100.30`. SSH access, database setup from the command line, and GLPI web login from the Windows client were confirmed. GLPI administrator password rotation and AD integration remain unconfirmed.

# Enterprise IT Support & AD

A Windows domain and help desk lab for practicing identity, access, workstation policy, and incident troubleshooting.

## Completed lab milestones

| Area | Result |
| --- | --- |
| Domain services | Windows Server 2025 runs Active Directory Domain Services and DNS. Post-restart checks passed for DC advertising and the internal DNS record. |
| Windows client | Windows 11 joined the domain, reached AD DNS, and accepted a domain user sign-in. |
| Users, groups, and permissions | Created organizational units, test users, and an IT security group. A group member saved a file to the IT share and a nonmember was denied access. |
| Group Policy | Created a Workstations OU and verified a 10-minute inactivity lock on the client. |
| Help desk | Installed GLPI 12.0.1 with Docker Compose and MariaDB. Verified GLPI web login from the Windows 11 client. |

[Lab milestones and verification notes](milestones.md) include the AD/DNS checks and identify which results came from lab reports.

## Help desk case studies

| Case | Status | Result or next step |
| --- | --- | --- |
| [INC-001 · Domain login issue](case-studies/INC-001.md) | Login verified | The lab user successfully signed in on the Windows 11 client. |
| INC-002 · Shared folder access denied | Planned | Check AD group membership, SMB share permissions, and NTFS permissions before retesting access. |

The remaining simulations in the 15-ticket series are planned. Future cases will record the symptom, checks, fix, and verification, with redacted screenshots or command output when available. Keep credentials, private keys, tokens, and environment files out of the repository.

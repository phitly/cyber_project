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
| [Training Ticket 01 · Alice Johnson Account Locked Out](case-studies/training-ticket-01-alice-lockout.md) | Technical exercise complete; screenshots pending | GLPI #2: intentional lockout reproduced, account unlocked, and existing-password login confirmed. Formal Solved status unconfirmed. |
| [Training Ticket 02 · Bob Smith Password Change Required](case-studies/training-ticket-02-bob-password-change.md) | Complete; closure verified | GLPI #3: user changed password through Windows; five screenshots document the exercise and approved closure. |

**Training technical progress: 2/15.** Training Tickets 01 and 02 are separate from the older INC-001 login case. Next: Training Ticket 03 — Shared Folder Access Denied. The remaining training simulations are planned; case numbers and GLPI ticket numbers are independent. Future cases will record the symptom, checks, fix, and verification, with redacted screenshots or command output when available. Keep credentials, private keys, tokens, and environment files out of the repository.

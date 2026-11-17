# Linux Administration

**Status:** Server setup and remote access complete. Further administration exercises are planned.

## Completed milestones

| Checkpoint | Recorded result |
| --- | --- |
| Provisioning | Installed ARM64 Ubuntu Server in UTM on an Apple M1 MacBook Air. The VM has 2 vCPUs, 2 GB RAM, and a 25 GB virtual disk with guided LVM and no disk encryption. |
| Boot troubleshooting | Resolved an initial boot loop by detaching the installer ISO. The VM then booted from its virtual disk. |
| Networking | Confirmed IP reachability and DNS resolution on UTM shared networking. |
| Remote access | Confirmed the SSH service was active and signed in from macOS. Verified the host fingerprint during setup, installed a dedicated Ed25519 public key, and confirmed key-based login. |
| Maintenance | Ran `sudo apt update` and `sudo apt upgrade`. The lab operator reported no reboot was required. |

These outcomes come from the lab operator's October 26, 2026 checkpoint. Command transcripts and the installed Ubuntu release output are pending.

## Repeatable checks

- Use `ip addr` to find the guest address, then test both IP and hostname reachability with `ping`.
- Use `systemctl status ssh` to check SSH. Connect from macOS with `ssh -i ~/.ssh/linux_lab_ed25519 <user>@<guest-ip>`.
- Use `hostnamectl` and `cat /etc/os-release` to capture the hostname and installed release. Add `-v -o IdentitiesOnly=yes` to the SSH command to capture the authentication method for a redacted transcript.

## Planned work

Practice users, groups, ownership, permissions, and least-privilege sudo. Test a group-owned directory with allowed and denied access. Future write-ups will include the commands, sanitized results, and any troubleshooting.

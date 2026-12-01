# Training Ticket 02 — Bob Smith Password Change Required

**GLPI ticket:** #3 — Unable to sign into workstation  
**Workstation:** WIN11-CLIENT01 (lab record; VirtualBox window label: WIN11-01)  
**Result:** User changed his password through Windows; successful login confirmed by the operator and recorded in GLPI. Solution approved and ticket **Closed**, verified in screenshot 05.  
**Training technical progress:** 2/15

## Evidence and scope

The five supplied screenshots below show ticket creation, the AD setting, the mandatory change prompt, successful password change, and approved GLPI closure. They show no password values. This exercise simulated a mandatory password change by enabling **User must change password at next logon**; natural password expiration was not demonstrated.

This is separate from the older [INC-001 login case](INC-001.md) and [Alice's training Ticket 01](training-ticket-01-alice-lockout.md). Training numbers and GLPI ticket IDs are independent.

## 1. Record the issue

Created GLPI ticket #3 for a user unable to sign into the workstation. The initial ticket records the reported login difficulty and shows Processing (assigned).

![GLPI ticket 3 creation and reported sign-in issue](evidence/training-ticket-02/01-glpi-ticket-created.png)

## 2. Configure the training scenario in Active Directory

Located Bob Smith in **Active Directory Users and Computers > Bob Smith > Properties > Account** and enabled **User must change password at next logon**. This setting created the mandatory change scenario.

![Bob Smith Account properties with User must change password at next logon selected](evidence/training-ticket-02/02-ad-password-change-required.png)

## 3. Reproduce the Windows prompt

Attempted Bob's sign-in on the Windows client. Windows reported that the user's password must be changed before signing in, matching the AD setting.

![Windows requires Bob Smith to change his password before signing in](evidence/training-ticket-02/03-windows-change-required.png)

## 4. Change the password and validate access

Bob changed his own password through the **Windows login screen**, without an administrative password reset. Windows confirmed that the password had been changed.

![Windows confirms Bob Smith password change succeeded](evidence/training-ticket-02/04-password-change-success.png)

The operator confirmed successful sign-in to WIN11-CLIENT01 with the new password. Screenshot 04 directly proves the password change; the successful desktop sign-in is supported by the operator's confirmation and GLPI resolution note, rather than a separate desktop screenshot.

## 5. Document and close the GLPI ticket

Recorded the resolution, accepted the solution, and closed GLPI ticket #3. The final screenshot shows **Solution Approved**, an accepted solution, resolution and close dates, and **Closed** status.

![GLPI ticket 3 accepted solution, Solution Approved entry, and Closed status](evidence/training-ticket-02/05-glpi-solution-approved-closed.png)

The ticket's simulated employee follow-up describes expiration, and its solution uses the word “reset.” The demonstrated technical procedure was a user password change prompted by the AD next-logon flag. Those ticket phrases do not establish natural expiration or an administrator reset.

## Root cause and outcome

The simulated sign-in interruption resulted from the account's required password change at next logon. The user completed the Windows password change flow and regained access. The exercise and GLPI closure are complete.

**Next planned exercise:** Training Ticket 03 — Shared Folder Access Denied.

[Back to Enterprise IT Support & AD](../README.md)

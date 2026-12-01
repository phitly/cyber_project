# Training Ticket 01 — Alice Johnson Account Locked Out

**GLPI ticket:** #2  
**Workstation:** WIN11-CLIENT01  
**Technical result:** Unlock and successful login with the existing password confirmed by the lab operator.  
**Training technical progress:** 1/15  
**GLPI status:** Issue, root cause, resolution, and validation recorded as follow-ups; formal **Solved** status not confirmed.

## Evidence and limits

This case summarizes the operator-confirmed training record and handoff. Screenshots are pending user upload in the browser; none are embedded or linked yet. Technical completion is distinct from formal GLPI closure.

This is a separate exercise from the older Bob login case, retained as [INC-001 · Domain login issue](INC-001.md). Training Ticket 01 and GLPI #2 are separate identifiers from that repository case number. Do not merge Alice's troubleshooting or evidence into the older case.

## Investigation and controlled reproduction

1. Simulated identity verification was performed before account changes. This was a training simulation; specific verification factors were not documented.
2. Initial inspection showed Alice's account was **not locked**. The initial domain account lockout threshold was **0** (no lockout from invalid attempts).
3. For the exercise, the domain lockout threshold was changed to **3 invalid attempts**. Lockout duration and account lockout counter reset values were suggested, but their configured values were not confirmed.
4. Invalid sign-in attempts were intentionally made on **WIN11-CLIENT01** to reproduce the account lockout under the changed threshold.

## Root cause

The reproduced lockout followed three intentionally invalid sign-in attempts under the threshold configured for this exercise. The initial account was not locked, so the original inability-to-sign-in report is not established as an initial lockout or a password fault. The controlled reproduction must not be presented as proof of the original symptom's cause.

## Resolution

Opened **Active Directory Users and Computers > Alice Johnson > Properties > Account** and unlocked the account. **No password reset was performed.**
<img width="711" height="429" alt="Screenshot 2026-12-01 140321" src="https://github.com/user-attachments/assets/7931bd27-e0dd-43cd-a99c-7d15314ce0c7" />


## Validation

The lab operator confirmed a successful login on **WIN11-CLIENT01 using Alice's existing password** after the unlock. This confirms restored sign-in access for the exercise. No additional checks or event-log evidence are claimed.

## GLPI documentation and remaining evidence

The issue, reproduced root cause, unlock resolution, and successful-login validation were documented in GLPI ticket #2 as follow-ups. A follow-up entry alone does not establish formal ticket resolution; adding a solution and confirming **Solved** remain unverified.

Pending evidence to attach after review and redaction:

- Initial account state and domain threshold of 0.
- Threshold changed to 3 and the intentionally reproduced lockout.
- AD account unlock.
- Successful sign-in using the existing password.
- GLPI #2 follow-ups and, if completed, formal solution/status.

These are requested evidence items, not claims that screenshots currently exist. Add links only after files are uploaded, and omit credentials, secrets, and sensitive verification details. Confirm the lockout duration and counter reset settings before documenting numeric values.

[Back to Enterprise IT Support & AD](../README.md)

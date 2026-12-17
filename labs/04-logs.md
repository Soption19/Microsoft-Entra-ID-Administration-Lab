# Audit and sign-in logs

I used the audit history to confirm a password change and reviewed interactive sign-ins during the Authenticator exercise.

| Investigation | Where to look | What to compare |
| --- | --- | --- |
| [Password change](../cases/password-change.md) | Audit logs | Activity, initiator, target, time and result |
| [Group access](../cases/finance-access.md) | Group members and audit logs | Current membership and the event that changed it |
| [MFA prompt](../cases/mfa-prompt.md) | Interactive sign-in logs | Application, time, result and authentication details |

For repeat investigations, record the time zone and narrow the search to the affected user and incident window. If several events match, compare the target or application before selecting one.

**Practice question** — Which record would you need if a password change succeeded but the next sign-in failed?

[Lab overview](../README.md)

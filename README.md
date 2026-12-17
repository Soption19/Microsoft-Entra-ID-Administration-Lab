# Microsoft Entra ID Administration Lab

I used Microsoft Entra ID Free to manage sample accounts and investigate common help desk requests. The lab covers account changes, group access, delegated administration and sign-in troubleshooting.

## Start with a support case

| Request | What I checked | Result |
| --- | --- | --- |
| [Department folder access after a transfer](cases/finance-access.md) | Department, approval and assigned group membership | Membership verified. Folder retest pending. |
| [A test user’s password change](cases/password-change.md) | Target account and audit history | Password change confirmed in the audit log. |
| [Why didn’t Authenticator prompt again?](cases/mfa-prompt.md) | Registration and interactive sign-in history | An existing session was a possible explanation. |

## Lab notes

1. [Users and tenant context](labs/01-users.md)
2. [Security groups and membership](labs/02-groups.md)
3. [Delegated roles and least privilege](labs/03-roles.md)
4. [Audit and sign-in logs](labs/04-logs.md)

## Documentation

Names and directory identifiers are omitted. The cases describe simulated requests. Each separates observations from follow-up checks. The [evidence index](evidence/README.md) lists what to capture for each case. Use the [ticket template](templates/ticket.md) to document another investigation.

# Users and tenant context

I created sample users in Microsoft Entra ID Free. Before investigating a request, I checked which directory I was working in and which user record the ticket referred to.

For a directory mismatch, compare the selected directory with the intended lab tenant and confirm the sign-in account before considering a password reset.

| Field | How I used it |
| --- | --- |
| Display name | Find candidates in the directory |
| User principal name (UPN) | Check the sign-in name against the request |
| Object ID | Distinguish records with similar names and correlate events if a name changes |

**Practice question** — If a user is deleted and recreated with the same UPN, how would you determine which record an old audit event refers to?

[Next lab](02-groups.md)

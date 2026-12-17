# Delegated roles and least privilege

## Scenario

A technician needs to help users with password resets. I proposed Password Administrator for review. This was a role selection exercise. I did not verify an assignment or test the technician’s effective permissions.

## Decision record

| Question | Decision |
| --- | --- |
| What task needs delegation? | Reset passwords for eligible users. |
| What needs checking first? | Identify the target users, any privileged accounts and the permitted scope. |
| Why consider wider roles? | Only if additional support duties require broader permissions. |

## Proposed test

Use a disposable lab account within the approved scope. Record whether the technician can perform the requested reset. Check that an unrelated administrative action remains unavailable and review the audit trail. Remove temporary permissions after testing.

**Practice question** — What evidence would justify adding User Administrator to this role request?

[Next lab](04-logs.md)

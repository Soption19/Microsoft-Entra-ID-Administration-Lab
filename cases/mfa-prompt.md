# Why didn’t Authenticator prompt again?

**Status** — Behavior observed. Cause unconfirmed.

A test user encountered an Authenticator prompt during setup. A later visit produced no new prompt. I reviewed interactive sign-ins and considered whether the existing session already satisfied the authentication requirement.

## How to test the explanation

1. Record the application and time of the original visit.
2. Repeat the visit in a private browser session using the same test account and application.
3. Compare the matching events and their authentication details. Record whether an earlier claim satisfied MFA or a fresh challenge occurred.

Registration shows that a method was set up. The prompt alone cannot establish how a later request was authenticated. Leave the registered method in place while collecting evidence.

[Log review](../labs/04-logs.md) · [Evidence](../evidence/README.md)

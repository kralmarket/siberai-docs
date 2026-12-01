# OWASP Top 10 for defenders

The [OWASP Top 10](https://owasp.org/www-project-top-ten/) is a periodically updated list of common risk *classes* in web applications. It is most useful as a set of defensive questions, not as a list to memorise in order.

Use the **current official edition** when you formally map a programme. Category numbers move between editions; the defensive habits in this chapter still apply. Always prefer the text on OWASP’s own site over a secondary summary, including this one.

## How to read each class

For every item, ask:

1. Where could this appear in *our* application (browser UI, JSON API, admin tool, batch job)?
2. What control would make the class hard to exploit, not merely hard to notice in a scan?
3. What log or test would tell us the control failed?

A Web Application Firewall can buy time and add telemetry. It does not replace authorization checks, parameterized queries, or safe design. APIs are in scope. Hidden routes, object identifiers and server-side request issues often show up first in JSON, not in HTML forms.

## Classes you should be able to explain

The official names vary by year, but a defender still needs a clear account of at least these ideas:

- **Broken access control** — a user can act on an object or function they should not reach. The fix is authorization on the server for every sensitive action, not hidden buttons.
- **Cryptographic failures** — secrets in transit or at rest are handled weakly (cleartext, broken TLS, home-grown crypto, leftover debug endpoints). Prefer well-tested libraries and boring defaults.
- **Injection** — untrusted input is interpreted as code or a query. See [Secure coding basics](secure-coding.md).
- **Insecure design** — the feature itself cannot be made safe with a header or a filter (for example, an “export everything” button with no approval). Threat modeling helps; see [Lightweight threat modeling](../detection/threat-modeling.md).
- **Security misconfiguration** — default accounts, unnecessary services, verbose errors, missing [headers](security-headers.md).
- **Vulnerable and outdated components** — you cannot defend a dependency you have not inventoried.
- **Identification and authentication failures** — session handling, credential recovery, and MFA bypasses. Continue in [Password security](../identity/passwords.md) and [MFA and passkeys](../identity/mfa-passkeys.md).
- **Software and data integrity failures** — unsigned updates, untrusted CI artefacts, unsafe deserialization.
- **Logging and alerting failures** — you cannot respond to what you never recorded. See [Logs and SIEM](../detection/logs-and-siem.md).
- **Server-side request forgery** — the server is tricked into fetching a URL it should not. Allow-lists and blocking link-local/internal ranges are more reliable than hoping the feature is unused.

If a small team has to start somewhere, access control on sensitive objects, authentication hygiene, parameterized database access, TLS, and an inventory of what you deploy remove a large share of real incidents.

## How this fits SiberAI documentation

When you are implementing or reviewing an integration, keep official product behaviour and threat notes in one place: the [SiberAI documentation](https://siberai.net/en) for how the API is intended to be used, the [security notes](https://siberai.net/en/security) for data-handling constraints, and the [quickstart](https://siberai.net/en/docs/quickstart) for a minimal client that does not invent extra attack surface. This handbook does not replace those pages.

Passing “the Top 10” in a spreadsheet does not mean you are secure. It means you have thought about common classes of risk. New features can reintroduce the same classes tomorrow.

# Further reading

This chapter lists primary sources and official SiberAI pages. Prefer first-party documents over secondary summaries — including this handbook — when you need a current definition or a formal mapping.

## SiberAI

Start with the official site, [siberai.net](https://siberai.net), then the language-specific documentation:

- [English documentation](https://siberai.net/en) — product behaviour and intended use.
- [Security notes](https://siberai.net/en/security) — what not to paste into a prompt, and related data-handling constraints. Read this before you connect a mailbox, a ticket queue or a log pipeline to an assistant.
- [Quickstart](https://siberai.net/en/docs/quickstart) — the supported path to a first client, rather than an unofficial snippet.

Turkish readers can use [siberai.net/tr](https://siberai.net/tr) and the corresponding `/tr/security` and `/tr/docs/quickstart` paths. This handbook itself is English; it is not a substitute for those pages.

If you arrived from the HTML education hub, treat that hub and this book as two presentations of related teaching material, not as two competing “official APIs.” Product truth stays on siberai.net.

## Web and application security

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — current official edition, always.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — practical notes on parameterization, session management and related controls.
- [OWASP MASVS](https://owasp.org/www-project-mobile-app-security/) and the companion testing guide — mobile verification, for apps you ship or have permission to test.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — a legal practice application to run in a lab you control.

See also this handbook’s chapters on the [Top 10](../web/owasp-top-10.md), [secure coding](../web/secure-coding.md) and [headers](../web/security-headers.md).

## Identity, operations and incidents

- Your cloud provider’s current IAM, storage and audit-log documentation (names change; the hygiene questions in [Cloud configuration hygiene](../operations/cloud-hygiene.md) do not).
- Public incident-response and ransomware guidance from your national cybersecurity authority when it exists (for example, CISA or an equivalent). Use the copy published for *your* jurisdiction when legal duties are involved.
- Vendor documentation for password hashing libraries you actually use (Argon2, scrypt, bcrypt) rather than a blog post of unknown date.

In this book: [passwords](../identity/passwords.md), [MFA](../identity/mfa-passkeys.md), [incident response](../detection/incident-response.md) and [backups](../detection/ransomware-backups.md).

## AI-tool safety

- The model or API vendor’s current official safety and data-use documentation — including, for SiberAI, the [security notes](https://siberai.net/en/security) already listed above.
- OWASP’s public work on LLM and application security, when you need a catalogue of risk classes to compare with your own [threat model](../detection/threat-modeling.md).

Handbook chapters: [Prompt injection and data leaks](../ai/prompt-injection.md) and [Defending AI-assisted products](../ai/defending-assistants.md).

## How to read this list

Official pages move. If a link has aged, search for the current document *from the originating organisation*, not from a random mirror. This handbook will not invent statistics, incident histories or unofficial “secret” endpoints.

Educational use of this book is welcome with attribution and a link to [siberai.net](https://siberai.net/). It does not authorize testing of systems you do not own or have written permission to assess.

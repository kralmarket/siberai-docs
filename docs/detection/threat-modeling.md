# Lightweight threat modeling

Threat modeling is a structured way to ask what can go wrong *before* you ship a feature. STRIDE is one lightweight vocabulary that teams actually finish when they keep the session short and tied to a diagram they already have.

STRIDE stands for spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. You do not need to force every box onto every arrow. You need a conversation that ends with a list of mitigations and owners.

## A method you can complete in one meeting

1. Draw the system as it really is: users, apps, APIs, data stores, third-party services, admin paths. A whiteboard photograph is enough.
2. Mark trust boundaries (browser versus server, company network versus internet, a language model versus the tool it may call).
3. For each arrow that crosses a boundary, ask which STRIDE questions are plausible, not which are theoretically possible.
4. Write a mitigation that would make the issue hard, and a name next to it. “Add logging” is only a mitigation for repudiation if someone will read the log.
5. Stop after a modest list. Schedule a follow-up when the design changes.

This habit pairs well with [OWASP Top 10](../web/owasp-top-10.md) (especially insecure design) and with [AI-tool security](../ai/prompt-injection.md), where the new boundary is untrusted text that may try to change what a tool is allowed to do.

## What to skip

Do not produce a 40-page document nobody updates. Do not spend the meeting arguing about the perfect diagram tool. Do not treat a scanner report as a threat model; a scanner does not know why the feature exists.

If you facilitate with an assistant in the room, use it to turn the whiteboard list into a clean table *after* the team has decided. Do not paste internal architecture diagrams that include hostnames and keys into a prompt. The [SiberAI security notes](https://siberai.net/en/security) apply; the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) remain the product references.

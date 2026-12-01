# Logs and SIEM

A SIEM (security information and event management system), or even a modest central log store, is useful only if you collect the right events, can ask a question, and will notice the answer. More volume is not the same as more detection.

## What to collect

Start with authentication, administrative changes, VPN or remote access, mail forwarding-rule changes, endpoint alerts you already pay for, firewall denies on management ports, and cloud audit trails. Add application logs for the actions that actually matter (exports, permission changes, payment events).

Every source needs a timestamp you trust, a host or user identifier, and a retention period you can defend. Clocks that drift make later [incident response](incident-response.md) harder.

Do not collect secrets. Mask passwords, tokens and full payment details at the source. A log that contains session cookies is a second breach waiting to happen.

## What to query

A short list of questions beats a wall of unused correlation rules:

- Which privileged accounts logged in outside the usual window?
- Which hosts talked to a destination we have never seen?
- Which accounts changed MFA methods or recovery email?
- Which buckets or repositories became public?

Write the question in ordinary language first, then translate it into the query language you have. Review false positives on a schedule, or people will ignore the tool.

## How not to drown

If everything is critical, nothing is. Severity should reflect both impact and confidence. A detection that fires all day will be filtered by humans in their heads — which is to say, ignored.

Protect the log store itself. An attacker who can delete or alter logs is already in the middle of your investigation. Send copies to a location with tighter permissions than the production account. This overlaps with [cloud hygiene](../operations/cloud-hygiene.md) and [Linux hardening](../operations/linux-hardening.md).

When you use an assistant to help write a query, paste a *schema* and a redacted example, not a day’s worth of raw production logs. See the [SiberAI security notes](https://siberai.net/en/security). Supported usage and onboarding remain in the [documentation](https://siberai.net/en) and the [quickstart](https://siberai.net/en/docs/quickstart).

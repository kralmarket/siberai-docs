# Authorized reconnaissance

Reconnaissance is how you learn what is in scope before you test it: names, hosts, applications, and publicly visible facts that the owner already knew they were exposing — or should have known. The important word is still **authorized**.

Open-source intelligence (OSINT) techniques are easy to misuse because many of them look like ordinary web searches. The difference is purpose, bulk, and whether you have been asked to do the work. This chapter describes a methodology for tests you have permission to run, including against a lab you own.

## Stay inside the written scope

Start with the asset list in the rules of engagement or the bounty policy. If a hostname is not in scope, it is not a discovery to “just check.” If a policy forbids social engineering or attacking third-party SaaS the company uses, that is the end of that path.

Record what you do. A recon log (source, query, timestamp, what you found) becomes part of the report and part of your defence if someone later asks why you accessed a particular URL.

## Public facts versus intrusive tests

Looking at a company’s published website, job ads, or DNS records that anyone can query may be in scope when the policy says so. Running intrusive scanners against a production range, creating accounts you were not invited to create, or scraping personal data about staff usually is not — unless the document is explicit.

Passive first, then active only as allowed. When you move from “what is published?” to “what happens if I send this request?”, you are already testing, and the earlier chapters on [network inventory](../operations/network-visibility.md) apply.

## What “good” recon looks like in a report

The owner should learn something they can act on: an unexpected subdomain, a forgotten admin interface, a document that should not be public, a third-party integration they had not inventoried. Dumping personal information about employees is rarely a useful finding and is often a legal problem.

If you use an assistant to summarise public pages you were allowed to collect, strip anything that looks like a secret or a personal record first. The [SiberAI documentation](https://siberai.net/en) and [security notes](https://siberai.net/en/security) are the product and data-handling references; the [quickstart](https://siberai.net/en/docs/quickstart) is only for client setup. Recon notes do not belong in a prompt by default.

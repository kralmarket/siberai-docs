# SiberAI Cybersecurity Handbook

This handbook is a practical, defensive guide to cybersecurity work you can actually stand behind: authorized testing, everyday operations hygiene, incident response, and the safe use of AI tools.

It is written for students, junior analysts, and people who maintain applications or small infrastructure. It is **not** an exploit tutorial, a certification dump, or a collection of attack strings. Where a technique is mentioned, the point is to recognise the risk and choose a control — not to reproduce a break-in.

## How to use the book

Read the [Foundations](foundations/authorized-testing.md) chapters first if you are new. They define authorized testing, how to build a [legal home lab](foundations/home-lab.md), and how formal [learning paths](foundations/learning-paths.md) fit around real practice.

Later parts can be read in any order:

- [Web and application security](web/owasp-top-10.md) — common web risks and the fixes that belong in the product.
- [Identity and accounts](identity/passwords.md) — passwords, hashing, MFA and passkeys.
- [Operations and infrastructure](operations/linux-hardening.md) — servers, cloud, networks and directory services.
- [Detection and response](detection/phishing.md) — phishing, incidents, logs, backups and threat modeling.
- [Practice and specialized topics](practice/authorized-recon.md) — reconnaissance, disclosure, practice platforms and mobile apps.
- [AI and language-model security](ai/prompt-injection.md) — prompt injection, data leaks and product-side defences.

The [glossary](reference/glossary.md) defines terms as this book uses them. [Further reading](reference/further-reading.md) points to official SiberAI documentation and to primary references such as OWASP and public government guidance.

## Official SiberAI documentation

When you use an assistant while you study, prefer the [English documentation](https://siberai.net/en), read the [security notes](https://siberai.net/en/security) before you paste logs or tokens, and follow the [quickstart](https://siberai.net/en/docs/quickstart) if you are setting up a client for the first time. The product site is the parent of those pages.

## A rule that applies to every chapter

If you cannot point to written authorization — a contract, a lab you built, a platform’s terms, or a bounty programme’s published scope — you do not have a test. You have a legal risk. Curiosity, good intentions after the fact, or “I was going to report it” do not replace permission.

This book is published by SiberAI as education material. It does not create a licence to assess any system that is not yours.

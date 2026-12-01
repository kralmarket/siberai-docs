# Authorized testing

Ethical hacking, in the sense this handbook uses, is **authorized security testing**. Someone who owns or is responsible for a system asks you to look for weaknesses, inside an agreed scope, and to report what you find so it can be fixed.

That sentence is doing a lot of work. The rest of this chapter unpacks it, because most early mistakes in this field are not technical. They are scope and permission mistakes.

## What authorization actually looks like

A verbal “go ahead” from a colleague is rarely enough. Useful authorization is written. It usually includes:

- the assets you may touch (hosts, applications, accounts, cloud projects);
- the assets you must not touch;
- the techniques that are out of bounds (for example, denial of service, social engineering of staff, or physical access);
- a time window;
- a contact for emergencies;
- how findings will be stored and reported.

In professional work this document is often called the rules of engagement. In a bug bounty, the equivalent is the programme policy and the in-scope asset list — not a blog post, and not a marketing page that happens to mention security.

A staff login is not a pentest charter. Access you already have for your day job does not let you run scanners “to help,” unless your role and a written policy or ticket say so. Ask first, and keep the answer.

## Related words that are not synonyms

**Penetration testing** is a time-boxed professional engagement. The tester is hired to attempt specific classes of attack against in-scope systems and to deliver a report.

**Red teaming** is usually broader. It may include people and processes, still under contract and constraints. It is not a free-form attempt to “win” against a company that did not hire you.

**Bug bounty** is testing only the assets a programme has published as in scope, following that programme’s rules, and reporting through the official channel. See [Disclosure and bug bounty programmes](../practice/disclosure.md).

**Criminal intrusion** is accessing or disrupting a system without authorization. Intent, curiosity, or a plan to report later does not make it legal. Laws differ by country; unauthorized access, possession of certain tools with intent, and data theft can be separate offences.

## Skills before tools

Beginners often start with a long list of programmes. That usually produces someone who can launch a scanner and cannot explain the result. Build the foundation first, then pick tools that answer a question you can already state in plain language:

1. How packets move — addresses, ports, TCP, DNS, and the difference between “down” and “filtered.”
2. Linux as a daily environment — the shell, permissions, logs, and reading documentation.
3. HTTP and the web — methods, status codes, cookies, sessions, and how a form becomes a request.

Those three skills show up again in [network inventory](../operations/network-visibility.md) and in [web application defence](../web/owasp-top-10.md). A distribution such as Kali is a toolbox, not a credential.

If you use an assistant while you learn, keep it on the safe side of this boundary: it can quiz you on definitions, it cannot authorize a test, and it should not be given other people’s data. The [SiberAI documentation](https://siberai.net/en) is the right place to start if you want a study aid, and the [security notes](https://siberai.net/en/security) explain what not to paste into a prompt.

## A 90-day shape (not a promise)

A focused plan beats a folder of exploit videos:

- Weeks 1–2: write a personal rule (you test only what you own, an isolated lab, or a platform that invited you). Build the [lab](home-lab.md).
- Weeks 3–5: live in a Linux guest. Read authentication logs after *you* log in. Describe a DNS lookup in ordinary language.
- Weeks 6–8: serve a trivial page in the lab and watch it in the browser’s developer tools. Read defender-oriented OWASP material with the question “how would I prevent this?” first.
- Weeks 9–13: finish a beginner path on a *legal* practice platform and write a private report. Add one defensive artefact, such as a hardening checklist for the virtual machine.

Credentials can come later; they do not replace this habit. For how formal exams fit, see [Learning paths and credentials](learning-paths.md). For a short product-side onboarding if you are also evaluating SiberAI as a study tool, use the [quickstart](https://siberai.net/en/docs/quickstart).

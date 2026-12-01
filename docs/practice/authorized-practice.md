# Practice platforms and authorized tooling

Skill grows in environments that invited you. Two common ones are **practice platforms** (capture-the-flag style rooms, legal ranges) and **authorized web-testing tools** used against an application you may test. Mixing either of those with a random live site is how people get into trouble.

## Practice platforms

Use platforms that clearly offer systems for learning. Stay on their infrastructure and inside their terms. Write a private report: objective, what you observed, and what a defender should change. That report is more valuable than a public spoiler.

Do not treat a solved room as permission to try the same idea on a neighbour’s router or a company’s marketing site. Do not leak flags or paid content. If the platform forbids automated scanning in certain areas, that rule wins.

A beginner path on a legal range pairs naturally with the 90-day shape in [Authorized testing](../foundations/authorized-testing.md) and with a [home lab](../foundations/home-lab.md).

## Web-testing tools, carefully

Intercepting proxies and scanners (Burp Suite is the usual example in professional web work) are legitimate tools *inside a written scope*. A first week on a lab application should be slow:

- Confirm the target is the lab or the in-scope host, not a typo.
- Learn to read a request and a response before you turn on anything “active.”
- Keep notes of what you changed.
- Turn the tool off when you have finished. An intercepting proxy accidentally left on is a good way to send your own mail or banking traffic through a test setup.

This handbook will not provide attack payloads, scanner presets for unauthorised use, or bypass recipes. If you later test a production application, you need the same authorization you would need without the tool. See [OWASP Top 10](../web/owasp-top-10.md) and [Secure coding](../web/secure-coding.md) for the defender’s side of the same topics.

Keep exports from a testing tool off shared machines and out of assistant prompts unless you have redacted them. The [SiberAI security notes](https://siberai.net/en/security) describe that constraint; the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) cover ordinary product use.

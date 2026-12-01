# Glossary

Terms below are used as this handbook uses them. Official product wording, if it differs, lives in the [SiberAI documentation](https://siberai.net/en). For data-handling constraints that often collide with these terms (prompt, log, secret), see the [security notes](https://siberai.net/en/security). If you are still setting up a client, use the [quickstart](https://siberai.net/en/docs/quickstart).

**3-2-1 backup.** A backup shape: at least three copies, two different storage kinds, one copy off-site or otherwise out of the same failure domain. The test that matters is a restore you have actually run.

**Account takeover (ATO).** Someone other than the owner uses an account as if they were the owner, often after phishing, credential reuse, or a stolen session.

**Argon2 / bcrypt / scrypt.** Purpose-built password-hashing algorithms. A general-purpose hash such as SHA-256 is not a password hash by itself.

**Authorization (application).** A server-side decision about whether *this* user may perform *this* action on *this* object. Hiding a button is not authorization.

**Authorization (testing).** Written permission to assess a system, with a scope and a reporting path. Without it, you do not have a test.

**Bug bounty.** A published invitation to test listed assets under a programme’s rules and to report through its official channel.

**Content Security Policy (CSP).** An HTTP header that restricts which origins may provide scripts and other content. It reduces the blast radius of some mistakes; it does not make unsafe HTML concatenation acceptable.

**Data leak (AI).** Sensitive material entering a prompt, a log, or a retrieval index that should not have it — distinct from, but often adjacent to, prompt injection.

**Default deny.** A firewall or policy stance: only what you have explicitly allowed is permitted.

**Disclosure.** Telling an organisation about a weakness through an official channel, with enough detail to fix it and without turning the report into a public exploit.

**Domain Admin (and admin-equivalent).** Directory roles that can change the identity backbone of an organisation. Treat hybrid cloud-admin roles with the same care.

**HSTS.** HTTP Strict Transport Security: after a valid HTTPS policy, a browser refuses cleartext to that host for the stated time.

**IAM.** Identity and access management in a cloud (or similar) provider: users, roles, policies and keys.

**Incident.** A suspected or confirmed breach of confidentiality, integrity or availability that you need to contain and investigate.

**Injection (application).** Untrusted input is interpreted as a query or as code. SQL injection and cross-site scripting are the examples this handbook discusses at length.

**Jailbreak (language-model application).** Pressure on an assistant or model-backed product to ignore the operator’s policy. This handbook treats it as a product-security problem, not as a technique to practise on third-party systems.

**Least privilege.** Grant only the permissions required for a task, and only for as long as they are required.

**MASVS.** OWASP’s Mobile Application Security Verification Standard — a public baseline for reviewing mobile apps you are allowed to test or that you ship.

**MFA (multi-factor authentication).** An additional factor beyond a password. Phishing-resistant factors (passkeys, security keys) are stronger than factors that can be typed into a fake site.

**MFA fatigue.** Flooding a user with approval prompts until they accept one. Number-matching and report paths are mitigations.

**Nmap.** A common network scanner. Useful for authorized inventory; not a licence to scan networks you do not control.

**OSINT.** Open-source intelligence: using published or otherwise licitly available information. Purpose, bulk and permission still matter.

**OWASP Top 10.** A periodically updated list of common web-application risk classes. Use the current official edition when you map a programme.

**Passkey / WebAuthn.** A phishing-resistant sign-in method that binds the assertion to the real origin.

**Parameterized query (prepared statement).** A database API that sends user input as values, not as part of the SQL string. The primary control against SQL injection.

**Phishing.** An attempt to make a person do something harmful — usually signing in, paying, or approving a factor — while they think the request is legitimate.

**Prompt injection.** Untrusted text that attempts to change a language-model application’s instructions or tool use. A trust-boundary problem.

**Red team.** A contracted, scoped exercise that may include people and processes. It is not unsolicited “practice” against a company that did not hire you.

**Rules of engagement.** The written scope, constraints, window and contacts for a professional test.

**Salt.** Unique per-password data mixed into a password hash so that identical passwords do not hash identically and pre-computed tables are less useful.

**Scope.** The assets and techniques a test is allowed to include. Everything else is out of bounds.

**Security header.** HTTP response metadata such as HSTS, CSP or `Referrer-Policy` that tells browsers how to treat a page.

**Session.** Server-side (or token-based) state that keeps a user signed in. A stolen session can bypass a password and sometimes MFA until it expires.

**SIEM.** Security information and event management: a place to collect, query and alert on security-relevant logs.

**SSRF (server-side request forgery).** The server is tricked into fetching a URL it should not, often an internal address.

**STRIDE.** A lightweight threat-modeling vocabulary: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.

**System prompt.** Policy text given to a model by the operator. Useful, not sufficient as a wall.

**Threat modeling.** A structured, usually short, conversation about what can go wrong in a design, with mitigations and owners.

**TLS.** Transport Layer Security, the usual way to protect HTTP in transit (HTTPS).

**Tool call (AI).** An action a model-backed product may take (send mail, query a database, change a ticket). Authorize it on the server, independently of the model’s wording.

**Wireshark.** A packet analyser. Capture only on networks you are allowed to record, and keep secrets out of captures you later share.

**XSS (cross-site scripting).** Untrusted data is interpreted as a script or as markup in a web page. The fix is context-safe output, usually via a framework that escapes by default.

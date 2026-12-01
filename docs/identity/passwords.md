# Password security

Passwords remain part of most systems in 2026, even where [passkeys and MFA](mfa-passkeys.md) are available. The work that actually protects accounts is boring: how secrets are stored, how they are checked, and how recovery is designed.

## Storing secrets

Store a **slow, salted, one-way** password hash using a current, purpose-built algorithm (Argon2, scrypt, or bcrypt, with parameters you can justify). Do not store cleartext. Do not use a general-purpose hash (plain SHA-256, MD5) as a password hash. Do not invent your own mixing scheme.

A unique salt per credential defeats pre-computed tables and makes two identical passwords look different in the database. A work factor should be slow enough to frustrate guessing, fast enough that a legitimate login still succeeds under expected load. Plan how you will *raise* that work factor later.

If you must support a legacy hash, migrate at login: verify the old hash, then write a new one. Do not run a batch “conversion” that needs the original password if you do not have it.

Application secrets (API keys, database passwords) are a different problem. They belong in a secret manager or at least in environment configuration that is not committed to git — not in source, not in front-end bundles, and not in screenshots of a dashboard.

## Checking and recovery

- Rate-limit authentication attempts and lock or challenge after repeated failures, with a process that does not become a denial-of-service against legitimate users.
- Prefer generic error messages (“invalid email or password”) so a login form does not become an account oracle.
- Treat password reset as a privileged flow: time-limited tokens, no tokens in logs or referrer headers, and a notification to the account’s email when a reset happens.
- Never log passwords, and be careful with “support tools” that display them or that accept them over chat.

Password managers and generated unique passwords are the right advice for people. “Change every 30 days into a predictable pattern” is not. Length and uniqueness beat theatrical complexity.

## If you handle other people’s credentials

Least privilege applies to support staff too. A process that can reset an account should be audited. A process that can *read* a password is already a design failure.

For a product integration, keep credentials for third-party APIs out of prompts and tickets. The [SiberAI security notes](https://siberai.net/en/security) are explicit about not pasting secrets into an assistant. Official [documentation](https://siberai.net/en) and the [quickstart](https://siberai.net/en/docs/quickstart) show a client setup that does not require embedding keys in examples you will later paste into a chat.

Related chapters: [MFA, passkeys and account takeover](mfa-passkeys.md) and [Recognizing phishing](../detection/phishing.md), because a strong hash will not save an account that hands a session to a fake login page.

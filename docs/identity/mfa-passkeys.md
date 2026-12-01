# MFA, passkeys and account takeover

Multi-factor authentication (MFA) asks for something beyond a password. Done well, it stops a large class of password replay. Done poorly, it becomes a speed bump that attackers have learned to walk around.

Account takeover (ATO) is the outcome you are trying to prevent: someone else uses the account as if they were the owner.

## Choose factors you can defend

- **Phishing-resistant factors** (passkeys / WebAuthn, hardware security keys) bind the assertion to the real origin. A look-alike site should not be able to collect a reusable “second factor” and replay it.
- **App-generated one-time codes** (TOTP) are a large improvement over a password alone, and they can still be phished if the user types the code into a fake page.
- **SMS codes** are better than nothing for some consumer accounts and are weaker against SIM-swap and interception. Do not make SMS the only MFA option for a privileged role if you can offer a better factor.
- **“MFA fatigue” push prompts** (flooding a user with approvals until they accept) need number-matching or an equivalent check, and a way to report unexpected prompts.

Recovery codes are factors. Store them as carefully as the primary factor. A recovery flow that emails a new password without MFA, or that routes through a help desk with no verification, is the real authenticator — and attackers know it.

## Session and takeover patterns

Stealing a session cookie can bypass a password *and* MFA for as long as the session is valid. Use `Secure`, `HttpOnly` and an appropriate `SameSite` attribute; expire sessions; and offer “log out all devices.” See also [HTTP security headers](../web/security-headers.md).

Watch for impossible travel, sudden forwarding-rule changes, mass downloads, and MFA method changes. Those are [log and SIEM](../detection/logs-and-siem.md) problems as much as they are identity problems.

Privileged accounts (email, cloud console, domain admin, CI, package publishing) should have phishing-resistant MFA first, not last.

## People and product integrations

Teach staff that no legitimate support process will ask them to read out a one-time code or to approve a prompt they did not initiate. Pair that message with [phishing recognition](../detection/phishing.md).

If you use an assistant in an identity or support workflow, it must not be given session cookies, recovery codes or password-reset tokens. Read the [SiberAI security notes](https://siberai.net/en/security) before you connect any support mailbox or admin tool to a model. Product behaviour and onboarding remain in the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart).

MFA is not a substitute for authorization checks in the application. A stolen session on an account that can read every object is still a design problem; see [OWASP Top 10](../web/owasp-top-10.md).

# HTTP security headers

HTTP security headers are response metadata that tell browsers, and sometimes intermediaries, how to treat your pages. They will not fix broken access control. They will reduce the damage of some mistakes, and they are cheap to get roughly right.

Configure them in one place (a reverse proxy or a small middleware) and test with a real browser, not only a command-line `HEAD`.

## Headers that still earn their keep

**`Strict-Transport-Security` (HSTS).** Once a browser has seen a valid HSTS policy over HTTPS, it refuses to talk to that host in cleartext for the stated time. Enable this only when HTTPS is solid, including subdomains if you mean to include them. A long `max-age` on a host that still needs HTTP will lock you into a painful rollback.

**`Content-Security-Policy` (CSP).** A policy can limit which origins may provide scripts, styles and frames. Start in report-only if you need to learn what the application actually loads, then enforce a policy you can maintain. `unsafe-inline` for scripts should be a temporary exception you work to remove, not a default you copy from a blog post.

**`X-Content-Type-Options: nosniff`.** Stops browsers from guessing a MIME type. Cheap and rarely harmful.

**`Referrer-Policy`.** Limits how much of the URL is sent to other sites. A conservative policy (for example `strict-origin-when-cross-origin` or stricter) reduces accidental leakage of tokens in query strings — tokens that should not have been in URLs in the first place.

**`Permissions-Policy`** (formerly Feature-Policy). Turns off browser features the page does not need (camera, microphone, and so on).

**`X-Frame-Options`** or the CSP `frame-ancestors` directive. Reduces click-jacking by controlling who may embed the page.

Older headers such as `X-XSS-Protection` are no longer a foundation. Prefer CSP and safe templates. See [Secure coding basics](secure-coding.md).

## Operational habits

- Inventory the headers you *think* you send and the headers a production response actually sends (CDN and app server may disagree).
- Do not copy a policy from another product without checking whether your own front end uses inline scripts, third-party analytics, or a preview domain.
- Re-check after you add a new front-end build tool; it will often introduce a new origin.

Headers are one layer in [OWASP-style misconfiguration](owasp-top-10.md) work. If you ship a public documentation site or a product UI — including anything in front of [SiberAI](https://siberai.net/en) — confirm TLS and HSTS on the published host, and keep cookie flags (`Secure`, `HttpOnly`, `SameSite`) in the same review.

When you are following official onboarding rather than inventing a custom front end, the [quickstart](https://siberai.net/en/docs/quickstart) is the narrower path. For data-handling constraints that no header can replace, read the [security notes](https://siberai.net/en/security).

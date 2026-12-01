# Recognizing phishing

Phishing is an attempt to make a person do something harmful while they think they are doing something normal: signing in, paying an invoice, approving an MFA prompt, or forwarding a message. Technical controls matter, but people still see the message first. This chapter is a checklist you can teach, not a catalogue of lures.

## What to look at, in order

1. **The request itself.** Unexpected urgency, secrecy, or a payment/credential demand is the story. A polished logo does not cancel the story.
2. **The destination.** Hover (or long-press) the link. The hostname you will actually visit matters more than the display text. Look-alike domains and extra subdomains are common.
3. **The channel.** A bank, a cloud provider, or an internal IT team will usually not start a sensitive request in an unexpected email or a new chat thread. Use a bookmark or a number you already have, not the contact in the message.
4. **The factor.** Nobody legitimate needs you to read a one-time code aloud or to approve a prompt you did not start. See [MFA and passkeys](../identity/mfa-passkeys.md).
5. **The attachment.** Unexpected documents, especially archives and macros, are a reason to stop and ask, not a reason to “just check.”

If you are unsure, do not click to find out. Ask through a second channel that you already trust.

## For teams

- Publish a simple reporting path (a mailbox or a button) and thank people who use it, including when the message is a false alarm.
- Filter and tag external mail so that “internal” style is harder to fake.
- Reduce the number of times staff must click links in email to do ordinary work (invoices, password resets, HR forms).
- Run occasional exercises that teach the checklist above. Do not humiliate people who fail an exercise; that ends reporting.

Credential phishing and invoice fraud often bypass a strong password hash because the user submits the secret to the wrong site. Pair this chapter with [Password security](../identity/passwords.md).

## After a suspected click

Treat it as the start of [incident response](incident-response.md): isolate the device if appropriate, reset sessions and credentials from a *different* device, and report quickly. Do not hide the click because you feel embarrassed.

Do not paste the full suspicious message, with headers and possibly malware samples, into a public assistant. If you want help drafting a user-facing warning, generalise the lure. Official [SiberAI security notes](https://siberai.net/en/security) describe that boundary; product usage is in the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart).

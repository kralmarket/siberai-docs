# The first hours of an incident

The first hours after you notice something wrong are when well-meaning people often make the damage worse: they reboot the only host that still has evidence, they log in with Domain Admin “to look around,” or they pay a ransom before they know whether backups work.

This chapter is a defensive checklist for a small team. It is not a full CSIRT playbook and it is not advice to investigate a network you do not operate.

## First, decide what “incident” means

An incident is a suspected or confirmed breach of confidentiality, integrity or availability that you need to contain — a ransomware pop-up, a leaked key, a mailbox suddenly forwarding to an unknown address, a public bucket full of customer data. A single failed login is usually not an incident. A pattern might be.

Write down the time you noticed, what you saw, and who is in the room (or the call). That note is the start of the record.

## Contain without destroying evidence

- Isolate affected hosts from the network if malware or an active session is plausible, in a way you can later explain. Pulling every cable in a panic can break the only telemetry you have; have a rough plan beforehand.
- Do not start a casual “cleanup” that overwrites logs, or a full disk wipe, until someone has decided what must be preserved.
- Capture volatile details you may lose (logged-in users, unusual processes, network connections) if you have the skill and the authority. If you do not, isolate and wait for someone who does.
- Reset credentials and sessions for affected accounts from a clean device, especially email, VPN, cloud consoles and directory admins. See [MFA](../identity/mfa-passkeys.md).

Communicate factually, inside a small group, on a channel you still trust. “We think this mailbox was accessed; here is what not to click” is better than silence and better than speculation in a company-wide chat.

## Then investigate and recover

Use [logs](logs-and-siem.md) and backups you prepared earlier. If you have no backups, that is a finding for [ransomware preparedness](ransomware-backups.md) — and it is a painful moment to learn it.

Do not assume the first compromised host is the only one. Look for the same artefact, the same account, or the same outbound destination elsewhere.

Restore from a backup you have tested, after you know how the attacker entered and after you have closed that path. Re-imaging without fixing the cause is a restart of the same incident.

Legal, regulatory and customer-notification duties vary. Know who in the organisation decides, and do not hide an incident to protect a team’s pride.

If you use a language model to draft a timeline or a user notice, strip identifiers, tokens and raw logs first. The [SiberAI security notes](https://siberai.net/en/security) are the rule; the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) are for ordinary product use, not for uploading a disk image.

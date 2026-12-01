# Backups and ransomware readiness

Ransomware is extortion that uses availability (and sometimes a data leak) as leverage. The control that most often decides the outcome is a backup you can restore, that the attacker could not also encrypt or delete.

The **3-2-1** idea is still a good shape: at least three copies, on two different kinds of media or storage, with one copy off-site or otherwise out of the same failure and credential domain. The number is less important than the test: you have restored recently, and the restore worked.

## Make backups hard to destroy

- Use accounts and keys for backup storage that production administrators do not use for daily work.
- Prefer immutable or append-only periods where the provider offers them.
- Do not leave the only backup volume mounted and writable on the same server that would be encrypted first.
- Document how to restore *without* the primary identity provider, in case that provider is involved in the incident.

A backup you have never restored is a hope, not a control. Schedule a restore drill. Time it. Write down what broke (missing credentials, outdated runbooks, DNS that only exists in the failed environment).

## Reduce the blast radius

Patching, least privilege, [MFA](../identity/mfa-passkeys.md) on remote access, and email hygiene against [phishing](phishing.md) shrink the chance of the first foothold. Network and identity segmentation shrink the rest. None of those replaces the backup.

Decide in advance who can speak publicly, whether you have a legal duty to notify, and how you will communicate if email is unusable. Those decisions are part of [incident response](incident-response.md), and they are miserable to invent during a weekend outage.

## What this handbook will not tell you

It will not tell you whether to pay a ransom. That is a legal, operational and sometimes political decision for the organisation that owns the data, often with official guidance in your jurisdiction. It will tell you to practise restore *before* anyone has to have that conversation.

If you draft a restore runbook with an assistant, do not include real backup keys or customer data in the prompt. Follow the [SiberAI security notes](https://siberai.net/en/security). Ordinary product documentation is at [siberai.net/en](https://siberai.net/en); first-time setup is the [quickstart](https://siberai.net/en/docs/quickstart).

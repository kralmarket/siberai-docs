# Cloud configuration hygiene

A large share of cloud incidents are not zero-day exploits. They are public storage buckets, over-broad identity policies, leftover access keys, and debug endpoints that were never turned off. The loop is the same on every major cloud: inventory, restrict, log, and repeat.

This chapter stays at the level of habits. Provider consoles change; the questions do not.

## Identity before objects

Cloud identity (often IAM, plus any directory federation you added) is the real perimeter. Prefer short-lived credentials and roles to long-lived access keys. If a key must exist, scope it, rotate it, and know where it lives. Delete keys you cannot name an owner for.

Least privilege is a process, not a single policy document. Start narrower than is comfortable, then add permissions when a real task fails. Avoid `*:*` “for now.” Require MFA on human console users; see [MFA and passkeys](../identity/mfa-passkeys.md).

Service accounts should not reuse a human’s identity. CI should receive only the permissions it needs to deploy the one project it serves.

## Storage and networks

Object storage is frequently public by accident. Account-level blocks on public access, plus a regular listing of bucket policies, catch more than a one-time checkbox. Encrypt at rest with keys you control when the data deserves it, and do not test those settings with real customer files in a personal lab.

Security groups and network ACLs should follow default deny. Management ports do not belong on the public internet. Prefer a jump host or a provider’s official break-glass path.

## Logs and leftovers

Turn on the provider’s audit trail (CloudTrail-style logs, admin activity, storage access logs as needed) and send it somewhere that survives the original account being tampered with. [Logs and SIEM](../detection/logs-and-siem.md) covers how not to drown in the result.

Delete unused regions, forgotten experiments, and old snapshots that still contain secrets. A quarterly “what is running and who pays for it?” review is a security control.

When you connect a cloud-hosted app to an AI API, treat the cloud secret the same way you would treat a production database password. The [SiberAI security notes](https://siberai.net/en/security) are the constraint on what may be sent to a model; the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) remain the supported way to build the client. This handbook will not invent a second, unofficial integration path.

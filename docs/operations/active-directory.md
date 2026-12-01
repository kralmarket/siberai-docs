# Active Directory for defenders

Active Directory (AD) is still the identity backbone of many organisations. For a blue team, the job is not to memorise every attack path you have seen in a conference talk. It is to know what you have, to shrink what is privileged, and to watch the events that mean someone is changing that picture.

Work in this chapter applies to a directory you operate, or to a lab forest you built. It is not a field guide for someone else’s domain.

## Inventory

List domain controllers, functional levels, trusts, service accounts, users with powerful group membership, and machines that are not running a current, supported operating system. “Powerful” includes the obvious administrator groups and the less obvious rights (the ability to replicate secrets, to control GPOs, or to manage other admins).

Old accounts are a finding. So are passwords that never expire on a privileged user, and so are service accounts that share one password across twenty hosts.

## Hardening that usually pays off

- Tier administration so that a workstation admin is not also a domain admin, and so that daily mail and web browsing do not happen on a privileged session.
- Prefer managed or group-managed service accounts over handwritten passwords where the platform supports it.
- Protect administrative workstations, and require phishing-resistant [MFA](../identity/mfa-passkeys.md) on privileged human accounts.
- Keep domain controllers lean: fewer extra roles, faster patching, tighter ingress.
- Review GPOs and legacy protocols you no longer need. Turning off what you cannot monitor is sometimes the only honest control.

## What to watch

Successful and failed privileged logons, group membership changes, GPO changes, directory replication errors, and the creation of new admin-equivalent accounts are high-value events. If those events never reach your [SIEM](../detection/logs-and-siem.md), you are guessing.

When something looks wrong, follow [incident response](../detection/incident-response.md): preserve evidence, do not “clean up” in a panic, and use privileged accounts only through a path you already trust.

Directory work often overlaps with [cloud identity](cloud-hygiene.md) when the organisation has hybrid federation. Treat the cloud admin role as carefully as Domain Admin.

If you use an assistant to draft a hardening checklist, keep real domain names, admin identifiers and export files out of the prompt. Use the [SiberAI documentation](https://siberai.net/en) as the product reference, the [security notes](https://siberai.net/en/security) as the data rule, and the [quickstart](https://siberai.net/en/docs/quickstart) only if you need a client — not as a place to paste a directory export.

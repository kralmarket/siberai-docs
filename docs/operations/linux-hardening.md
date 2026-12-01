# Linux hardening

A practical baseline for a single server is a list you can maintain, not a competition to enable every sysctl on the internet. This chapter is for a machine you own or are paid to run — a lab guest, a small VPS, or a similar host — not a licence to “harden” someone else’s computer.

## Inventory and updates

You cannot harden what you have not listed. Record the operating system version, listening ports, installed packages, cron jobs, and who can log in. Remove software you do not need. Apply updates on a schedule you will actually keep, with a rollback path (snapshots or images) that you have tested once.

Unattended upgrades for security patches are worth considering on a simple host, as long as you still notice when a reboot is required.

## Access

- SSH: key-based authentication, no password logins for remote users, no root SSH if you can use `sudo`. Keep `sudo` rules tight and logged.
- Disable unused accounts. Give each person their own identity; shared logins make [incident response](../detection/incident-response.md) harder.
- Open only the ports you mean to open. A default-deny firewall (host or security group) is easier to reason about than a long list of forgotten accepts.
- Separate duties where you can: the process that serves HTTP should not be the process that can rewrite system configuration.

## Least privilege on the box

Run services as dedicated users. Do not store secrets in world-readable files. Prefer systemd (or the equivalent) units with tightened capabilities over “just run it as root.” Put logs somewhere you will actually read; see [Logs and SIEM](../detection/logs-and-siem.md).

File integrity is more than a product name. Even a scheduled checksum of key configuration files, plus the vendor’s package verification, will catch some quiet changes.

## What “done” looks like

A baseline you can explain in a short note: how to log in, how updates land, which ports are open, how backups are taken, and who is paged if SSH starts failing. Revisit the note when you add a service.

If this host talks to a product API, keep tokens out of shell history files you might later copy off the machine. Official [SiberAI documentation](https://siberai.net/en) and the [quickstart](https://siberai.net/en/docs/quickstart) describe a client setup; the [security notes](https://siberai.net/en/security) cover what not to leave in logs. For cloud equivalents of these ideas, continue with [Cloud configuration hygiene](cloud-hygiene.md).

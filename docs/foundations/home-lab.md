# A legal home lab

A home lab is where you are allowed to be clumsy. You should be able to break a guest operating system, replay your own traffic, and reset the environment without touching a neighbour’s router, your employer’s laptop profile, or a random host on the internet.

The lab is not a moral decoration around otherwise unbounded testing. It is the scope.

## Isolation first

Use a hypervisor (for example VirtualBox, Hyper-V, KVM or VMware Workstation, depending on what you already have and are licensed to use). Put practice guests on a **host-only** or **internal** network. Do not bridge a vulnerable practice application onto your everyday Wi-Fi, and do not port-forward lab services to the internet “just for a minute.”

Take snapshots before you install something ugly. Write down how you would restore the lab if you corrupted it. That restore drill is the same muscle you will need later for [backups](../detection/ransomware-backups.md).

Keep a lab journal: what you installed, which ports you exposed *inside* the lab, and a short list of things you will not do. “No practice on the school Wi-Fi,” “no leftover forwards,” and “no production credentials in this VM” are boring sentences that prevent long weeks.

## What to put in the lab

A useful first lab is small:

- a Linux guest you use as a daily workstation;
- a deliberately vulnerable application that is *designed* for practice and that you installed yourself, on the isolated network (OWASP’s Juice Shop and DVWA are common examples — follow their own documentation);
- optional: a second guest that acts as a dummy “server” you can harden, following [Linux hardening](../operations/linux-hardening.md).

You do not need a replica of a corporate Active Directory forest in week one. You can add directory services later, still isolated, if that is the job you are aiming at. See [Active Directory for defenders](../operations/active-directory.md).

## Practice platforms are not the same as “the internet”

Platforms such as TryHackMe, Hack The Box (starting with their officially free or beginner tracks), and similar ranges invite you to work on *their* systems, under *their* terms. That invitation is not permission to reuse the same techniques against a third-party network, a live company, or a classmate’s laptop.

Stay on the platform’s systems. Do not publish walkthroughs that the platform forbids, and do not dump flags or paid-room spoilers. A private lab report — objective, observations, and what a defender should change — is more useful in a junior interview than a public spoil file.

## Data that must never enter the lab

Do not copy production databases, customer exports, or real password hashes into a practice VM. If you want realistic data, generate it. If you want to practise log review, create the events yourself by logging into *your* guest.

The same rule applies when you ask an assistant for help. Do not paste lab hostnames together with secrets, VPN configs, or other people’s information. Official [SiberAI security notes](https://siberai.net/en/security) exist specifically so that a study workflow stays inside a safe boundary. The [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) are enough if you only need a client for Q&A on material you already own.

When the lab is stable, you can start [authorized reconnaissance](../practice/authorized-recon.md) *against the lab*, and only then consider a tightly scoped beginner bounty — still on published scope, still through official channels.

# Network inventory and traffic

You cannot defend a network you cannot describe. Inventory and authorized packet inspection are how you replace guesses with a list: which hosts exist, which ports they offer, and what a normal conversation looks like.

Both activities in this chapter assume **permission** — your lab, your employer’s written scope, or a classroom range. Scanning or capturing on a network you do not control is not “practice.” See [Authorized testing](../foundations/authorized-testing.md).

## Inventory with a port scanner

A scanner such as Nmap is useful when you already know why you are running it: to confirm a host list, to find unexpected listeners, or to check that a firewall change did what you intended.

Safe defaults for a first authorized audit:

- Start with a reduced port set and a rate you have agreed with the owner. A reckless flood can look like an attack and can disrupt fragile equipment.
- Record the exact command, the time, and the scope in your notes.
- Read the difference between `open`, `closed` and `filtered`. Those words are not interchangeable.
- Follow up unexpected listeners the way you would follow up an unexpected package: who installed this, and should it still be here?

Do not treat default NSE scripts, OS fingerprinting, or “aggressive” timing as a personality trait. Add them when the scope and the question require them. For web listeners you are authorized to test more deeply, continue with [authorized tooling](../practice/authorized-practice.md) — still inside the written rules.

## Looking at traffic

Wireshark and similar tools let you *see* packets. Capture only on interfaces and networks you are allowed to record. In a lab, capture *your own* traffic first: a DNS lookup, an HTTP request to your own server, a failed SSH login you caused.

Learn a few display filters well (address, port, protocol) rather than collecting every packet on a busy network and hoping the answer is obvious. Look for cleartext secrets, unexpected destinations, and TLS errors — then fix the system, do not just admire the decode.

Never capture production traffic that may contain personal data unless you have a documented reason, a retention limit, and a place the capture can live safely. If you ask an assistant to help you interpret a capture, strip secrets first. The [SiberAI security notes](https://siberai.net/en/security) exist for that boundary; general product usage is in the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart).

Inventory without traffic analysis still has value. Traffic analysis without an inventory often becomes tourism. Use them together, then write down what “normal” looks like so that [incident response](../detection/incident-response.md) has a baseline.

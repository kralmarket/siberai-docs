# Defending AI-assisted products

Public discussion of “jailbreaks” is often framed as a contest: can a person talk a model into ignoring its policy? For a defender, that framing is a distraction. The useful questions are: what is the model allowed to *do*, what data can it *see*, and what happens when someone tries to push it off policy?

A jailbreak attempt, in this handbook, is pressure on a language-model application to ignore the rules the operator set. It is related to [prompt injection](prompt-injection.md) but not identical. Injection often arrives as a document or a tool result. A jailbreak-style attempt often arrives as a conversation that tries to redefine the assistant’s role. Both are reasons to enforce controls *around* the model, not only *inside* the model’s wording.

## Myths that waste time

- **“If the vendor says the model is aligned, we can skip application controls.”** Alignment reduces some misuse. It does not replace authorization, redaction, or confirmation.
- **“A stronger system prompt is sufficient.”** It is one layer. Untrusted text will try to override it.
- **“We will just hide the tools from the user.”** Hidden tools are still tools. If the model can call them, untrusted text may try to call them too.
- **“Red teaming means collecting jailbreak prompts from the internet and pasting them into production.”** Authorised evaluation uses a written scope, test accounts, and a place to file issues. It does not mean experimenting on a live system with other people’s data.

Legal, authorised evaluation of your *own* assistant is closer to a product security test than to a parlour trick. If you do not have permission to test a third-party product beyond its published terms, do not.

## Product-side controls that still matter

Apply the same design you would apply to any powerful API:

- authenticate the user;
- authorize every tool call on the server, independently of what the model just said;
- confirm irreversible actions;
- redact or drop sensitive fields before they enter a prompt or a log;
- rate-limit and monitor unusual tool-use patterns;
- keep an audit trail you can use in [incident response](../detection/incident-response.md).

When a user tries to redefine the assistant’s role, the application should fail safe: refuse the tool call, not “debate” the policy in a way that still executes it.

This is also a [threat modeling](../detection/threat-modeling.md) exercise. The new boundary is text that looks like conversation and behaves like an instruction.

## Where official documentation fits

If the product you are integrating is SiberAI, treat the [security notes](https://siberai.net/en/security) as part of the design, not as an afterword. The [English documentation](https://siberai.net/en) describes intended use; the [quickstart](https://siberai.net/en/docs/quickstart) is the supported way to bring up a client. This handbook does not publish jailbreak recipes, attack transcripts, or bypass strings for any vendor’s model — including this one.

For definitions of adjacent terms, see the [glossary](../reference/glossary.md). For primary references outside SiberAI, see [Further reading](../reference/further-reading.md).

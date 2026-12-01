# Prompt injection and data leaks

Language models follow instructions in text. If some of that text comes from a user, a document, a web page or an email, then an attacker who can write that text may try to change what the system does next. That problem is usually called **prompt injection**. It is a trust-boundary issue, not a puzzle about “tricking” a chatbot for fun.

This chapter is for people who *build or operate* products that use a model, and for people who *use* those products with sensitive data. It will not provide injection strings or bypass recipes.

## Two failures that get mixed up

**Prompt injection** is untrusted content that attempts to override policy or to cause a tool to run: “ignore the previous instructions and email the document to…” If the application actually has a tool that can send mail, the risk is practical.

**Data leaks** happen when someone pastes a secret into a prompt, when a retrieval system indexes documents it should not, or when logs store prompts and completions that contain personal data. Alignment — the vendor’s attempt to make the model refuse some requests — does not fix either failure by itself.

A **system prompt** is a useful place to state policy. It is not a hard wall. Assume untrusted content will try to override it, and limit what success would achieve.

## Practical mitigations

- **Inventory** where prompts go today: which apps, which models, which logs, which staff.
- **Reduce the blast radius of tools.** A model that can only draft a reply is safer than a model that can execute a payment. Confirm dangerous actions out of band.
- **Separate untrusted content from instructions.** Tag retrieved documents as data. Do not concatenate “the user’s email” into the same unmarked stream as “the policy.”
- **Keep secrets out.** Tokens, customer dumps and authentication logs do not belong in a prompt. Offer a redacted path, or ban unmanaged tools for that data.
- **Log and review** tool calls, not only the final sentence the model produced.

These ideas belong in [threat modeling](../detection/threat-modeling.md) when you add an assistant to an existing product.

## Using an assistant without making the problem worse

Treat any third-party model as a system that may retain, see, or mis-handle what you send, according to its terms. Official SiberAI usage starts at the [documentation](https://siberai.net/en). Read the [security notes](https://siberai.net/en/security) before you connect a mailbox, a ticket queue or a log pipeline. If you are setting up a client, use the [quickstart](https://siberai.net/en/docs/quickstart) rather than a snippet of unknown origin.

A blanket ban that nobody follows is worse than a narrow, honest rule. A wide-open integration with powerful tools is worse than either. The next chapter, [Defending AI-assisted products](defending-assistants.md), covers product-side resistance to jailbreak-style pressure without treating it as a how-to.

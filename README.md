# SiberAI Cybersecurity Handbook

English documentation sources for the **SiberAI Cybersecurity Handbook**, a defensive handbook on authorized cybersecurity practice, operations hygiene, incident response and AI-tool safety.

This repository is the intended import source for [Read the Docs](https://readthedocs.org/) under the project slug **`siberai-handbook`**. The published handbook is expected at `https://siberai-handbook.readthedocs.io/`.

It is **not** a copy of the HTML education hub at [kralmarket.github.io/siberai-kaynaklar](https://kralmarket.github.io/siberai-kaynaklar/). The chapters are written as a book: shared introductions, cross-references, a glossary and a further-reading chapter.

Official product documentation:

- [siberai.net](https://siberai.net)
- [English docs](https://siberai.net/en)
- [Security notes](https://siberai.net/en/security)
- [Quickstart](https://siberai.net/en/docs/quickstart)

## Build locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

## License

© SiberAI. Educational use of this copy is welcome with attribution and a link to https://siberai.net/. This handbook does not authorize testing of systems you do not own or have written permission to assess.

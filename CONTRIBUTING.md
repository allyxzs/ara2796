# Contributing to ARA 2796 — Field Biologist · Frogs & Toads

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for field biologists.

## Ground rules
- **Local-first:** core features must work offline from `index.html`, with no account, no tracking and no network calls. Survey data stays on the device unless the user exports it.
- **i18n parity:** every user-facing string and document section exists in English, Portuguese and Spanish. Change all three in the same pull request (README.md, README.pt-BR.md, README.es.md, `docs/guide.md`).
- **Scientific rigour:** survey features should support constant effort, confidence levels and evidence types (seen/heard/photographed/recorded). Absence records matter.
- **Biosecurity and ethics:** promote glove changes, boot/net disinfection between sites, and never translocating animals.
- **Small, focused commits:** one logical change per commit, clear message.

## Development
1. Clone and open `index.html` in a browser — no build step.
2. Make your change, keeping EN/PT/ES in parity.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI (`.github/workflows/ci.yml`) runs the same command on push and pull requests with Node 20.
4. New features need a check in `tests/run.mjs` and a note in `CHANGELOG.md`.

## Documentation
Usage details: `docs/guide.md` (trilingual). Worked examples: `examples/scenarios.md` (English with PT/ES summaries). Keep `docs/banner.svg` in sync with the agent name and theme.

## Pull requests
Describe what changed, why, and how you tested it (`node tests/run.mjs` output). By contributing you agree your work is licensed under the repository LICENSE.

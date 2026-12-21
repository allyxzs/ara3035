# Contributing to ARA 3035 — Dreamer · Creatures

Thanks for helping the Dreamer grow. This is a local-first, trilingual (EN/PT/ES) single-page agent: no account, no server, no tracking, no build step.

## Ground rules
- **Local-first:** never add network calls, analytics, accounts, or external assets. State lives in the browser under the `ara3035:` localStorage prefix.
- **i18n parity:** every user-facing string must exist in English, Portuguese (Brasil), and Spanish with the same meaning. Update `README.md`, `README.pt-BR.md`, and `README.es.md` together when behaviour changes.
- **Honest limits:** dream content is creative reflection, never diagnosis, therapy, or medical advice.
- **One file:** the app stays in `index.html`; docs live in `docs/`, examples in `examples/`, tests in `tests/`.

## Before you commit
Run the test suite:

```bash
node tests/run.mjs
```

It checks required files, trilingual parity, the storage prefix, and honest-limits wording. CI runs the same command on every push and pull request.

## Making changes
1. Open `index.html` in a browser and try EN, PT, and ES.
2. Keep edits small and specific to the Dreamer/Creatures role; avoid generic filler.
3. If you add a fact or quiz item, add it in all three languages and keep it searchable.
4. Update `CHANGELOG.md` and, when usage changes, `docs/guide.md` and `examples/scenarios.md`.
5. Re-run `node tests/run.mjs` and describe the change plainly in your commit message.

## Accessibility
Keep contrast high, focus visible, and controls keyboard-reachable. Language switching must not lose the reader's place or saved progress.

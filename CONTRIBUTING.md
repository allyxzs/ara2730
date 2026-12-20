# Contributing to ARA 2730 — Tracker · Primates

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for tracking primates.

## Ground rules
- **Local-first:** the app must work by opening `index.html` with no server, account, or network. Do not add trackers, remote fonts, or cloud dependencies; observations belong on the user's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR), and Spanish. When you add or change a label, update all three languages and the three READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`) plus `docs/guide.md` where relevant.
- **Wildlife ethics:** tracking guidance must keep primates undisturbed — no baiting, feeding, playback harassment, or approaching infants and sleeping sites.

## Development
1. Clone the repository and open `index.html` in a browser.
2. Make focused changes; keep commits small and descriptive.
3. Run the test suite before submitting:

```bash
node tests/run.mjs
```

All checks must pass. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in any of EN/PT/ES.
- Mention how you verified tracking flows (sign logging, call bearings, session timeline) and language switching.
- Update `CHANGELOG.md` for user-visible changes.

## Reporting issues
Include browser and version, language selected, steps to reproduce, and whether data was stored locally. Never share precise locations of sensitive primate groups in public issues.

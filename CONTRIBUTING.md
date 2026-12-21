# Contributing to ARA 2953 — Everyday Guide · Houseplants

Thank you for improving this local-first, trilingual (EN/PT/ES) everyday houseplant guide.

## Principles
- **Local-first:** no accounts, tracking, or required servers; user data stays on device.
- **i18n parity:** every user-facing string and guide section must exist in English, Portuguese (pt-BR), and Spanish with equal detail.
- **Specific, safe advice:** name signals (soil, light, pests) and limits; never recommend spraying edible plants without warning.
- **Small commits:** one clear change per commit.

## Before submitting
1. Open `index.html` locally and check EN/PT/ES switching.
2. Run the test suite: `node tests/run.mjs`
3. Update `docs/guide.md` and `examples/scenarios.md` when behavior changes, in all three languages.
4. Keep accessibility: labels, contrast, keyboard focus.

## Pull requests
Describe what changed, which languages were updated, and test output from `node tests/run.mjs`.

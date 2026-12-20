# Contributing to ARA 2632 — Earth Cartographer · Winds

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions in any of the three languages are welcome; please keep the other two in step (see i18n parity below).

## Ground rules
- **Local-first:** the agent is a single self-contained `index.html`. No accounts, no servers, no trackers, no network calls at runtime, and no external map tiles. If a feature needs the network, it does not belong here.
- **Offline-friendly:** the page must keep working after first load, on a weak connection or none.
- **No build step:** plain HTML/CSS/JS that a reader can open and understand. Do not add bundlers, frameworks or mapping libraries.
- **Cartographic honesty:** wind belts are climatological averages, not today's weather. State latitude ranges as approximate, note seasonal migration, and never present the page as a navigation or forecast product.

## Running the tests
With Node.js 20 or newer:

```sh
node tests/run.mjs
```

The suite checks that `index.html` is present and self-contained, that all three READMEs exist, and that the trilingual strings stay in parity. CI runs the same command on every push and pull request (`.github/workflows/ci.yml`). Please run it locally before opening a pull request and paste the result in the PR description.

## i18n parity (EN / PT / ES)
- Every user-visible string exists in English, Portuguese and Spanish. Adding a key in one language means adding it in all three, in the same commit.
- Keep `README.md`, `README.pt-BR.md` and `README.es.md` structurally parallel: same sections, same order, same facts.
- The same applies to `docs/guide.md` and the summaries in `examples/scenarios.md`.
- Place and wind names have local forms (trade winds / ventos alísios / vientos alisios; ITCZ / ZCIT / ZCIT). Use the form each language's atlases use, and keep latitude and direction conventions identical across languages.

## Making a change
1. Fork and branch from `main`.
2. Make one focused change per commit, with a clear imperative message (for example, `Add monsoon onset explainer`).
3. Run `node tests/run.mjs`.
4. Open a pull request describing what changed, why, and how you checked it in all three languages.

## Content contributions
New map-reading scenarios, clearer explanations of wind belts, gyres and monsoons, and corrections are especially welcome. Ground claims in standard climatology, give latitude ranges, and distinguish prevailing winds from local and seasonal effects.

## Reporting problems
Open an issue with the page or file, your language, what you expected and what happened. For translation problems, quote the exact string and suggest the replacement.

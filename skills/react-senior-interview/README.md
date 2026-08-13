<img src="./cover.webp" alt="A senior wizard in sunglasses — TheSeniorDev" width="320" align="right" />

# react-senior-interview

**Retrieve it. Explain it. Transfer it.**

An adaptive senior frontend study skill covering React, JavaScript runtime
fundamentals, TypeScript boundaries, browser behavior, performance, and patterns.
It is built from [TheSeniorDev](https://theseniordev.com/)'s original interview
skill and shares the review skill's self-contained principles catalog.

<br clear="right" />

## Use

```text
/react-senior-interview                  # senior interview-mix diagnostic
/react-senior-interview javascript       # JavaScript runtime diagnostic
/react-senior-interview async            # Promise/cancellation drill
/react-senior-interview implementation   # blank-editor fluency loop
/react-senior-interview multiple-choice  # recognition-mode fallback
```

From the repository root, `node bin/install.js --codex` links both skills into
Codex; `node bin/install.js` links them into Claude Code. The skill behavior and
knowledge catalog are identical in either agent.

The default is 10 active-recall questions. Answer with the exact result or
decision, the governing rule, an optional trace, and confidence. Each response is
scored 0–2. Missed principles enter a recovery queue; the final report separates
original mastery from recovery and produces a reusable error ledger.

Focused JavaScript sessions cover scheduling, closures and `this`, values,
identity and mutation, collections, Promise chains, concurrency and cancellation,
browser events, resource lifetime, modules and prototypes, and React transfer. Implementation sessions use
an invariant-first, blank-editor, adversarial-test, clean-rewrite loop.

The canonical catalog lives under `../react-senior-code-review/`. Run
`scripts/sync-references.sh` from the repository root after editing it.

## License

MIT.

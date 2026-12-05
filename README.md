# Campcheck / 营前检查

A small, bilingual pre-trip check for overnight camping. A packed item is not necessarily a verified setup.

**[Try Campcheck online](https://surmountwei.github.io/campcheck/)** · No sign-in or install.

**Try in 30 seconds:** Open the “Cool & damp” example. Ground insulation is “Verify” because an inflatable pad is packed but its R-value is missing. Enter 2.5 against the example target of 3.0, then enter 3.0 and compare the evidence. Switch to “Rainy pivot” to see an enclosed stove setup surface at the top.

## User insight

Before a trip, the hard questions are often dependencies, not missing products: Can the listed pot sit safely on that stove? Is the _least insulated_ sleeping pad verified, not just the one whose label is easiest to find? Are there plans for cooking if it rains? Campcheck separates a true gap from a missing fact, ranks actions before confirmations, and exposes the input behind each result. These are design hypotheses, not claims of user research.

## Run locally

**Offline:** Download [`index.html`](index.html) and open it directly in your browser.

**Source and tests:** Download and extract [`Campcheck-public.zip`](Campcheck-public.zip), then run these commands inside the extracted `campcheck-public/` folder.

- Python 3: `python3 -m http.server 8000 --directory dist`, then visit `http://localhost:8000`.
- Or deploy the contents of `dist/` to a static host. No build or dependencies.
- Tests: Node 18+, `node tests/rules.test.mjs`.

## Implementation and boundaries

The browser uses a small deterministic rule engine. Changes are in memory only; no analytics, account, network request to AI, or storage. The generated hero photo is an illustration, not a real site. The examples and their values are fictional. The sample R-value targets are manually chosen test inputs, not safety thresholds, and are **not** computed from forecast temperatures. A confirmed result means the stated input meets a listed check; it is not a safety certificate. Always follow manufacturer instructions and site rules.

## Where Grok fits next

Add a server-side adapter for **extracting** structured facts from free-form fictional packing notes. A model must return a value (or null), an input quote, and the field ID. Drop any non-literal quote, treat missing values as unknown, and run the same deterministic rules; do not delegate safety advice to the model. Compare exact keyed extraction, evidence fidelity, and omission abstention against labeled fictional cases. This repository ships an evaluation specification, not a live integration, and makes no claim of Grok usage or measured model performance.

## Roadmap

1. **Evidence-first import.** Pilot Grok extraction on bilingual fictional packing notes; show the exact quote beside each suggestion and require human review before applying it. Compare against a simple parsing baseline on field accuracy, quote fidelity and abstention.
2. **Coordinate across groups.** Prototype a shareable checklist with an owner and source for each unresolved item. For example, “parking included” is not the same as permission for a vehicle to stay by the tent overnight. Keep ambiguous answers open and ask the one question that would resolve them.
3. **Reusable pre-trip checks.** Explore offline trip templates and reusable, source-linked rule packs for other small group outings. Study whether they reduce time to a confirmed plan and catch unresolved dependencies. Keep the no-account, local workflow available.

These are planned experiments. The current demo does not call Grok, sync a group checklist or verify live campsite policies.

## Contents

- `index.html`: standalone offline demo, including the illustration.
- `Campcheck-public.zip`: source archive containing `dist/` (demo and illustration) and `tests/` (rule regression tests).
- `GROK-EVAL.md`: planned and unrun model evaluation.

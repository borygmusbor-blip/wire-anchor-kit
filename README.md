# wire-anchor-kit

A practical, human-readable prompt compression and rule-packing kit for prose and AI agent rules.

## Modes at a Glance

- **Hemingway Mark I:** Crisp, full-grammar prose with zero filler or custom aliases. Best for everyday writing, notes, and low-repetition instructions.
- **Wire-Anchor Mark II:** Mark I prose plus a factual `Scope:` line and repetition-gated aliases (`A1`, `A2`...) for long, repetitive agent rule sets where heavy identifiers or flags repeat across many rules or turns.

## Important Warnings & Trade-Offs

- **Test before trusting live agents:** Compressing text can drop negations (`not`, `never`), flip conditions (`unless`, `only`), mangle thresholds, or mix up aliases (`A1` vs. `A2`). A single bad tool call or extra retry turn can cost more than the tokens you saved.
- **Continuous loops carry higher risk:** On constantly running scripts, bots, or hardware/automation loops, an unverified rule error can cause repeated bad actions, extra turns, or real-world cost.
- **Measure task cost, not raw tokens alone:** Track first-try rule accuracy, edge-case pass rate, total tokens including retries, and prompt-cache behavior before rolling changes out.
- **Repetition threshold matters:** Anchors (`A1`, `A2`...) only pay off when repeated terms or flags clear the token cost of defining them.

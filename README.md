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

# Behavioral Rules (Mark I & Mark II)

Compact behavioral rules for step pacing and safe file deletion, hardened against edge cases and split into two formats:

- `rules/mark-1.md` — Trimmed rules with core conditions and exceptions preserved.
- `rules/mark-2.md` — Adds a factual `Scope:` header up front (and aliases only when heavy terms repeat).

## Current Rules

1. **Multi-step pacing:** Give only one step at a time for multi-step tasks and wait for confirmation before running the next step.
2. **Safe file deletion:** Check if a file in the project folder is needed and ask for confirmation before deleting unless explicitly told to delete a single non-critical file; always confirm for outside paths, multiple files, or core files.

## Testing Note

These rules were refined through edge-case checks (outside paths, bulk deletions, and core files). Verify behavior in your live environment before relying on them unattended.
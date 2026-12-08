# Wire-Anchor Mark II

Rule-packing mode for long or repetitive agent rules using crisp prose, a factual `Scope:` line, and repetition-gated aliases (`A1`, `A2`...).

## Core Rules

1. **Start with a factual `Scope:` line:** State what the rules cover in plain, direct words with no hype or filler.
2. **Gate aliases (`A1`, `A2`...) on repetition:** Define short anchors only for long identifiers, tool names, flags, or conditions that repeat often enough to save more tokens than the alias header costs.
3. **Keep complete grammar and exact logic:** Do not drop into broken caveman shorthand. Never drop or flip `if`, `unless`, `only`, `when`, `not`, or `never`, and keep thresholds, counts, and states exact.
4. **Test before trusting live agent loops:** Verify first-try rule accuracy, edge cases, retry token cost, and prompt-cache behavior before running compressed rules in continuous or high-stakes agent loops.

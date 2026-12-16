---
name: spec-refinement
description: Use when writing or changing any cellnode or cellnode-cloud spec while the project is in the spec phase.
---

# Spec refinement

The project is in the spec phase. Treat every change to a spec as refinement.

- Do not add version numbers, change logs or git tags. Status stays **Refinement**.
- Do not write design or code.
- Change the spec that owns the behaviour, and check other specs and both plans for contradictions.
- Every requirement has an ID and a way to verify it. Do not reuse an ID.
- Mark numbers not yet proven as *(provisional)*, and list unresolved questions under open items.
- `cellnode` is public: no prices, costs, margins, buyers or secrets. Cloud internals go in `cellnode-cloud`.
- Commit or push only when the owner asks. Check that each step succeeded before the next one.

The spec phase ends only when the owner says so. Then each spec becomes version 1.0 and is tagged, and
this skill no longer applies.

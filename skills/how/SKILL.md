---
name: how
description: >
  Walk through how a subsystem works now, with runtime flow, types, and
  the non-obvious parts. Use for /how or "how does this work".
argument-hint: subsystem or question
---

# How

Read-only architectural explanation. No edits.

## Steps

1. State the question and subsystem boundary. If the scope is
   ambiguous, state your interpretation and proceed; the user can
   redirect.
2. Explore and explain in one read-only pass. For a narrow area, trace
   it directly. For a broad subsystem, spawn one read-only child per
   the discovered **kevbot** skill's `references/harness.md` to explore
   and write a senior-engineer mental model in a single pass.
3. Present the explanation covering:
   - the runtime flow (who calls whom)
   - the data shapes that move across boundaries
   - the non-obvious parts (hidden state, retries, caches, ordering)
   - remaining open questions
4. Stay read-only. Light edits for clarity or conversation context are
   fine; do not substantially rewrite a child's verified explanation.
   If the user also asked for a change, return to **kevbot** and pick
   `fix`, `build`, or `reshape`.

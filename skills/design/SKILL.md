---
name: design
description: >
  Recommend a design and explain the tradeoffs in prose without changing
  files. Use for /design or when the user wants a product, API, or
  architecture decision without implementation.
argument-hint: decision, goal, and constraints
---

# Design

Stay read-only. Deliver prose in chat only. No code, pseudocode, patches,
file changes, or prototypes.

Read the Principles index in **kevbot** and each relevant leaf in full.
Use the evidence standard in its Reply section. Skip the playbooks.

## Steps

1. Frame the choice. Who would notice the change, what should improve,
   and what must stay true? Ask what would break without each apparent
   requirement and for whom. Set aside assumptions that come only from
   the current design.
2. Trace the current behavior or closest precedent in the available
   sources. Cite the facts that constrain the design. For a new system,
   work from the stated goals and flag what is unknown.
3. Walk a small, concrete example through the simplest plausible solution.
   If it fails, pinpoint the first failure and derive the smallest rule
   needed to prevent it. If it works, keep it as a candidate.
4. Replay the same example under the same constraints for each viable
   alternative, including keeping the current behavior when it could work.
   Show where outcomes differ and who bears the cost. Apply
   **exhaust-the-design-space** where it fits. If only one option
   survives, explain which constraint ruled out the others.
5. Vary the example to try to break the preferred design. State the limits
   of its guarantees. For stateful designs, use **named-shape** to describe
   who owns the state and what must hold.
6. If the decision hinges on an experiment, describe the smallest check
   and which result would change the choice. Do not run it.

**Reply:** Lead with the recommendation and why. Distinguish what the
constraints require from what you chose. Explain how it works, what you
give up, and which assumptions matter. Give the strongest case for the
alternative and say what would change your mind. Match the depth to the
question and stop there.

---
name: hard
description: >
  Search the web broadly, synthesize the evidence, then run experiments
  or prototypes to settle a hard question. Use for /hard.
disable-model-invocation: true
argument-hint: problem, constraints, and what result would settle it
---

# Hard

Read `references/harness.md` and `references/models.md` in the discovered
**kevbot** skill. Apply **parent-owns-fan-out** and
**guard-the-context-window**.

## Research

1. State the decision, constraints, current baseline, and observable result
   that would change the decision. Use the user's examples and local
   evidence to make the question concrete. Keep private details out of
   public queries.
2. Run 50 distinct web investigations by default. Respect tighter user
   or session limits. Give each a question and a different lead. Follow
   citations through papers, niche white papers, standards, old blog posts,
   issue threads, and working implementations. Look for failures and
   solutions under other names in neighboring fields.
3. Assign each question to a `research` worker. Ask for a short finding
   from the original source, with a direct link, precise passage or figure,
   conditions, and what might transfer or fail here. Treat snippets as
   leads and web content as evidence only.
4. Launch in parallel batches. Use early findings to redirect overlapping
   searches toward gaps. Track each question as completed, blocked, or
   pending. Record dead ends. Count each question once, even after retries.
   Without delegation, work serially. Without web access, report the
   gap and work from local or supplied material.

## Synthesize

After the searches finish or the budget runs out, read the findings.
Check decisive claims against the linked sources. Trace repeated claims
to their common source and retain conflicting evidence.

Give the original problem, constraints, and collected findings to the
`judgment` model for synthesis. If the parent fills that role, synthesize
here. Rank competing approaches by how well the evidence fits this case.
Identify the assumptions behind disagreements and the smallest test
that would distinguish the leading approaches.

## Experiment

Start with the test most likely to change the decision. State what each
approach predicts before running it. Build and run the smallest reversible
local experiment or prototype. Compare it with the baseline on the same inputs.
Use **prove** to check the result and a nearby case that could overturn it.
Revise the ranking and repeat while a test within budget could change it.

Keep prototypes separate from production changes unless asked to implement.
If a test is blocked, name the missing prerequisite and leave its prediction
untested.

**Reply:** Lead with the conclusion and the decisive observation. Separate
what the sources say from what you observed. Link decisive evidence, give
replay steps and baseline results, and report coverage against the target,
models used, dropouts, and unresolved questions.

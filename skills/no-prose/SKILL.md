---
name: no-prose
description: >
  Audit unstructured agent-facing Markdown, move enforceable rules into
  code, types, lints, or tests, and prune surviving prose by blinded
  ablation. Use for /no-prose.
disable-model-invocation: true
argument-hint: directory or markdown files to audit
---

# No prose

Audit unstructured agent-facing Markdown in scope, replace enforceable
rules with executable code, types, lints, or tests, and keep only prose
that earns its place under blinded ablation.

Scope defaults to the repository root, or to the directories and files
the user names.

## 1. Inventory and classify

List every unstructured agent-facing file in scope: `AGENTS.md`,
`CLAUDE.md`, project rules, local skills, and architecture or spec docs.
For multi-file audits, record each file's byte size and total bytes
before and after edits.

Classify each individual claim, not just whole files, into:

- **Restates code or checks:** already visible in code, types, scripts,
  or active linters.
- **Mechanically enforceable:** can be expressed as a type, API
  constraint, lint, or test.
- **Irreducible judgment:** policy, tradeoff, or operational rule that a
  check cannot enforce.

## 2. Encode first and cut dead prose

Apply **principle-encode-the-rule** before ablating any prose.

1. Delete claims that restate code, types, package scripts, or rules an
   existing compiler or linter already enforces.
2. Convert mechanically enforceable claims in scope into types, typed
   APIs, tests, or lints whose error message names the replacement.
   Prove each new check fails on a real violation, then delete the prose
   it replaced (**principle-one-home**). Never keep duplicate prose
   beside the check.
3. Never delete an operational, runtime, or security guardrail based on
   a speculative sketch for code you did not inspect or run. Keep those
   guardrails until real enforcing code exists and passes verification.
4. Shrink always-loaded root files (`AGENTS.md`, `CLAUDE.md`) to concise
   survivors that checks cannot catch. Keep task-specific judgment in
   on-demand skills instead of moving it into always-loaded root files.

If zero prose survives Step 2, or the scope is a single short file whose
only survivors are concise unencodable operational or policy guardrails,
stop here and reply concisely without ablation ceremony or byte tables.
If the user asked only for an audit across multiple files, close with a
brief pointer to Step 3 for the surviving prose instead of padding the
reply with an unrun plan.

## 3. Run a blinded ablation eval on surviving prose

Follow the discovered **kevbot** skill's `playbooks/eval.md` for
blinding, cross-vendor judging, and transcript audits whenever surviving
prose remains to justify.

1. Pick 1 or 2 representative real repository tasks, each with an
   objective rubric and automated probe or stress tests.
2. Preregister the prune threshold before running any arm. For example,
   drop the larger instruction set unless its median beats the smaller
   set by a fixed margin with zero probe regressions.
3. Run 3 fresh isolated replicates per arm on clean commits differing
   only in the text under test:
   - **Arm A:** full current instructions and skills.
   - **Arm B:** domain-only instructions.
   - **Arm C:** minimal root instructions only, with no extra skills or
     docs.
4. Audit each run's raw transcript for actual file opens and leaks.
   Separate files the agent opened from text sitting in context, and
   flag any cross-arm read of git history, sibling branches, or sibling
   runs.
5. Grade blinded diffs and built artifacts only. Strip branch names,
   commit hashes, and agent notes first. Run automated probes before any
   LLM judge, and counterbalance A/B order for pairwise judging.

## 4. Report, prune by the rule, and encode failures

1. Report the scorecard across Arms A, B, and C: medians, replicate
   spreads, probe pass rates, and byte sizes before and after.
2. List every doc and skill never opened, every leak or blinding defect
   found in transcripts or artifacts, and where extra prose helped or
   hurt.
3. Delete every doc, rule, or skill that misses the preregistered prune
   rule. Do not rationalize keeping prose that failed the bar.
4. Convert recurring failure modes seen across replicates into a test,
   type, or lint instead of adding new prose.

# Eval

Test whether a skill, instruction, or prompt change improves agent
behavior before promoting it. You own the experiment design: plan,
blind, run, synthesize. Scale the design to the change. Skip full evals
for mechanical edits, and include only controls that can change the
decision.

## Blinding rules

- Use ordinary project-shaped directory and label names. Never leak arm
  or model names in paths or prompts.
- Do not tell a candidate that other candidates exist.
- Show a judge outputs by sanitized label only, never by model or arm.
- Score paired variants on one scale in a single pass, blind to origin.
  For pairwise judging, swap A/B order across two passes (count order
  flips as ties) to cancel position bias, and check whether winners are
  merely longer (verbosity bias).

## Steps

1. **Frame and preregister.** Freeze the variants, tasks, deterministic
   checks, exclusion rule, and promote threshold before running. Pair
   the variant against an unmodified control on identical `(task,
   model)` cells. Add a negative-control task when the edit could
   over-trigger or bloat unrelated work. For multi-part edits, run an
   ablation (minimal subset or leave-one-out) so dead clauses do not
   ride along. Define deterministic behavioral checks first; write a
   3 to 6 criterion rubric only for subjective dimensions a judge must
   score, and hold both back from candidates.
2. **Isolate sanitized workspaces.** Give each candidate its own clean
   directory or worktree with only the organic project context and the
   arm's variant in place.
3. **Author organic prompts and pilot baseline.** Write what a real user
   would type, with no hint of what is being measured. Pilot the
   baseline once to rule out ceiling or floor effects before scaling up.
4. **Run parallel candidates.** Parent spawns isolated candidates per
   [harness.md](../references/harness.md) and
   [models.md](../references/models.md), using the same prompt per
   `(task, model)` cell. Run `k >= 2` independent trials per cell when
   variance could flip the verdict; report spread or `pass^k`, and call
   gaps inside noise inconclusive. Helpers that only dispatch, poll, or
   pack results run at a lower effort level (`medium`).
5. **Grade deterministically first, then judge cross-vendor.** Run
   objective probes and checks first; skip the LLM judge when
   deterministic checks decide the outcome. When subjective scoring is
   needed, spawn one blinded judge from a different vendor than the
   parent and candidate per [models.md](../references/models.md). An
   `inherit-parent` or `auto` entry never judges. If no other-vendor
   model can run, skip the judge, record the dropout, and evaluate
   yourself.
6. **Audit transcripts for adherence and contamination.** Inspect each
   candidate's transcript through the session capability in
   [harness.md](../references/harness.md), staying inside the active
   workspace. Confirm treatment opened the files under test and control
   never read sibling variants, git history, or sibling runs. Grade
   adherence from files really opened and output shape, never
   self-report. When dropouts or non-adherence occur, report
   intention-to-treat totals over all assigned runs before any
   per-protocol slice.
7. **Read every output yourself and synthesize.** Read candidate outputs
   end to end and compare against the judge's verdict; disagreement
   signals judge bias or an ambiguous rubric. When output quality is
   human-read prose or judgment, include blinded baseline-vs-variant
   pairs so the user can judge directly.

**Reply:** variant under test, checks and rubric, per-candidate notes,
judge verdict (if run), blinded pairs (when prose or judgment matters),
synthesis, and a recommendation to promote, trim, or reject.

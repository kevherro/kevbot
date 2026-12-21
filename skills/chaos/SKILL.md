---
name: chaos
description: >
  Test the current PR for reliability bugs and fix them locally. Use for
  /chaos or requests to stress-test changed behavior and repair regressions.
  Use interrogate for review alone.
---

# Chaos

Limit each test to a caller-visible behavior affected by the PR.
Security assessments and service capacity tests are out of scope.

Inspect the test setup before running it. Use isolated local processes,
disposable fixtures, and local substitutes for external dependencies.
Bound time and resource use. Apply the same limits to baseline runs and
fix verification. Skip and report checks that need remote or shared
services, live credentials, or user data. Continue other local checks.

## Steps

1. Identify the current PR and its target. Use only the named steps from
   **interrogate**, starting with Scope and Intent. Keep the merge base
   and initial working tree, including pending edits, available for
   replay. If you cannot identify the change, ask for the target or diff.
2. Start with the riskiest change in the diff. Use the PR's intent or
   the existing contract to name the expected result for the caller.
   Find an input or sequence of events that could change that result.
3. Use **prove**'s first suitable local driver to exercise the changed
   code, even when the suite passes. Choose cases that fit the change.
   Try a boundary value, overlap two operations, interrupt a save, or
   retry after a simulated timeout. Confirm the condition occurred and
   check the result, persisted state, and side effects.
4. Reduce each failure to a replayable case. Save the input, event order
   or seed needed to repeat it. Apply **interrogate**'s Reproduce,
   Attribute, and Judge steps against the unchanged code under test.
   For a failure after your own edit, also compare with the state just
   before that edit.
5. Patch only verified change findings. Follow the **kevbot** skill's
   `playbooks/fix.md`. Use **tdd** when the repro makes a reliable,
   inexpensive regression test. Replay the original case unchanged.
6. For **prove**'s nearby case, test a legitimate action the fix might
   now prevent. Suppose a retry after a lost reply created a duplicate
   document. Verify that retrying leaves one copy. Then request two
   copies deliberately. Both must survive a reload.
7. Repeat for new failures and the remaining affected behaviors. Rerun
   earlier cases on the final tree. Finish when a fresh pass finds no
   new attributable failure or further progress is blocked.

Leave only verified fixes and regression tests as local edits. Preserve
unrelated work. If nothing qualifies, leave no changes. Commit or push
only when asked.

**Reply:** Name the scope, what you exercised, and what you simulated.
For each fix, give the repro, expected result, observations before and
after, and the nearby case. Separate existing defects, unresolved
failures, and untested paths. Say when no new failure was reproduced.

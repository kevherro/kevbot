---
name: chaos
description: >
  Stress-test the current PR, fix confirmed bugs locally, and try to break
  the fixes. Use for /chaos or a request to break and repair a PR.
  Use interrogate for review alone.
---

# Chaos

Run experiments in isolation with disposable data and services. Bound
time, load, and resource use. Keep probes away from production, shared
services, and the user's data.

## Steps

1. Identify the current PR and its target. Use only the named steps from
   **interrogate**, starting with Scope and Intent. Keep the merge base
   and initial working tree, including pending edits, available for
   replay. If you cannot identify the change, ask for the target or diff.
2. Start with the riskiest changed behavior. Name what the caller must
   observe and the assumption most likely to break that promise. Choose
   a concrete way to violate the assumption, even if all tests pass.
3. Drive the real path using **prove**'s driver selection. Vary what
   matters for this change, such as input boundaries, event order,
   concurrency, interruption, retries, or load. Check the resulting
   state and side effects. Confirm the trigger actually occurred.
4. Reduce each failure to a replayable case. Save the input, event order
   or seed needed to repeat it. Apply **interrogate**'s Reproduce,
   Attribute, and Judge steps against the unchanged code under test.
   For a failure after your own edit, also compare with the state just
   before that edit.
5. Patch only verified change findings. Follow the **kevbot** skill's
   `playbooks/fix.md`. Use **tdd** when the repro makes a reliable,
   inexpensive regression test. Replay the original case unchanged.
6. Try to break the fix. For **prove**'s nearby case, pick a legitimate
   action the repair might now prevent. Suppose a retry after a lost
   reply created a duplicate document. Verify that retrying leaves one
   copy. Then request two copies deliberately. Both must survive a reload.
7. Repeat for new failures and the remaining risky paths. Rerun earlier
   cases on the final tree. Finish when a fresh pass finds no new
   attributable failure or further progress is blocked. Continue
   independent checks when one path is blocked.

Leave only verified fixes and regression tests as local edits. Preserve
unrelated work. If nothing qualifies, leave no changes. Commit or push
only when asked.

**Reply:** Name the scope and what you exercised. For each fix, give the
repro, expected result, observations before and after, and the attempt
to break the fix. Separate existing defects, unresolved failures, and
untested paths. Say when no new failure was reproduced.

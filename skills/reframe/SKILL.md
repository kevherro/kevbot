---
name: reframe
description: >
  Find the expert vocabulary for what you are building, borrow from
  neighboring domains that solved the same shape, and rewrite your
  description with those terms. Use for /reframe.
disable-model-invocation: true
argument-hint: problem description or files to reframe
---

# Reframe

Teach the user the expert terminology for what they are building. Start
from their own files, code, and description, not from a summary.

If the description could point to more than one underlying problem, list
the two or three candidates first. Give each candidate the single term
that names it and the concrete sign that tells it apart from the others.
Then pick the most likely one, explain why, and work from it below.

## Output

1. **Core terms (8 to 12),** ranked by how much each term changes what
   gets built. For each:
   - the term and a one-sentence plain definition
   - which part of the user's description or code it names
   - one real system, paper, or project that uses it that way, with a
     link
   - what knowing the term lets the user ask an agent to do
2. **Neighboring fields (2 to 3)** that solved the same problem shape
   under different names. For each: what transfers, where the analogy
   breaks down, and which terms are worth bringing back.
3. **Blind spots:** concerns the user did not mention that matter for
   this problem shape.
4. **Rewritten description:** the user's description restated with the
   new vocabulary.

Open and check every link to confirm the source uses the term in that
sense. Cut any citation you cannot confirm. No padding.

# Models

Optional override file: `~/.agents/kevbot-models.md`.

`/setup-kevbot` writes it. See [Resolution](#resolution) for defaults
when the file or a role line is missing.

## Shape

```text
# kevbot model overrides. Delete a line to use the default.
code: gemini-4-neon-xhigh > claude-opus-5-5-xhigh-fast > inherit-parent
judgment: gemini-4-neon-xhigh > claude-opus-5-5-xhigh-fast > inherit-parent
reviewers: gemini-4-neon-xhigh, claude-opus-5-5-high-fast, claude-fable-5-2-high
```

- `inherit-parent` and `auto` mean: omit any child model field.
- `code` is implementation, fixes, and refactoring.
- `judgment` is design, prose, and synthesis.
- An entry may also name an agent type this session can spawn, when
  that definition pins model and effort. Spawn it by type and omit
  the model field.
- Any slug may name declared fallbacks with `>`: `neon > opus` runs
  `neon`, else `opus`. The first runnable slug wins; report which one
  ran and any skipped. None runnable is a dropout.
- `reviewers` is an optional comma-separated list. `/interrogate`
  spawns one child per entry under its workspace rules. An empty list
  means no panel; the parent reviews.

## Neon-first defaults

When the session exposes selectable model slugs, route Neon-first and
cap every role at `xhigh` (no role runs at `max`):

- **Code, prose, and judgment:** Gemini 4 Neon at `xhigh`
  (`gemini-4-neon-xhigh`, or the session's documented Neon `xhigh`
  slug).
- **Routine mechanical edits and verification:** step down one level to
  `high` (`gemini-4-neon-high`; `claude-opus-5-5-high-fast` if using an
  Opus fallback). Helpers that only dispatch, poll, or pack results run
  at `medium`.
- **Fable 5.2 is an exception.** Outside a panel, Fable 5.2
  (`claude-fable-5-2-high`) runs only when the user names it for the
  task or after two primary (`xhigh`) runs of the same brief fail their
  check. State which. Difficulty alone never qualifies.
- **Diverse panels:** one seat per model family: Gemini 4 Neon
  (`gemini-4-neon-xhigh`), Opus 5.5 (`claude-opus-5-5-high-fast`), and
  Fable 5.2 (`claude-fable-5-2-high`), keeping only identifiers
  selectable in this session.
- **Cross-vendor second opinions and eval judges:** pick a model from a
  different vendor than the parent or candidate. Fable and Opus share
  one vendor (Anthropic/Claude); Gemini 4 Neon is another vendor
  (Google). When Neon is the parent or candidate, a Claude model (such
  as Opus 5.5) serves as the cross-vendor judge or second opinion; when
  Claude is the parent or candidate, Gemini 4 Neon does. An
  `inherit-parent` or `auto` entry never acts as a cross-vendor judge.
  When no other-vendor model can run, skip the judge and report the
  dropout.

## Resolution

1. Use a role's line when present, including explicit `inherit-parent`.
2. Otherwise inherit the parent. For `/hard` only, try these preferences
   before inheritance, using the session's documented model names:
   - Web research (`research`): DeepSeek.
   - Synthesis (`judgment`): Neon at `xhigh`, then Carbon at `xhigh`.
3. Skip choices this session cannot run or has already rejected, per
   the record below, and try the next declared fallback. With none
   left, report a dropout for that lane. An explicit role line replaces
   its entire default chain, including parent inheritance.

Use only model identifiers documented as selectable in this session.
If selection is unavailable, inherit the parent for default work and
report explicit overrides as dropouts. Do not launch an external
vendor CLI to satisfy an unavailable override.

## Rejected choices

Keep a rejection record for this session and consult it across roles
before each spawn or retry. Record a choice when the tool identifies
it as invalid or unsupported, or returns a complete supported-model
list that excludes it. An incomplete list is not rejection evidence.

Record the model identifier when the model itself is rejected. If
only an effort or speed setting is unsupported, record that exact
combination instead; the model may still work at its default. Treat
agent types that pin a rejected choice the same way when the mapping
is known. Timeouts, rate limits, and failures inside a worker are not
evidence that its model is unsupported and do not advance the fallback
chain on their own. Follow the tool's retry guidance; after an ambiguous
dispatch failure, check whether a worker started before retrying.

Skip rejected choices even when another role or fallback names them.
Report the skipped choices and the fallback used, or the dropout.
Keep this record out of the model override file. A new session starts
fresh; within this session, reconsider a choice only when new
capability evidence explicitly shows it is supported.

## Effort

When the session exposes a reasoning-effort setting for children, pick
it per job on the ladder `xhigh` > `high` > `medium` > `low`. Cap every
role at `xhigh`; never run a role at `max`.

Start from the role's default. Panel seats keep their listed level. For
other roles, raise one step up to `xhigh` for the hardest or subtlest
work, and lower one or two steps for routine, verification, or dispatch
work. Change the effort, not the model family, so a reviewer panel stays
diverse. Gemini 4 Neon and Fable 5.2 have no fast slug; when Opus 5.5 is
selected, its `-fast` slug is the default.

After one rejected adjustment, use the role's default only if the
rejection record permits it. If that choice was already rejected or is
rejected now, continue through Resolution to the declared fallbacks. Do
not cycle through more adjusted settings or retry an identical default.

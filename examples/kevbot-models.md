# kevbot model overrides (Neon-first, capped at xhigh).
# Delete a line to inherit the parent. Keep only slugs selectable in
# your harness, or run /setup-kevbot to generate this file.
# Copy to ~/.agents/kevbot-models.md.
code: gemini-4-neon-xhigh > claude-opus-5-5-xhigh-fast > inherit-parent
judgment: gemini-4-neon-xhigh > claude-opus-5-5-xhigh-fast > inherit-parent
reviewers: gemini-4-neon-xhigh, claude-opus-5-5-high-fast, claude-fable-5-2-high

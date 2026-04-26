<h1 align="center">codex-history-manager</h1>

<p align="center">
  <strong>This is a signpost, not an app.</strong>
</p>

If you're looking for a macOS app that browses, searches, and resumes your <a href="https://github.com/openai/codex">Codex CLI</a> sessions, you want **Chronicle**. It ships from a single repo because it reads all three CLI providers in one app:

→ **<https://github.com/josephyaduvanshi/claude-history-manager>**

The repo name says "claude" because Chronicle started there. From v0.2.0 onward it reads `~/.codex/sessions/` natively, alongside Claude Code and Gemini CLI, and treats them as separate datasets so a Codex pin doesn't end up under Claude.

## What Chronicle does for Codex sessions

- Indexes every `~/.codex/sessions/<year>/<month>/<day>/rollout-*.jsonl` file into a local SQLite database.
- Pulls the real model name out of `turn_context.payload.model` (no more "openai" showing up as the model).
- Files Touched is built from Codex's actual tool calls: `apply_patch` plus the read-shaped `exec_command` invocations.
- "Resume in <Terminal>" runs `codex resume <uuid>` (subcommand, not a flag, easy to get wrong) in your default terminal with the session's `cwd` preserved.
- FTS5 body search across every Codex transcript via `/full: <phrase>`.
- Per-provider data isolation: tags, pins, archive flags, smart folders, custom titles, and notes are kept separate per provider.
- iCloud Drive metadata sync that preserves the provider tag end to end so a Codex pin on one Mac doesn't show up under Claude on another.

## Install

```bash
brew tap josephyaduvanshi/chronicle
brew install --cask chronicle
```

Or grab a `.pkg`, `.dmg`, or `.zip` from <https://github.com/josephyaduvanshi/claude-history-manager/releases>.

See the main repo for the full feature list, screenshots, FAQ, and source.

## License

The Chronicle app is MIT-licensed. See the main repo for details. This stub repo is unlicensed and exists only to help people who search "codex history manager" land on the right project.

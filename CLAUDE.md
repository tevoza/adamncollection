# Claude Code

Agent instructions for this repo live in [`AGENTS.md`](AGENTS.md) — read that first.

Repo-local skills live in `.claude/skills/`:

- `write-blog-post` — the workflow for writing a new post, or revising an existing one to match the house pattern (starting with a review of it): page bundle, concise style, footnoted sources, SVG diagrams in the site palette, a build/footnote check script, and two independent review rounds.

`.claude/settings.json` has `ask` rules: git and gh commands that create or push commits need the user's approval.

There are no repo-local hooks or subagents yet. If that changes, document it here.

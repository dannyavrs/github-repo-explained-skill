# GitHub README Guide

Portable skill for turning a public GitHub repository URL into:

- a friendly summary
- a beginner-first tutorial
- key aspects to know

The skill reads the repo README with `gh` and uses Context7 only when a current framework or library docs check would materially improve accuracy.

## Repo Layout

- `skills/portable/github-readme-guide/`: shared core skill
- `skills/codex/github-readme-guide/`: Codex adapter
- `.claude/commands/github-readme-guide.md`: Claude Code command
- `.mcp.json`: project Context7 MCP config for Claude Code

## Requirements

- `gh` CLI installed
- valid `gh` authentication for GitHub access
- Context7 MCP available

## Use In Codex

Install the shared core to `~/.agents/skills/github-readme-guide` and the Codex adapter to `~/.codex/skills/github-readme-guide`.

Then either invoke it explicitly:

```text
Use $github-readme-guide to explain https://github.com/owner/repo
```

Or ask naturally with a repo link:

```text
Explain this repo: https://github.com/owner/repo
```

The skill is configured for implicit invocation, so natural prompts should match when a GitHub URL is present.

## Use In Claude Code

Open this repo in Claude Code and run:

```text
/github-readme-guide https://github.com/owner/repo
```

The command reads the portable skill from this repository and uses `.mcp.json` for Context7.

## Output

The skill returns a short in-chat explanation and writes a full guide to:

```text
./repo-guides/<owner>-<repo>.md
```

## Notes

- v1 supports public GitHub repos only
- the README is the primary source of truth
- the skill does not do a broad codebase scan
- if `gh` is unavailable or unauthenticated, the user should paste the README instead

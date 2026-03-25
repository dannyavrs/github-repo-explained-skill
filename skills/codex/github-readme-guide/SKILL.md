---
name: github-readme-guide
description: Explain a public GitHub repository from its README by delegating to the shared portable github-readme-guide skill, then produce a beginner-friendly summary, tutorial, and key-aspects guide. Trigger when the user shares a GitHub repo URL and asks to explain this repo, summarize it, show how to use it, onboard them to it, or highlight key aspects from the README.
---

# GitHub README Guide

## Overview

This is the Codex-native adapter for the shared portable skill installed at `~/.agents/skills/github-readme-guide`.

Typical trigger phrasing includes "explain this repo", "summarize this repo", and "how do I use this repo?" when a GitHub URL is present.

## Adapter Workflow

1. Read `/Users/dannyavrs/.agents/skills/github-readme-guide/SKILL.md`.
2. Read any referenced files from `~/.agents/skills/github-readme-guide/references/` as needed.
3. Follow the shared skill instructions for retrieval, Context7 usage, output shape, and failure handling.

## Codex-Specific Notes

- Keep the current working directory as the destination for `./repo-guides/<owner>-<repo>.md`.
- Use `gh` for GitHub retrieval and do not substitute GitHub MCP.
- Use Context7 only for small, current-docs checks when the shared core calls for it.
- If the shared portable skill is missing, tell the user the expected path `~/.agents/skills/github-readme-guide` and stop instead of improvising a different workflow.

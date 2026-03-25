---
argument-hint: [public-github-repo-url]
description: Explain a public GitHub repo from its README
---

Read and follow the shared portable skill at @skills/portable/github-readme-guide/SKILL.md.

Treat `$ARGUMENTS` as the public GitHub repository URL.

Follow the shared skill exactly:

- use `gh` for repository metadata and README retrieval
- use Context7 only when current framework or library docs materially improve accuracy
- produce a concise in-chat explanation
- write the full guide to `./repo-guides/<owner>-<repo>.md`
- if `gh` is missing, unauthenticated, or access fails, say exactly what is missing and ask for pasted README content instead of guessing

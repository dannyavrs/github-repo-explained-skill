---
name: github-readme-guide
description: Turn a public GitHub repository URL into a beginner-friendly summary, usage tutorial, and key-aspects guide by reading the repository README with gh and optionally checking current framework or library docs with Context7 when freshness matters. Trigger when the user shares a GitHub repo link and asks to explain this repo, summarize this repo, show how to use it, onboard to it, or highlight key aspects from the README, without requesting a full codebase scan.
---

# GitHub README Guide

## Overview

Use this skill to explain a public GitHub repository from its README, not from a deep source dive. Retrieve repository facts and README content with `gh`, use Context7 only when current framework or library docs would materially improve accuracy, then produce both a concise chat explanation and a saved Markdown guide.

Common trigger shapes:

- "Explain this repo: https://github.com/owner/repo"
- "Summarize this GitHub project for me"
- "How do I use this repo?"
- "I pasted a repo link, walk me through it"

## Workflow

1. Validate the input URL.
2. Check that `gh` is available and usable.
3. Retrieve lightweight repo metadata and the README with `gh`.
4. Decide whether a small Context7 lookup is necessary.
5. Write the full guide to `./repo-guides/<owner>-<repo>.md`.
6. Return a shorter chat version that mirrors the saved guide.

## Validate Input

- Accept only public GitHub repository URLs in v1.
- Normalize the URL to `owner/repo`.
- If the user gives a non-GitHub URL, say v1 supports public GitHub repository URLs only.
- If the URL points to a branch, blob, or subdirectory, recover the repository root when that is unambiguous.
- If the repository appears private or inaccessible, ask the user to paste the README instead of guessing.

## Check Tooling

- Use `gh` as the only GitHub integration.
- Verify `gh` exists before attempting retrieval.
- If `gh` is missing, stop and tell the user to install `gh` or paste the README content.
- If `gh` authentication is invalid or repository access fails, say that clearly. Do not switch to GitHub MCP or broad web scraping in v1.
- Use Context7 only for freshness-sensitive framework or library documentation.
- If Context7 is unavailable and a current-docs check is necessary to avoid guessing, say that explicitly in `Unknowns / Gaps`.

## Retrieve Repository Facts

- Retrieve lightweight metadata with `gh repo view OWNER/REPO --json ...` or an equivalent `gh` command.
- Retrieve the README with `gh api repos/OWNER/REPO/readme`.
- Decode the README content locally after retrieval.
- Do not clone the repository in v1.
- Do not scan source files or infer behavior from implementation details in v1.
- Treat the README as the primary source of truth. Use repo metadata only to clarify names, ecosystem, and other obvious facts.

## Use Context7 Sparingly

- Trigger Context7 only when the README references a framework, library, or API whose current docs could change setup or usage advice.
- Keep the lookup narrow and task-specific.
- Use Context7 to verify or refine README-backed instructions, not to replace the README.
- Do not invent commands, environment variables, or setup steps from Context7 alone.
- Good triggers:
  - current Next.js or React setup details
  - current Prisma configuration or query syntax
  - current Supabase auth or policy docs
  - framework configuration names that may have changed
- Bad triggers:
  - feature summaries
  - repository purpose
  - licensing or authorship
  - commands already fully documented in the README

## Output Contract

- Always produce both outputs:
  - a concise chat response
  - a full Markdown guide saved to `./repo-guides/<owner>-<repo>.md`
- Use these sections in this exact order:
  1. `Friendly Summary`
  2. `How To Use It`
  3. `Key Aspects`
  4. `Unknowns / Gaps` only when evidence is missing, ambiguous, or freshness could not be verified
- Follow the structure and tone rules in `references/output-template.md`.

## Content Rules

- Write for a beginner audience.
- Keep the tone warm, clear, and practical.
- Start the Markdown artifact with:
  - repository name
  - GitHub URL
  - primary ecosystem if confidently known
  - confidence note when the README is sparse or unclear
- In `How To Use It`, cover:
  - what the project is for
  - prerequisites
  - install or setup steps supported by the README
  - the first successful run
  - a minimal first-use workflow
- In `Key Aspects`, cover:
  - core concepts
  - notable capabilities
  - important caveats or limitations
- Label any inference clearly.
- Do not present inferred details as confirmed facts.

## Failure Handling

- Missing `gh`: explain what is missing and ask for pasted README content if the user wants to continue immediately.
- Invalid `gh` auth or denied repo access: say so clearly and ask the user to authenticate `gh` or paste the README.
- Missing README: say that the repository does not expose a usable README through `gh` and ask for pasted README content.
- Sparse README: still produce the guide, but use `Unknowns / Gaps` to mark what could not be verified.

## References

- Read `references/output-template.md` for the exact output structure and writing rubric.
- Read `references/tooling-and-freshness.md` for the `gh` retrieval flow and Context7 decision rules.

# Tooling And Freshness

## GitHub Retrieval

Use `gh` for all GitHub access in v1.

Suggested flow:

1. Normalize the GitHub URL to `owner/repo`.
2. Retrieve repo metadata with `gh repo view OWNER/REPO --json ...`.
3. Retrieve the README with `gh api repos/OWNER/REPO/readme`.
4. Decode the README content locally.

If `gh` fails because it is missing, unauthenticated, or denied access:

- say exactly which condition blocked the request
- do not fall back to GitHub MCP
- do not silently substitute a broad web scrape
- ask the user to authenticate `gh` or paste the README content

## When To Use Context7

Use Context7 only when a current-docs check materially improves correctness.

Use it for:

- framework setup that may have changed recently
- library configuration names or command syntax
- current API or auth examples for tools named in the README

Do not use it for:

- repo summaries
- feature lists
- commands already fully documented in the README
- inferring undocumented project behavior

## How To Mention Freshness

If Context7 materially changes or validates a detail, phrase it like this:

- "The README points to Next.js setup; current Next.js docs confirm ..."
- "This step is clarified by current Prisma docs ..."

If Context7 is unavailable but would have been useful:

- keep the README-backed explanation
- add a brief note in `Unknowns / Gaps` that current framework docs could not be checked

## Output Professionalism

- Keep the saved guide structured and skimmable.
- Avoid hype language.
- Separate confirmed README facts from current-docs clarifications.
- Prefer a short, useful tutorial over an exhaustive rewrite of the README.

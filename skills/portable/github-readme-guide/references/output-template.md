# Output Template

Use this exact high-level shape for the saved Markdown artifact. Keep the chat response shorter, but preserve the same section order.

```md
# <Repo Name>

- GitHub URL: <https://github.com/owner/repo>
- Primary ecosystem: <language/framework or "Unknown">
- Confidence: <High | Medium | Low> - <short reason>

## Friendly Summary

Explain what the project is, who it is for, and why someone would use it. Keep this approachable and free of jargon where possible.

## How To Use It

### Prerequisites

List only prerequisites that are explicitly supported by the README or clearly implied by the ecosystem.

### Setup

List install and configuration steps from the README. Keep commands intact when they are documented.

### First Run

Explain the first successful run or startup path.

### Try This First

Suggest the smallest useful first workflow a beginner can follow after setup.

## Key Aspects

- Core concept or architectural idea
- Important capability
- Important capability
- Caveat or limitation when relevant

## Unknowns / Gaps

Only include this section when the README is missing details, appears stale, or references framework/library details that could not be freshness-checked safely.
```

## Writing Rules

- Prefer plain language over internal terminology.
- Keep sections practical, not promotional.
- Preserve exact commands from the README when they exist.
- If you infer an ecosystem or a likely prerequisite, say that it is inferred.
- If Context7 changes or refines advice, state that it was verified against current docs rather than presenting it as README text.

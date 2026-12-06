---
name: release-notes-composer
description: Transform commit logs, merged PR titles, or internal sprint notes into crisp, user-facing release notes or Keep a Changelog entries using Zero Shot's release-notes and changelog-entry lenses with strict version and issue-ID fidelity checks.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: release-notes
---

# Release Notes Composer

Convert raw git commits, PR lists, or engineering tickets into clear, benefit-driven release notes tailored for users, customers, or developers — with zero hallucinated features.

## When to Use This Skill

- Publishing a GitHub Release, product changelog, or customer-facing update.
- Translating cryptic commit messages into plain, scannable user impact.
- Maintaining a `CHANGELOG.md` in Keep a Changelog format.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Collect exact changes:**
   - Pull commit/PR data (e.g., `git log --no-merges --pretty=format:"- %s (%h)" v1.0.0..HEAD`) or paste raw release bullets.
   - Tag internal-only chores separately so noise does not drown out user-visible changes.
   - Record exact version numbers, release dates, migration steps, and breaking changes.
2. **Choose the right lens (free check via `search_lenses` if needed):**
   - `release-notes` — user-facing software engineering release notes.
   - `release-notes-pm` — customer- and product-oriented launch notes.
   - `changelog-entry` — strict Keep a Changelog (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`).
3. **Transform & verify:**
   - Call MCP tool `transform_text` with the chosen `lensId`.
   - Call MCP tool `verify_fidelity` comparing the source change list against the generated release notes to guarantee version numbers, dates, PR/issue IDs, and breaking changes are completely accurate.

## Zero-Dependency `curl` Fallback

```bash
# Free lens lookup for release notes variants
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"user facing release notes changelog","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw commit bullets>","lensId":"release-notes"}'
```

## Guardrails

- Lead with user impact rather than internal refactors unless a breaking API/config change is involved.
- Never invent features, performance percentages, or resolved issue numbers not present in the source commits.

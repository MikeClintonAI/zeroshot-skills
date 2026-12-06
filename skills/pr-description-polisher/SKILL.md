---
name: pr-description-polisher
description: Turn raw git diffs, commit lists, or rough engineering notes into crisp, reviewer-ready pull request descriptions using Zero Shot's pr-description lens with fidelity verification so file paths, issue IDs, migrations, and breaking changes stay intact.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: pr-description
---

# PR Description Polisher

Transform rough commit logs, `git diff` output, or scattered bullet notes into a clean, scannable pull request description that speeds up code review without losing technical precision.

## When to Use This Skill

- Opening or updating a GitHub, GitLab, or Bitbucket pull request.
- Summarizing a multi-commit feature branch or refactor for reviewers.
- Tightening a rambling PR description while preserving every breaking change, migration step, and test result.

## Setup (Zero Install)

Connect to Zero Shot's hosted Streamable HTTP MCP server:

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

Optional standalone CLI (zero npm dependency):

```bash
curl -fsSL https://zeroshot.now/install.sh | ZEROSHOT_CLI_ONLY=1 sh
```

## Workflow

1. **Collect source facts:**
   - Extract the change set (`git log --oneline origin/main..HEAD` and `git diff --stat origin/main..HEAD`) or use the author's rough PR notes.
   - List every non-negotiable fact: motivation/ticket ID, changed files or subsystems, schema/env/config changes, test commands run, and rollback or breaking-change notes.
2. **Pre-flight audit (free):**
   - Call MCP tool `audit_draft` (or `suggest_lenses`) on the assembled draft to spot missing context, ambiguous phrasing, or bloat.
3. **Transform through `pr-description`:**
   - Call MCP tool `transform_text` with `lensId: "pr-description"` and the assembled draft.
   - For ultra-tight summaries on small patches, follow up with `lensId: "concise"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` comparing the original source facts against the rewritten PR description.
   - Confirm zero drift on issue numbers, file paths, metrics, flags, test counts, and breaking changes.
5. **Deliver reviewer-ready Markdown:**
   - Organize clearly into **Summary**, **Key Changes**, **Testing / Verification**, and **Risks / Rollback** (when applicable).

## Zero-Dependency `curl` Fallback

If an MCP client is not attached, query Zero Shot's REST endpoints directly:

```bash
# Free lens suggestion for a draft
curl -fsSL -X POST https://api.zeroshot.now/suggest-lenses \
  -H "Content-Type: application/json" \
  -d '{"text":"refactored auth middleware to validate jwt exp and added 12 unit tests","appContext":"github","count":5}'

# Fidelity-verified transform (x402 v2 pay-per-call; $0 charge on fidelity rejection)
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<your draft>","lensId":"pr-description"}'
```

## Guardrails

- Never invent benchmark numbers, test passes, or ticket IDs not present in the repo or notes.
- Never hide a breaking change or database migration inside vague wording like "minor cleanup."

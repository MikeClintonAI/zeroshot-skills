---
name: executive-status-update
description: Distill sprawling engineering progress logs, sprint updates, or project metrics into a crisp, C-suite-ready executive status update using Zero Shot's stakeholder-update and tldr lenses while preserving every KPI, date, risk, and decision ask.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: stakeholder-update
---

# Executive Status Update

Turn detailed team notes, Jira dumps, or technical progress logs into an inverted-pyramid status brief that executives and stakeholders can scan in 30 seconds.

## When to Use This Skill

- Writing a weekly or monthly leadership update, board snippet, or sponsor brief.
- Escalating schedule risks, budget shifts, or cross-team blockers to decision-makers.
- Condensing a multi-page engineering doc into a crisp BLUF (Bottom Line Up Front) summary.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Extract executive signal:**
   - Identify: **Overall Status** (Green / Yellow / Red), **Key Wins / Milestones**, **Risks & Blockers**, **Metrics / KPIs**, and **Decisions Needed** (with owner and deadline).
2. **Audit raw draft (free):**
   - Call MCP tool `audit_draft` to flag buried ledes, implementation minutiae, and passive hedging.
3. **Rewrite for leadership:**
   - Call MCP tool `transform_text` with `lensId: "stakeholder-update"` (or `lensId: "executive-summary-consulting"` for formal C-suite briefs, or `lensId: "tldr"` for a 3-bullet executive header).
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` against the source numbers, dates, RAG status, and decision deadlines so optimism never masks a slip or alters a KPI.

## Zero-Dependency `curl` Fallback

```bash
# Free smart lens recommendation for your update
curl -fsSL -X POST https://api.zeroshot.now/suggest-lenses \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw weekly status notes>","appContext":"email","count":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw weekly status notes>","lensId":"stakeholder-update"}'
```

## Guardrails

- Put status and decisions needed at the very top — never bury a Red/Yellow risk at the bottom.
- Keep every dollar figure, percentage, date, and owner exact.

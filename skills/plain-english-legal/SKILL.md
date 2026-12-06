---
name: plain-english-legal
description: Translate dense contracts, Terms of Service, privacy clauses, DPAs, or compliance notices into clear, plain English using Zero Shot's plainenglish and clarifier lenses while verifying every obligation, deadline, liability cap, and exception remains intact.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: plainenglish
---

# Plain-English Legal

Untangle dense legalese in contracts, SaaS terms, privacy policies, NDAs, and compliance notices into clear, everyday English — while preserving every binding condition, notice period, cap, and exception.

## When to Use This Skill

- Explaining a Terms of Service update, privacy policy section, or MSA clause to users or teammates.
- Summarizing an NDA, vendor agreement, or Data Processing Addendum (DPA) into clear business obligations.
- Rewriting legal-adjacent customer notices so non-lawyers actually understand what they are agreeing to.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Preserve every operative term:**
   - Identify every party name, defined term, notice period (e.g., "30 calendar days"), dollar cap, jurisdiction, renewal trigger, termination right, and carve-out ("except as provided in Section 4.2").
2. **Audit complexity (free):**
   - Call MCP tool `audit_draft` to flag nested double-negatives, archaic phrasing ("hereinafter", "notwithstanding the foregoing"), and overloaded sentences.
3. **Translate with `plainenglish` (or `clarifier`):**
   - Call MCP tool `transform_text` with `lensId: "plainenglish"` to strip jargon while keeping full precision, or `lensId: "clarifier"` when disambiguating dense obligations.
   - Optionally produce a top-of-page 3-bullet summary with `lensId: "tldr"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` comparing the source clause against the plain-English version to confirm NO exception, deadline, cap, party obligation, or section cross-reference was weakened or dropped.

## Zero-Dependency `curl` Fallback

```bash
# Search plain-language & legal clarity lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"plain english strip legal jargon keep clarity","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<legal clause text>","lensId":"plainenglish"}'
```

## Guardrails

- Always note clearly when summarizing binding agreements that a plain-English summary is for clarity and does not constitute legal advice or replace counsel review.
- Never omit carve-outs, survival clauses, notice deadlines, or liability limits for the sake of brevity.

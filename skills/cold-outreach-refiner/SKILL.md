---
name: cold-outreach-refiner
description: Strip salesy fluff and AI clichés from cold emails or founder outreach drafts and turn them into concise, high-reply messages using Zero Shot's cold-outreach and coldemail lenses while preserving real proof points and links.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: cold-outreach
---

# Cold Outreach Refiner

Turn wordy, generic, or overly pushy cold emails and DMs into brief, respectful, concrete messages that earn replies from busy founders, buyers, and partners.

## When to Use This Skill

- Polishing a cold email, warm intro forwardable blurb, or partnership pitch.
- Eliminating AI outreach clichés ("I hope this email finds you well", "synergies", "quick 15-minute chat to pick your brain").
- Tightening a pitch down to 3–5 crisp sentences with one low-friction call to action.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Pin down real specifics:**
   - Keep only genuine personalization, verifiable proof points/metrics, exact URLs, and one clear ask.
2. **Audit for sales slop (free):**
   - Call MCP tool `audit_draft` to catch spammy openers, empty flattery, buzzwords, and weak or multi-headed CTAs.
3. **Refine with `cold-outreach` or `coldemail`:**
   - Call MCP tool `transform_text` with `lensId: "cold-outreach"` (for B2B/sales outreach) or `lensId: "coldemail"` (for ultra-short founder/peer outreach).
   - If the draft is still over 100 words, run a follow-up pass with `lensId: "concise"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` so every customer name, product claim, metric, and link stays 100% truthful and unexaggerated.

## Zero-Dependency `curl` Fallback

```bash
# Search outreach lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"short cold email to a busy founder","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<your draft outreach>","lensId":"cold-outreach"}'
```

## Guardrails

- Never fabricate case studies, mutual connections, or fake urgency.
- Respect the recipient's time: keep subject lines plain and body copy concise with a single clear ask.

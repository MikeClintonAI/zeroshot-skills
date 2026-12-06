---
name: linkedin-hook
description: Turn rough technical insights, build logs, or founder lessons into sharp, scroll-stopping LinkedIn openings and posts without cringe hustle-bro clichés using Zero Shot's audit_draft, linkedin-article, and concise lenses with fact verification.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: linkedin-article
---

# LinkedIn Hook

Sharpen rough engineering stories, product launch notes, or founder takeaways into authentic, high-retention LinkedIn posts with strong 2-line hooks — zero cringe engagement bait, zero AI clichés.

## When to Use This Skill

- Turning a shipping milestone, bug postmortem lesson, or benchmark result into a LinkedIn post.
- Replacing weak, buried openings with a concrete first 2 lines that earn the "see more" click.
- De-slopping a draft that sounds like generic LinkedIn hustle copy.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Find the sharpest real insight:**
   - Extract the concrete story, surprising number, trade-off, or before/after lesson from the user's notes.
2. **Audit for LinkedIn slop (free):**
   - Call MCP tool `audit_draft` to strip cliché openings ("Excited to announce...", "Hot take:", "Agree? 👇"), emoji overload, and hollow filler.
3. **Draft & tighten:**
   - Call MCP tool `transform_text` with `lensId: "linkedin-article"` for structured authority posts, or `lensId: "concise"` / `lensId: "plainenglish"` for punchy, conversational builder posts.
   - Craft 2–3 alternative 2-line opening hooks so the author can pick the sharpest angle.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` so real metrics, timelines, customer outcomes, and technical details are never exaggerated for clicks.

## Zero-Dependency `curl` Fallback

```bash
# Search social & LinkedIn lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"authentic linkedin post authority hook","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<rough post notes>","lensId":"linkedin-article"}'
```

## Guardrails

- Lead with a concrete fact, trade-off, or story — never fake humility or generic platitudes.
- Keep formatting scannable without turning every 4-word phrase into a separate paragraph.

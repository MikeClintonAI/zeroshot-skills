---
name: incident-comms
description: Draft calm, accurate status-page updates, customer outage advisories, and internal incident alerts using Zero Shot's incident-comms lens with strict fidelity verification so timestamps, affected regions, workarounds, and next-update times never drift.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: incident-comms
---

# Incident Comms

Turn urgent war-room engineering updates into clear, composed, trustworthy incident communications for customers, status pages, support teams, and internal stakeholders.

## When to Use This Skill

- Posting Investigating, Identified, Monitoring, or Resolved updates to a status page.
- Translating raw engineering triage notes into customer-safe outage communications.
- Sending internal incident advisories to support, sales, and leadership during an active SEV.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Lock down confirmed facts only:**
   - What is affected (specific services, regions, or user flows) vs. what is unaffected.
   - Start timestamp (UTC), current mitigation status, verified workaround (if any), and exact time of the next scheduled update.
   - Strip speculative root causes and internal-only hostnames or stack traces unless writing an internal-only engineering alert.
2. **Audit for panic, jargon, or overpromising (free):**
   - Call MCP tool `audit_draft` to flag vague timelines ("resolved shortly"), defensive excuses, or internal acronyms customers won't recognize.
3. **Transform with `incident-comms`:**
   - Call MCP tool `transform_text` with `lensId: "incident-comms"`.
   - For ultra-short status-page banners, optionally follow with `lensId: "plainenglish"` or `lensId: "concise"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` comparing confirmed facts against the outbound update to ensure zero hallucinated ETAs, preserved UTC timestamps, and accurate scope.

## Zero-Dependency `curl` Fallback

```bash
# Discover crisis & incident communication lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"calm customer outage status page update","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<confirmed incident facts>","lensId":"incident-comms"}'
```

## Guardrails

- Never promise a fix ETA unless engineering has explicitly committed to it.
- State clearly when the next update will be posted, even if nothing new has changed.

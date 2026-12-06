---
name: diplomatic-code-review
description: Rewrite blunt, frustrated, or overly terse code review comments into calm, constructive, actionable feedback using Zero Shot's diplomat and code-reviewer lenses while keeping every technical blocker and security concern unmistakable.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: diplomat
---

# Diplomatic Code Review

De-escalate sharp or hurried code review comments into direct, respectful, high-signal feedback that protects team trust without watering down real bugs, security risks, or architectural blockers.

## When to Use This Skill

- Reviewing a PR when the first draft of your comment sounds curt, sarcastic, or personal.
- Requesting significant changes or blocking a merge close to a release deadline.
- Turning raw static-analysis or security findings into constructive guidance for a teammate.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Isolate technical requirements:**
   - Separate **blocking defects** (correctness, security, data loss, broken contracts) from **non-blocking suggestions** (naming, style, nits).
   - Keep exact line references, symbol names, failure modes, and proposed fixes.
2. **Audit tone friction (free):**
   - Call MCP tool `audit_draft` on the draft comment to flag blaming language ("you forgot", "this makes no sense") or vague criticism.
3. **Rewrite with `diplomat` or `code-reviewer`:**
   - Call MCP tool `transform_text` with `lensId: "diplomat"` to soften interpersonal friction while remaining firm.
   - For structured multi-issue PR reviews with concrete remediation steps, use `lensId: "code-reviewer"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` comparing the raw technical points against the rewrite so politeness never turns a hard blocker into an optional suggestion.
5. **Present cleanly:**
   - Label severity explicitly (e.g., `Blocker:`, `Suggestion:`, `Nit:`) and include a concrete fix or question where helpful.

## Zero-Dependency `curl` Fallback

```bash
# Search related review and communication lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"diplomatic constructive code review feedback","limit":5}'

# Transform via x402 REST endpoint ($0 charged on fidelity rejection)
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"This query is an N+1 disaster and will OOM prod, rewrite it with a join.","lensId":"diplomat"}'
```

## Guardrails

- Critique the code and failure mode, never the author.
- Preserve every concrete bug, edge case, and merge requirement verbatim in meaning.

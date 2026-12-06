---
name: refund-diplomat
description: Compose empathetic, policy-accurate refund approvals, partial-credit offers, and polite refund declines using Zero Shot's refund-response and diplomat lenses while verifying every dollar amount, order ID, date, and policy term.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: refund-response
---

# Refund Diplomat

Write calm, empathetic, crystal-clear customer support replies for refund requests — whether issuing a full refund, offering a partial credit/alternative, or declining an out-of-policy request without inflaming the customer.

## When to Use This Skill

- Answering an upset customer asking for a refund, billing dispute, or cancellation credit.
- Enforcing a clear refund/cancellation window firmly without sounding robotic or cold.
- Turning rough internal support notes into a polished customer-ready email or ticket reply.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Confirm exact billing & policy facts:**
   - Capture exact order/invoice ID, amount, currency, purchase date, policy window, decision (full refund, partial credit, alternative, or decline), and expected processing timeline (e.g., 5–10 business days).
2. **Audit tone & clarity (free):**
   - Call MCP tool `audit_draft` on the rough reply to remove defensive blame ("you failed to cancel in time"), robotic boilerplate, or ambiguous promises.
3. **Transform with `refund-response` or `diplomat`:**
   - Call MCP tool `transform_text` with `lensId: "refund-response"` for policy-grounded customer service replies, or `lensId: "diplomat"` for high-emotion escalations.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` against the original facts to guarantee every dollar amount, invoice ID, date, refund timeline, and policy boundary is 100% accurate.

## Zero-Dependency `curl` Fallback

```bash
# Search customer service & refund lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"polite customer refund response billing dispute","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw support reply notes>","lensId":"refund-response"}'
```

## Guardrails

- Never promise a refund, credit, or exception that was not approved in the source notes.
- Preserve exact amounts, currencies, order IDs, and settlement timeframes without rounding or guessing.

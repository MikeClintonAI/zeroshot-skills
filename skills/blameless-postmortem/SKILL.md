---
name: blameless-postmortem
description: Convert raw incident timelines, Slack war-room logs, and root-cause notes into a structured, blameless postmortem using Zero Shot's incident-report and diplomat lenses while verifying every timestamp, metric, and follow-up owner.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: incident-report
---

# Blameless Postmortem

Turn messy outage logs, pager alerts, and Slack war-room threads into a rigorous, blameless post-incident review focused on systemic causes, verified timelines, and concrete preventive action items.

## When to Use This Skill

- Writing a post-incident review (PIR) or SEV-1/SEV-2 postmortem after production recovery.
- Removing finger-pointing or hindsight bias from an initial engineering debrief.
- Structuring raw incident timestamps and metrics into an executive- and team-readable document.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Gather verified facts:**
   - Compile exact UTC timestamps (detection, mitigation, resolution), customer impact scope, error rates/duration, contributing factors, what went well, and owned remediation items with target dates.
2. **Audit for blame & gaps (free):**
   - Call MCP tool `audit_draft` on the raw notes to catch accusatory phrasing ("operator error", "someone failed to check") and ambiguous root-cause claims.
3. **Structure with `incident-report`:**
   - Call MCP tool `transform_text` with `lensId: "incident-report"` to produce a clean post-incident structure (Summary, Customer Impact, Timeline, Root Cause & Contributing Factors, Action Items).
   - If any section still reads defensively or finger-points, run that paragraph through `lensId: "diplomat"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` against the raw incident record to guarantee every timestamp, duration, percentage, service name, ticket ID, and owner matches 100%.

## Zero-Dependency `curl` Fallback

```bash
# Discover incident & post-mortem lenses (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"blameless incident postmortem timeline action items","limit":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw incident notes>","lensId":"incident-report"}'
```

## Guardrails

- Frame failures around missing guardrails, unclear runbooks, alerting gaps, or system design — never individual negligence.
- Never alter UTC timestamps, outage durations, SLA impact numbers, or action-item owners.

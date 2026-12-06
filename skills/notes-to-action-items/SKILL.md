---
name: notes-to-action-items
description: Convert messy meeting transcripts, voice-note dumps, or Slack threads into clean, owned action items, decisions, and open questions using Zero Shot's actionitems and tldr lenses with strict owner and deadline fidelity checks.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: actionitems
---

# Notes to Action Items

Turn sprawling meeting transcripts, rough scratchpad notes, or long Slack discussions into a crisp execution list with explicit owners, due dates, decisions made, and unresolved questions.

## When to Use This Skill

- Cleaning up raw Zoom/Meet/Granola transcripts right after a call.
- Turning a 40-message Slack thread into clear next steps and owners.
- Extracting concrete deliverables from brainstorming or customer discovery notes.

## Setup (Zero Install)

```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

## Workflow

1. **Parse raw notes carefully:**
   - Distinguish **confirmed decisions**, **committed action items** (task + owner + due date if stated), and **open questions / parking lot**.
   - Never guess an owner or deadline that was not actually assigned — explicitly mark `Owner: TBD` or `Due: TBD`.
2. **Audit signal vs. noise (free):**
   - Call MCP tool `audit_draft` (or `suggest_lenses`) on raw notes to strip conversational filler and tangents.
3. **Extract with `actionitems`:**
   - Call MCP tool `transform_text` with `lensId: "actionitems"`.
   - For a compact top summary above the task list, pair with `lensId: "tldr"` or `lensId: "bulletpoints"`.
4. **Verify fidelity (free):**
   - Call MCP tool `verify_fidelity` against the raw transcript/notes so every person's name, date, commitment, metric, and URL matches what was actually said.

## Zero-Dependency `curl` Fallback

```bash
# Free lens suggestion for meeting notes
curl -fsSL -X POST https://api.zeroshot.now/suggest-lenses \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw meeting notes>","appContext":"slack","count":5}'

# Transform via x402 REST endpoint
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"<raw meeting notes>","lensId":"actionitems"}'
```

## Guardrails

- Never fabricate due dates or assign tasks to people who didn't agree to own them.
- Keep action items verb-first and concrete ("Send Q4 pricing sheet to Alex by Thu" rather than "Pricing follow-up").

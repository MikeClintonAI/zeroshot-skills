---
name: promptcraft-preflight
description: Run a structured prompt-engineering pre-flight check on rough or complex AI prompts before execution using Zero Shot's free optimize_prompt tool and promptcraft lens to eliminate ambiguity, add explicit constraints and output schemas, and cut wasted token retries.
license: MIT
metadata:
  author: Zero Shot
  version: "1.0.0"
  homepage: https://zeroshot.now
  mcp_endpoint: https://api.zeroshot.now/mcp
  primary_lens: promptcraft
  flagship: "true"
---

# Promptcraft Pre-Flight

Stop burning frontier-model tokens on vague first-draft prompts. Run a fast, structured pre-flight pass that audits your rough prompt for missing constraints, ambiguous success criteria, and underspecified output formats — then rewrites it into a crisp, deterministic prompt before you execute it.

## When to Use This Skill

- Before launching an expensive multi-step coding, research, or subagent task.
- When turning a 1-sentence human ask into a reusable system prompt, skill, or evaluation prompt.
- Whenever a prompt produced vague, off-format, or hallucinated output and needs structural tightening rather than ad-hoc tweaks.
- When building agent workflows or batch LLM pipelines where prompt precision directly cuts token spend and retries.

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

1. **Inventory the raw prompt:**
   - Capture the user's original prompt verbatim along with any implicit context (target model/tool, codebase paths, audience, schemas, or hard "do not" boundaries).
2. **Run free pre-flight diagnostics (`optimize_prompt` + `audit_draft`):**
   - Call MCP tool `optimize_prompt` (free) to analyze the raw prompt for:
     - Missing role, scope, or stopping criteria
     - Ambiguous verbs ("improve", "clean up", "analyze") without measurable checks
     - Missing output format/schema or length bounds
     - Unstated edge-case handling or refusal/fallback rules
     - Contradictory instructions or redundant filler
   - Optionally call `audit_draft` (free) to strip noisy fluff from long prompt blocks.
3. **Rewrite with the `promptcraft` lens:**
   - Call MCP tool `transform_text` with `lensId: "promptcraft"` to produce a clean, structured prompt covering:
     1. **Objective & Role** (1–2 crisp sentences)
     2. **Inputs & Context** (exact variables, files, or data)
     3. **Hard Constraints & Guardrails** (what must and must not happen)
     4. **Step-by-Step Procedure / Edge Cases** (what to do when inputs are missing or ambiguous)
     5. **Exact Output Format** (Markdown structure, JSON schema, or diff rules)
4. **Verify zero requirement drift (free):**
   - Call MCP tool `verify_fidelity` comparing the original prompt against the upgraded prompt to confirm every file path, schema field, domain term, threshold, and negative constraint survived intact.
5. **Present before executing:**
   - Output the upgraded prompt in a clean fenced block plus a 2–4 bullet summary of what pre-flight tightened.
   - Wait for confirmation before running expensive downstream actions unless the user explicitly asked to optimize-and-run in one turn.

## Zero-Dependency `curl` Fallback

```bash
# Confirm promptcraft lens availability (free)
curl -fsSL -X POST https://api.zeroshot.now/search-lenses \
  -H "Content-Type: application/json" \
  -d '{"query":"rewrite sloppy AI prompt into structured prompt engineering","limit":3}'

# Rewrite prompt via x402 REST endpoint ($0 charged on fidelity rejection)
curl -fsSL -X POST https://api.zeroshot.now/v1/agent/transform \
  -H "Content-Type: application/json" \
  -d '{"text":"check my api code for security bugs and fix them nicely","lensId":"promptcraft"}'
```

## Guardrails

- Never invent business rules, API keys, or acceptance criteria the user did not specify — instead flag genuinely underspecified choices as brief clarifying questions.
- Keep upgraded prompts concise and high-signal; do not bloat a 2-line task into a 2-page rubric.
- Preserve exact variable placeholders (`{{input}}`, `$ARGUMENTS`, file paths, JSON keys) verbatim.

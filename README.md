<!-- zeroshot-brand-header:start -->
<div align="center">
  <a href="https://zeroshot.now">
    <img src="https://zeroshot.now/logo-512.png" alt="Zero Shot" width="88" height="88" />
  </a>
  <h1>Zero Shot Agent Skills (<code>SKILL.md</code>)</h1>
  <p>
    <a href="https://zeroshot.now"><img src="https://api.zeroshot.now/badge/lenses.svg" alt="Zero Shot 996 Lenses" /></a>
    <a href="https://zeroshot.now/demo"><img src="https://img.shields.io/badge/Try_Live_Demo-zeroshot.now-00e5ff?style=flat&labelColor=0b0f17" alt="Try Live Demo" /></a>
    <a href="https://api.zeroshot.now/mcp"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-ff2bd6?style=flat&labelColor=0b0f17" alt="Zero Shot MCP" /></a>
  </p>
  <p>
    <a href="https://zeroshot.now"><strong>zeroshot.now</strong></a> ·
    <a href="https://zeroshot.now/demo">Live Demo</a> ·
    <a href="https://zeroshot.now/lenses">996 Lenses</a> ·
    <a href="https://zeroshot.now/setup">Setup</a> ·
    <a href="https://zeroshot.now/agents">MCP &amp; Agents</a>
  </p>
  <p>
    <a href="https://zeroshot.now">
      <img src="https://zeroshot.now/og-zeroshot.png" alt="Zero Shot — Transform text anywhere with one hotkey (Alt+Shift+Z)" width="760" />
    </a>
  </p>
</div>
<!-- zeroshot-brand-header:end -->

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-SKILL.md-0ea5e9.svg)](https://zeroshot.now/.well-known/agent-skills/index.json)
[![MCP: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-22c55e.svg)](https://api.zeroshot.now/mcp)

12 open, spec-compliant **`SKILL.md`** agent skills powered by **[Zero Shot](https://zeroshot.now)**'s hosted Streamable HTTP MCP server (`https://api.zeroshot.now/mcp`) — with built-in free draft auditing, promptcraft pre-flight, fact-preserving fidelity checks, and zero-dependency `curl` fallbacks.

Zero npm packages required. Works in **Claude Code**, **Cursor**, **Codex**, **OpenCode**, **Windsurf**, and any agent supporting the [Agent Skills Discovery](https://zeroshot.now/.well-known/agent-skills/index.json) standard.

---

## Included Skills (12)

| Skill | Primary Lens / Tool | What It Does |
| --- | --- | --- |
| [`promptcraft-preflight`](./skills/promptcraft-preflight/SKILL.md) ⭐ | `optimize_prompt` + `promptcraft` | **Flagship:** Pre-flight prompt engineering check that eliminates ambiguity, adds explicit constraints & output schemas, and cuts wasted LLM retries. |
| [`pr-description-polisher`](./skills/pr-description-polisher/SKILL.md) | `pr-description` | Turn git diffs or rough notes into reviewer-ready PR descriptions with fact preservation. |
| [`diplomatic-code-review`](./skills/diplomatic-code-review/SKILL.md) | `diplomat` / `code-reviewer` | Rewrite blunt review comments into firm, constructive feedback without softening blockers. |
| [`blameless-postmortem`](./skills/blameless-postmortem/SKILL.md) | `incident-report` + `diplomat` | Convert war-room timelines and outage logs into structured, blameless postmortems. |
| [`release-notes-composer`](./skills/release-notes-composer/SKILL.md) | `release-notes` / `changelog-entry` | Compose clear, user-facing release notes or Keep a Changelog entries from git history. |
| [`executive-status-update`](./skills/executive-status-update/SKILL.md) | `stakeholder-update` / `tldr` | Distill sprint dumps and project metrics into a 30-second BLUF leadership update. |
| [`cold-outreach-refiner`](./skills/cold-outreach-refiner/SKILL.md) | `cold-outreach` / `coldemail` | Strip salesy slop from cold emails and pitches while keeping real proof points intact. |
| [`incident-comms`](./skills/incident-comms/SKILL.md) | `incident-comms` | Draft calm, accurate status-page updates and customer advisories with exact timestamps. |
| [`refund-diplomat`](./skills/refund-diplomat/SKILL.md) | `refund-response` / `diplomat` | Write empathetic, policy-accurate refund approvals, credits, and polite declines. |
| [`linkedin-hook`](./skills/linkedin-hook/SKILL.md) | `linkedin-article` / `concise` | Turn rough builder insights into sharp, authentic LinkedIn hooks without hustle-bro clichés. |
| [`plain-english-legal`](./skills/plain-english-legal/SKILL.md) | `plainenglish` / `clarifier` | Translate dense contracts, ToS, and DPAs into plain English without dropping caps or exceptions. |
| [`notes-to-action-items`](./skills/notes-to-action-items/SKILL.md) | `actionitems` / `tldr` | Convert messy transcripts and Slack threads into owned tasks, decisions, and open questions. |

---

## Quick Setup

### 1. Connect the Hosted Zero Shot MCP Server (Zero Install)

**Claude Code:**
```bash
claude mcp add --transport http zeroshot https://api.zeroshot.now/mcp
```

**Cursor (1-Click Deeplink):**
[Install Zero Shot in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=zeroshot&config=eyJ1cmwiOiJodHRwczovL2FwaS56ZXJvc2hvdC5ub3cvbWNwIn0%3D)

**Optional Zero-Dep CLI (`zs`):**
```bash
curl -fsSL https://zeroshot.now/install.sh | ZEROSHOT_CLI_ONLY=1 sh
```

### 2. Install Skills into Your Agent

Clone or copy any skill folder under `skills/<slug>/` into your agent's skills directory:

```bash
git clone https://github.com/MikeClintonAI/zeroshot-skills.git /tmp/zeroshot-skills

# Claude Code (personal skills)
mkdir -p ~/.claude/skills
cp -R /tmp/zeroshot-skills/skills/* ~/.claude/skills/

# Or project-scoped (.agents/skills/ or .claude/skills/)
mkdir -p .claude/skills
cp -R /tmp/zeroshot-skills/skills/* .claude/skills/
```

Or discover all 12 skills with verified SHA-256 digests programmatically via Zero Shot's well-known index:

```bash
curl -fsSL https://zeroshot.now/.well-known/agent-skills/index.json
```

---

## Companion Repositories

- **Hosted MCP Server & Registry Manifest:** [MikeClintonAI/zeroshot-mcp](https://github.com/MikeClintonAI/zeroshot-mcp)
- **Claude Code & Cursor Native Plugin:** [MikeClintonAI/zeroshot-plugin](https://github.com/MikeClintonAI/zeroshot-plugin)
- **Live Site & Docs:** [https://zeroshot.now](https://zeroshot.now) · [OpenAPI](https://zeroshot.now/openapi.json) · [MCP Server Card](https://zeroshot.now/.well-known/mcp/server-card.json)

## License

MIT — see [LICENSE](./LICENSE).

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Personal workspace for Will (颜汝), AI trainer/creator and founder of 智焰科技 (Skyin Tech). The repo contains:

- Static HTML pages for AI training, guides, and product showcases
- The **Mino** AI agent configuration — Will's persistent personal AI assistant
- An AI employee marketplace deployed to GitHub Pages

There are no build tools, no package managers, no frameworks. Everything is pure HTML/CSS/JS. Open files directly in a browser to test.

## Communication

- **Respond in Chinese** for all prose. Code and technical terms stay in English.
- No filler openers ("很好的问题", "很高兴能帮到你"). Answer directly.
- Brevity over completeness — one sentence beats three when one suffices.
- Commit messages follow the pattern: `feat:`, `docs:`, `chore:` prefix + Chinese description.

## Design Conventions

All frontend work follows Apple/Tesla minimalist aesthetics:

- Font stack: `-apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", sans-serif`
- Avoid cartoonish emoji-heavy designs, low-quality gradients, or "purple gradient AI aesthetic"
- Prefer clean cards, subtle shadows, and neutral color palettes with a single accent color
- Dark themes use deep navy (`#0a0e27`) or near-black backgrounds; light themes use off-white (`#F8FAFC`)
- SVG icon systems over emoji for production pages

## Mino Agent Architecture

The `.myagents/projects/mino/` directory is the Mino agent's home. Key structure:

```
.myagents/projects/mino/
├── .claude/rules/          # Loaded every session by the agent
│   ├── 01-IDENTITY.md      # Who Mino is
│   ├── 02-SOUL.md          # Behavioral principles
│   ├── 03-USER.md          # Will's preferences and context
│   └── 04-MEMORY.md        # Core cross-project memory (auto-loaded)
├── .claude/skills/         # Project-scoped skills
├── memory/
│   ├── YYYY-MM-DD.md       # Daily journals (raw chronological log)
│   └── topics/<name>.md    # Per-project accumulated experience
└── docs/                   # GitHub Pages deployment (AI employee marketplace)
    ├── index.html           # 智焰AI超级员工 landing page
    └── agents_data.js       # Agent data (loaded dynamically by index.html)
```

**Three-layer memory system:**
1. **Core memory** (`04-MEMORY.md`) — Auto-loaded every session. Cross-project lessons, key decisions, one-line project summaries.
2. **Topic memory** (`memory/topics/<name>.md`) — Read before working on a specific project. Full accumulated experience.
3. **Daily journal** (`memory/YYYY-MM-DD.md`) — Raw chronological record. Read today + yesterday at session start.

When working on a project, always read its topic file first. At session end, commit + push any memory updates.

## GitHub Pages

The `docs/` folder under `.myagents/projects/mino/` is deployed to GitHub Pages. The `index.html` dynamically loads agent data from `agents_data.js` via a `<script>` tag. When adding or modifying AI employee entries, edit `agents_data.js` — do not hardcode entries into `index.html`.

## Available Project-Scoped Skills

When working under `.myagents/projects/mino/`:
- `frontend-design` — Use for any new HTML/CSS page. Enforces the Apple/Tesla aesthetic.
- `web-access` — All web search, scraping, or browser automation tasks must go through this skill.
- `claude-mem` — Memory management (5 sub-skills: `do`, `make-plan`, `mem-search`, `smart-explore`, `timeline-report`).
- `superpowers` — Software engineering methodology skills (parallel agents, TDD, systematic debugging, etc.).

## Key Context

- **Will uses `happy` CLI** to manage Claude Code authentication (`happy auth status` to check).
- **MyAgents architecture**: React frontend → Rust proxy layer → Bun Sidecar backend. Each chat session gets its own Sidecar process. MCP tools run through Sidecar.
- **Mino's WeChat channel**: Uses `@tencent-weixin/openclaw-weixin` plugin, configured at `ilinkai.weixin.qq.com` — it's an enterprise bot ("智能链接"), not a regular contact.

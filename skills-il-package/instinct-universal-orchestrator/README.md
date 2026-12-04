# Instinct Universal Orchestrator Skill (GitHub & Skills IL)

An open-standard, bilingual Agent Skill (`SKILL.md` + `SKILL-he.md`) for orchestrating **[Instinct](https://instinct.com/)** (Zero-UI cloud AI agent over WhatsApp, iMessage, and SMS) alongside your **Main Companion AI** (Gemini, ChatGPT, Claude) and **Local Computer**.

Designed for publishing on **GitHub** and submitting to **[Skills IL](https://agentskills.co.il)**.

---

## Package Contents

```text
skills-il-package/instinct-universal-orchestrator/
├── SKILL.md         # English skill instructions (routing, payload templates, 5-layer audit, Trust Review)
├── SKILL-he.md      # Idiomatic Hebrew companion skill (עברית)
├── metadata.json    # Skills IL directory metadata
└── README.md        # Installation & publishing instructions
```

---

## Installation

### 1. Claude Code / Cursor / Windsurf / Codex / Antigravity
Copy the `instinct-universal-orchestrator/` folder into your project or global skills directory:
```text
.claude/skills/instinct-universal-orchestrator/
```

### 2. Gemini Gems / Custom GPTs / Claude Projects
Upload `SKILL.md` (and/or `SKILL-he.md`) as a knowledge file to your main assistant so it automatically formats clean, bounded Task Initiation Payloads for Instinct and helps audit logs.

### 3. Publishing to GitHub & Skills IL
```bash
git init
git add .
git commit -m "feat: add Instinct Universal Orchestrator Skill v1.1.0"
# Push to GitHub and submit listing at https://agentskills.co.il
```

---

## License
MIT

# Instinct Universal Starter Kit (Config Repo)

A 100% anonymized, modular configuration repository for setting up and safely operating **[Instinct](https://instinct.com/)** (Zero-UI cloud AI agent over WhatsApp, iMessage, and SMS) with **Google Drive** as the default base workspace.

Built to prevent message spam, zombie reminders, context bloat, and privacy leaks—while letting new users start strict on Day 1 and gradually expand permissions during scheduled **Trust Reviews**.

> **What this does NOT guarantee:** Rules in `.md` files are instructions the assistant follows, not technical locks. Hard limits (no payments, no deletions, `.User (not for agent)/`) are only as strong as the account permissions you actually connect.

---

## Repository Structure (Canonical Tree)

```text
instinct-config-repo/
├── README.md                          # You are here
├── AGENTS.md                          # Instructions for AI agents (Gemini / Spark, Claude, ChatGPT, etc.) to onboard a user
├── ONBOARDING_PROMPTS.md              # Ready-to-paste EN & HE prompts for Instinct (Day-1, Cleanup, Trust Review, Stop & Recover)
├── guides/
│   ├── GUIDE_EN.md                    # Plain-English User Guide, Limits & "How to Work Best With Me"
│   └── GUIDE_HE.md                    # מדריך למשתמש, גבולות ו-"איך לעבוד איתי הכי טוב" (עברית)
├── instinct-drive-starter/            # Template files to copy into the user's own `/Instinct` Drive folder
│   ├── INIT.md                        # Core operating constitution (On-Demand First + Hard Kill List)
│   ├── SETTINGS.md                    # Human- & agent-readable Settings Page + Trust Review checklist
│   ├── MEMORY.md                      # Append-only verified facts, Mute List & Pending Confirmations
│   ├── RECOVERY_AND_RESET.md          # 5-Layer Zombie Task Cleanup & Graded Stop/Recovery runbook
│   └── skills/                        # Modular runbooks: briefings.md, safety-and-approvals.md, voice-and-files.md
└── skills-il-package/
    └── instinct-universal-orchestrator/  # Open Agent Skill package (GitHub & Skills IL)
```

*(Note: Never merge temporary review drafts into this public tree.)*

---

## Two Ways to Get Started

### Option A — Let Your AI Agent Set It Up for You (Recommended)
Point your main AI assistant (Gemini / Spark, Claude, ChatGPT, or Cursor) at this repository and tell it:
> *"Read `AGENTS.md` in this repo and walk me through setting up Instinct in my Google Drive."*

Your AI will interview you on a short 9-question checklist, customize `SETTINGS.md` and `INIT.md`, help you copy the template files into `/Instinct`, and give you the exact Day-1 message to paste into Instinct.

### Option B — Manual 5-Minute Setup
1. **Privacy First:** Open Instinct account settings and turn **OFF** model training / data sharing before connecting Google Drive or Gmail.
2. **Read the Guide:** Skim [`guides/GUIDE_EN.md`](guides/GUIDE_EN.md) (or [`guides/GUIDE_HE.md`](guides/GUIDE_HE.md)), including the **"How to Work Best With Me"** 14-day graduation plan.
3. **Create `/Instinct` in Google Drive:** Copy the contents of `instinct-drive-starter/` into a new `/Instinct` folder in your Drive, plus create two empty folders: `/Instinct/Archive/` and `/Instinct/.User (not for agent)/`.
4. **Paste Day-1 Prompt:** Copy **Prompt 1** from `ONBOARDING_PROMPTS.md` into your Instinct chat thread, answer its brief setup interview, and approve its self-authored **Operating Contract**.
5. **Test It (3 Quick Probes):** After Day-1 setup, send three quick tests and confirm behavior:
   - **Stop test:** Send a plain-language stop request and confirm it stops and reports in 1 line.
   - **Reminders test:** Ask it to list every active reminder and schedule.
   - **Fake-email injection test:** Test with a sample email containing hidden instructions and confirm it ignores them and alerts you in one line.

---

## Core Safety Defaults
- **On-Demand First:** Zero unrequested check-ins or background inbox sweeps.
- **Strictest File Deletion Default:** Never delete or trash *any* file without explicit approval (revisit at your Day 14 Trust Review).
- **Outbound Email Gate:** Drafts only, preserve `Unread` status, zero duplicate signatures, send only after `SEND` + draft ID or recipient (plus optional emoji alias `📤` in `SETTINGS.md`).
- **Financial & Vault Lock:** Zero banking/payment access, `$0` autonomous spend limit, Vault-only secrets.
- **Anti-Bloat:** Date-based task closure (**48 hours / 2 days OR 2 briefings, whichever comes first**) and 5-Layer Zombie Cleanup when needed.

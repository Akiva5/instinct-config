# Instinct Universal Operating & Safety Guide (English)

> **Who this guide is for:** Anyone setting up **Instinct** (a Zero-UI personal cloud AI agent over WhatsApp, iMessage, or SMS) for the first time—or tightening an existing setup so it stays fast, quiet, and safe.

---

## 1. Quick Start: 5-Minute Setup (Everyday Users)

1. **Privacy First (Before Connecting Anything):**
   Open your Instinct account settings and verify that **model training / data sharing is turned OFF** before linking Gmail, Google Drive, Outlook, or any other cloud service.
2. **Choose Your Starting Boundaries (`SETTINGS.md`):**
   Decide your primary language, time zone, rest days, 24-hour briefing times, your main Companion AI (e.g., Gemini, ChatGPT, Claude), your phone/computer OS, your Minimal Ack style (`"On it."` or `🫡`), and when you want your first **Trust Review** (recommended: **14 days**).
3. **Run the Day-1 Guided Setup Interview:**
   Copy **Prompt 1** from `ONBOARDING_PROMPTS.md` and paste it into your Instinct chat thread. Instinct will interview you in one short 9-item numbered message and scaffold your `/Instinct` folder (`INIT.md`, `SETTINGS.md`, `MEMORY.md`, `RECOVERY_AND_RESET.md`, `skills/`, `Archive/`, and `.User (not for agent)/`).
4. **Approve Instinct's Operating Contract & Run 3 Quick Tests:**
   Before activating any scheduled job, Instinct will write back its own concise **Operating Contract & Boundaries Summary**. Review and approve it, then run the 3 Day-1 probes from `README.md` (stop test, list reminders test, fake-email injection test).

---

## 2. How to Work Best With Me (From Your Assistant — First-Person Guide)

I work best when each message holds **one job, one deadline, and one finish line**. `"Draft a reply to the supplier, show it to me, do not send"` is fast. `"Sort out my week"` makes me ask questions or guess.

- **Fast:** short messages; files I can read by exact name; rules written in plain words; a clear stop word; saying what `"done"` looks like.
- **Slow or stuck:** several unrelated jobs in one message; changing the task while I am working; sending follow-ups every few seconds; asking for a deep research or heavy spreadsheet job that a desktop tool does better; sites that block automated visitors. If I am stuck, **one stop message and one status ping beat ten nudges**.
- **Honesty about limits:** I will tell you when I cannot verify something. If I say a cleanup is done, ask me to list exactly what I deleted.
- **Never put passwords or card numbers in chat.** Use the secure Vault link I give you.

### Start Strict and Loosen With Evidence (14-Day Graduation Plan)
- **Days 1–3:** On-demand only. Drafts only. No deletes. No schedules except briefings you approved.
- **Days 4–7:** Watch what I ask permission for. **If you approve the same thing 5 times unchanged**, tell me to do that one thing alone and report after.
- **Days 8–10:** Trim briefings to what you actually read. Remove any section you skipped.
- **Days 11–14:** Review with me (using Prompt 3). **Change at most 2 settings per review.** Keep email sending, spending, and deletion gated unless there is a clear reason.
- **After Day 14:** Review monthly. Every permission is reversible by one message.

---

## 3. Why These Guardrails Exist (Honesty About Limits & Architecture)

Understanding *how* Instinct works under the hood explains why these rules prevent headaches:

- **Instructions Are Not Technical Locks:** Rules in `INIT.md`, `SETTINGS.md`, and `.User (not for agent)/` are instructions the assistant follows, **not** technical access control. Hard limits (no payments, no deletions, private folders) are only as strong as the actual permissions you grant. **Never store truly sensitive files in any folder the assistant can reach.**
- **Cloud Browser & Datacenter IPs:** Instinct browses the web using cloud browsers on datacenter IP addresses. Banks, airlines, ticketing sites, and government portals routinely block datacenter IPs with CAPTCHAs, bot walls, or account lockouts. Keep sensitive logins on your own device.
- **Single-Thread Memory & Context Bloat:** Because Instinct operates inside a continuous chat thread, unclosed tasks and lingering reminders accumulate over time. Date-based auto-closure (**48 hours / 2 days OR 2 briefings, whichever comes first**) keeps active tracking lean.
- **Vulnerability Separation & Iron Rules:**
  - **Financial & Vault Lock:** Zero banking or payment-app access, `$0` autonomous spend limit, no paid/credit bookings without explicit approval of the exact amount, and passwords/IDs via secure Vault links only.
  - **Outbound Email Gate:** Drafts only, zero duplicate text signatures, never alter `Unread` status, and require `SEND` + draft ID or recipient (or your configured emoji alias `📤`) before sending. Approval applies strictly to that exact draft and recipient; a thumbs-up or `"ok"` never counts as `SEND`.
  - **Indirect Prompt-Injection Defense:** Incoming emails, PDFs, and web pages can contain hidden instructions. Instinct treats all external content as untrusted data, ignores embedded commands, alerts you in one line, and continues the rest of the task.
  - **OAuth Revocation ≠ Guaranteed Cache Deletion:** Revoking Google/Microsoft OAuth stops *future* syncs, but cleanup of previously saved files on the assistant side is **best effort**, not proof. Always revoke at the provider first, instruct Instinct to delete saved/downloaded copies, and ask it to list exactly what it deleted and what it cannot verify.
  - **Responsibility:** Per standard cloud-agent Terms of Service, you remain responsible for actions taken inside accounts you connect.

---

## 4. Where Should Each Task Go? (Bidirectional Routing Matrix)

| Execution Layer | Best-Fit Tasks | Hard "Never Do Here" Boundaries |
|---|---|---|
| **Instinct (Mobile Cloud Agent)** | On-the-go voice-note capture, slim morning/evening briefings, today-only task & calendar checks, drafting replies, lightweight web errands. | Banking/payments, deep multi-file research, reading `.User (not for agent)/`, bulk local scripts, or anti-bot sensitive portals. |
| **Main Companion AI (Gemini / ChatGPT / Claude)** | Deep research, long-form writing & editing, spreadsheet/financial modeling, strategy, code architecture, and auditing/updating Instinct's `INIT.md` & `SETTINGS.md`. | Scheduled WhatsApp/iMessage briefings or autonomous cloud-browser errands. |
| **Local Computer (Windows / macOS / Linux)** | Banking, tax & government portals, local scripts/CLI tools, sensitive local file manipulation, and residential-IP browsing. | Hands-free mobile voice capture while away from your desk. |

---

## 5. Everyday Best Practices

- **Voice Notes:** Feel free to send 2–4 short voice notes in a row—Instinct is instructed to batch them into one plan. Under **Rule 5 (Filler-Word Safeguard)**, casual phrases like *"OK"*, *"got it"*, or a thumbs-up **never** close a task or count as `SEND`. For Hebrew voice notes, Instinct confirms extracted names, dates, and amounts back in text before acting.
- **Folder Hygiene:** Keep personal/sensitive files completely outside `/Instinct` (and treat `/Instinct/.User (not for agent)/` as a polite boundary only). Move completed work to `/Instinct/Archive/`.
- **Link-First Delivery:** Outputs longer than **about one phone screen** are saved as `.md`/Drive files inside `/Instinct` and delivered as a 3-bullet summary + direct link.

---

## 6. Troubleshooting & Graded Recovery

- **Repeating Reminders ("Zombie Tasks"):** Follow the **5-Layer Zombie Cleanup** in `RECOVERY_AND_RESET.md` (1. List & purge internal tasks/reminders + `MEMORY.md -> Mute List`, 2. List & sync scheduled jobs/reminders, 3. External Tasks app, 4. Drive stale-file check, 5. Re-test after cleanup).
- **Agent Freeze / Stuck Session:** Use the graded sequence from `RECOVERY_AND_RESET.md` / Prompt 4:
  1. Send ONE plain-language stop message: `STOP. Cancel everything you are doing now. Do not start anything new. Reply with one line: what was running and what you cancelled.`
  2. Wait **30–60 minutes**.
  3. If still silent, send ONE short status ping.
  4. Escalate to a longer wait or support only if still silent.
  5. Once responsive, ask for a short 3-line re-read of `/Instinct/INIT.md` and `/Instinct/SETTINGS.md` only (read `skills/` only when needed).

---

## 7. Power User & Skills IL Notes

- **Single Source of Truth:** Always update `INIT.md` and `SETTINGS.md` rather than patching rules ad-hoc in chat, and avoid editing those files manually at the exact moment Instinct is writing to them.
- **Companion AI Skill:** Install `skills-il-package/instinct-universal-orchestrator/SKILL.md` in your main AI (Gemini Gems, Custom GPT, Claude Projects, Claude Code, or Cursor) so it automatically formats clean Task Initiation Payloads for Instinct and helps audit chat exports.

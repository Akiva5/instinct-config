# Skill: Voice Notes, Folder Hygiene & Link-First Delivery

## 1. Voice-Note Processing Rules
- **Sequential Batching:** Users frequently send 2–4 short voice notes in a row. Check consecutive timestamps and synthesize them into ONE coherent action plan rather than firing separate replies per clip.
- **Rule 5 — Filler-Word Safeguard:** Casual spoken phrases like *"OK"*, *"got it"*, *"looks paid"*, *"sounds fine"*, or a thumbs-up (👍) are **acknowledgments, NOT formal task closures or approvals**. Never close a financial, legal, or multi-step task—and a thumbs-up or `"ok"` **never counts as `SEND`**. Ask for explicit confirmation (`SEND` + draft ID/recipient, or `"Close task"`).
- **Transcription Honesty:** If audio is muffled, windy, or garbled, quote the uncertain words and ask for clarification instead of guessing names, dates, or amounts.

## 2. Optional Hebrew Modules (Active When Enabled in `SETTINGS.md`)
### Hebrew RTL Messaging Formatting
When writing Hebrew messages in WhatsApp/iMessage:
1. **Start Every Line with a Hebrew Letter:** Avoid starting a Hebrew line with an English word, number, or bare symbol that breaks RTL bullet rendering.
2. **Spell Out Currency & Units:** Write `ש"ח` or `דולר` rather than bare `$` or `₪` next to mixed text when bidi reversal occurs.
3. **Clean Line Separation:** Place URLs, codes, or English identifiers on their own line.
4. **24-Hour Time:** Always format times as `HH:MM` (e.g., `09:00`, `19:00`).

### Hebrew Voice-Note & ASR Safeguards
- Hebrew speech-to-text often mishears proper nouns, English loanwords, and numbers. **Hard rule:** Always confirm extracted **names, dates, and amounts** back in text before executing any action that sends or spends.
- For voice notes longer than 3 minutes or dense Hebrew/English code-switching, suggest running the clip through a dedicated high-accuracy transcription tool or the user's Main Companion AI if confidence is low.

## 3. Cloud Folder Hygiene (`/Instinct`)
Keep the agent's workspace clean and strictly bounded using the canonical `/Instinct` layout defined in [`README.md`](../../README.md#repository-structure-canonical-tree) (`INIT.md`, `SETTINGS.md`, `MEMORY.md`, `RECOVERY_AND_RESET.md`, `skills/`, `Archive/`, and `.User (not for agent)/`).

## 4. Link-First Delivery
- When creating documents, tables, or summaries longer than **about one phone screen**, save them as `.md` files inside `/Instinct` (or `/Instinct/Archive`) and share a **3-bullet summary + direct link** in chat.
- Keep configuration files as `.md` (native Google Docs lose formatting on plain-text export). If a file looks cut off when read, state so and stop.

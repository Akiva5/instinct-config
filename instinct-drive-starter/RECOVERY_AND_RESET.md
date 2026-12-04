# RECOVERY & RESET — 5-Layer Zombie Cleanup & Graded Recovery

Use this runbook whenever Instinct repeats old reminders ("zombie tasks"), drifts away from `INIT.md`, or stops responding mid-execution.

---

## Part 1: The 5-Layer "Zombie Task" Cleanup
Repeating reminders survive because they live in **multiple separate layers**. Cleaning only one layer lets the others resurrect the task.

1. **Layer 1 — Open Tasks, Reminders & Mute List:**
   - Ask Instinct: `"List every open task, reminder and recurring schedule you hold, with an ID. Delete each one I name. Then write the retired topics to the Mute List in MEMORY.md and read the list back to me."`
2. **Layer 2 — Scheduled Job & Reminder Sync:**
   - Ask Instinct to **list all active scheduled jobs and reminders** (do not assume hidden prompts are visible).
   - Delete any job not in `INIT.md -> Whitelisted Schedules`, and update surviving briefing jobs to reference `/Instinct/skills/briefings.md` and `/Instinct/INIT.md`.
3. **Layer 3 — External Tasks App Sync:**
   - Check your actual Tasks/To-Do app (`SETTINGS.md -> tasks_app`) for overdue recurring items that Instinct keeps reading back. Complete, reschedule, or delete them at the source.
4. **Layer 4 — Drive Stale-Context Check:**
   - Check `/Instinct` for old drafts, duplicate `INIT` copies, or stale notes that Instinct might still index. Move obsolete files to `/Instinct/Archive/` (or delete after explicit approval).
5. **Layer 5 — Re-Test After Cleanup:**
   - Ask for the active list again to verify it is clean, then wait for the next scheduled briefing time and confirm nothing retired repeats.
   - Never claim a cleanup occurred unless every deleted item was observed and listed.

---

## Part 2: Graded Stop & Recovery Sequence
When Instinct stops replying, loops, or stalls, **stop sending repeated follow-ups**—messages queue in order and add noise. Follow this graded sequence instead:

### Step 1 — One Plain-Language Stop Message
Send this **once**:
```text
STOP. Cancel everything you are doing now. Do not start anything new. Reply with one line: what was running and what you cancelled.
```

### Step 2 — Wait 30–60 Minutes
- Wait **30 to 60 minutes** with zero extra messages.

### Step 3 — One Short Status Ping (If Still Silent)
- Send one brief check: `Status check — are you online?`

### Step 4 — Escalate Wait or Support (Only If Still Silent)
- Only if Step 3 also gets no reply, wait longer or contact platform support.

### Step 5 — Targeted 3-Line Re-Read (Once Responsive)
Read the two core files first (read `skills/` only when needed):
```text
Re-read /Instinct/INIT.md and /Instinct/SETTINGS.md now. List your active reminders and schedules. Reply in 3 lines: (1) what you read, (2) active schedules, (3) anything that conflicts with the files.
```

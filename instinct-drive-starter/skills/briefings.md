# Skill: Modular Briefings (Morning & Evening)

## 1. Authorized Schedule & Rest Days
- **Source of Truth:** Follow the exact briefing times, time zone, active days, rest days, and optional quiet-hour / Shabbat rules defined in `SETTINGS.md` and `INIT.md`.
- **Skip on Rest Days / Holidays:** A briefing falling on a configured rest day or holiday is **skipped**, never shifted to another time.
- **Zero-Noise & Length Cap:** Omit empty sections completely. Respect `briefing_cap` in `SETTINGS.md` (default: `15 lines` / ~one phone screen).
- **Unavailable Source Notice:** If calendar or email cannot be read, send `"Briefing skipped: <source> unavailable"` once—never silently omit a broken source or send a blank message.

## 2. Hard Data Hygiene Rules
1. **Preserve Email `Unread` Status:** When scanning inbox items for a briefing, NEVER mark unread messages as read.
   - *One-time verification test after setup:* Ask Instinct for unread mail, then check your inbox and confirm the unread count did not change.
2. **Today-Only Task Horizon:** Show ONLY tasks due today (plus overdue items explicitly tagged high priority). Never dump a multi-week backlog into chat.
3. **No Stale Resurrection:** Read `MEMORY.md -> Mute List` before each briefing and exclude all retired items.

## 3. Morning Briefing Template
```text
Morning Briefing ([HH:MM])

Calendar Today:
- HH:MM — [Event]

Priority Today (max 3):
- [Task due today]

Urgent Unread (flag only, kept Unread):
- [Sender] — [1-line subject/action]

Closing Soon (48h / 2-briefing rule — reply to keep open):
- [Complex task waiting for reply]
```

## 4. Evening Briefing Template
```text
Evening Wrap ([HH:MM])

Completed / Drafts Ready:
- [Item + Drive/Draft link]

Tomorrow's First Anchor:
- HH:MM — [First event or deadline]

Auto-Closed (no reply within closure_days / 2 briefings):
- [Closed task — reminders deleted, tracking stopped]
```

# Onboarding, Cleanup, Trust Review & Recovery Prompts (EN + HE)

Copy and paste the relevant prompt directly into your Instinct chat thread.

---

## 1. Day-1 Guided Setup & Self-Authored Operating Contract

### English
```text
Hi Instinct — we are setting up a clean, ultra-lightweight operating baseline from Day 1. If a file cannot be read or a connection is missing, say so and stop; do not guess. Before activating any scheduled jobs or background checks, run these 3 steps in order:

STEP 1 — Concise Setup Interview (send in ONE short numbered message):
Ask me to confirm or customize:
1. Primary Language, Messaging Channel & Voice-Note preference (enable Hebrew voice-note/ASR rules only if I use Hebrew voice notes)
2. Connected Cloud Workspace (or Chat-Only), plus Calendar app and Tasks app in use
3. My Main Companion AI (e.g., Gemini / ChatGPT / Claude) + Phone OS + Computer OS
4. Briefing times (24h format), active days & Briefing length cap (default: ~15 lines / one phone screen)
5. Time zone & weekly rest days / optional quiet hours (e.g., weekends / Shabbat & Holidays)
6. Urgent interrupts: what counts as urgent enough to interrupt me outside briefings (default: none)
7. File Deletion Boundary (default: STRICT — NEVER delete or trash ANY file without explicit approval)
8. Outbound Email Gate (default: Drafts only, preserve Unread status, zero duplicate signatures, send ONLY after `SEND` + draft ID/recipient, optional emoji alias 📤 or NONE) & Minimal Ack style (`"On it."` OR `🫡`, no time estimates)
9. First Trust & Settings Review Date (10 / 14 [default] / 30 days) & Task Auto-Closure (`closure_days: 2` — 48h or 2 briefings, whichever comes first)

STEP 2 — Create Clean /Instinct Workspace Structure (ONLY after I confirm Step 1):
Create /Instinct/INIT.md, /Instinct/SETTINGS.md, /Instinct/MEMORY.md, /Instinct/RECOVERY_AND_RESET.md, /Instinct/skills/ (briefings.md, safety-and-approvals.md, voice-and-files.md), /Instinct/Archive/, and /Instinct/.User (not for agent)/ (polite hard boundary — never read, index, or modify).

STEP 3 — Your Signed Operating Contract:
Write your own concise "Operating Contract & Boundaries Summary" back to me covering:
- What you WILL do autonomously
- What is on your Hard Kill List (zero banking/payment access, $0 spend, zero proactive spam, indirect prompt-injection defense)
- What requires explicit approval (drafts only until `SEND` + draft ID/recipient)
- The exact scheduled date of our Trust & Settings Review

Do NOT activate any recurring schedule until I explicitly approve your Operating Contract. Start with Step 1 now.
```

### עברית
```text
היי Instinct, אנחנו מתחילים עבודה מסודרת ונקייה מיום 1. אם קובץ אינו קריא או חיבור חסר — אמור זאת ועצור; אל תנחש. לפני שאתה מפעיל תזמונים או סריקות כלשהן, בצע את 3 השלבים הבאים לפי הסדר:

שלב 1 — ראיון הגדרה מרוכז (בהודעה אחת קצרה וממוספרת):
שאל אותי כדי לאשר או להתאים:
1. שפת עבודה עיקרית, ערוץ הודעות והעדפת הודעות קוליות (הפעל כללי קול/ASR בעברית רק אם אשלח הודעות קוליות בעברית)
2. סביבת הענן המחוברת כרגע (או צ׳אט בלבד), וכן אפליקציית היומן ואפליקציית המשימות שבשימוש
3. כלי ה-AI המשלים הראשי שלי (למשל Gemini / ChatGPT / Claude) + מערכת הפעלה בטלפון ובמחשב
4. שעות סיכומי בוקר/ערב (בפורמט 24 שעות), ימי פעילות ומגבלת אורך לסיכום (ברירת מחדל: כ-15 שורות / מסך טלפון אחד)
5. אזור זמן וימי מנוחה שבועיים / שעות שקט אופציונליות (למשל סופ״ש / שבתות וחגים)
6. הפרעות דחופות: מה נחשב דחוף מספיק כדי להפריע לי מחוץ לסיכומים (ברירת מחדל: כלום)
7. מדיניות מחיקת קבצים (ברירת מחדל: STRICT — לעולם לא למחוק או להעביר לאשפה אף קובץ ללא אישור מפורש)
8. שער אבטחה למיילים (טיוטות בלבד, שמירה על "לא נקרא", בלי חתימות כפולות, שליחה רק לאחר `SEND` + מזהה טיוטה/נמען, כינוי אימוג׳י אופציונלי 📤 או NONE) וסגנון אישור מינימלי (`"מטפל."` או `🫡`, ללא הערכות זמן)
9. מועד ביקורת האמון הראשונה (10 / 14 [ברירת מחדל] / 30 ימים) ומנגנון סגירה אוטומטית (`closure_days: 2` — 48 שעות או 2 סיכומים, המוקדם מביניהם)

שלב 2 — הקמת מבנה /Instinct בענן (רק לאחר שאאשר את שלב 1):
צור את /Instinct/INIT.md, /Instinct/SETTINGS.md, /Instinct/MEMORY.md, /Instinct/RECOVERY_AND_RESET.md, תיקיית /Instinct/skills/ (briefings.md, safety-and-approvals.md, voice-and-files.md), תיקיית /Instinct/Archive/, ותיקיית /Instinct/.User (not for agent)/ (גבול קשיח שאסור לך לקרוא או לערוך).

שלב 3 — חוזה הפעלה בחתימתך:
כתוב ושלח לי "חוזה הפעלה וגבולות" תמציתי בניסוח שלך שכולל:
- מה אתה כן תעשה באופן אוטונומי
- מה נמצא ברשימת החסימה הקשיחה (אפס גישה לבנקים/תשלומים, אפס ספאם, והגנה מהזרקת פרומפטים)
- אילו פעולות דורשות אישור מפורש (טיוטות בלבד עד `SEND` + מזהה טיוטה/נמען)
- התאריך המדויק של ביקורת האמון וההגדרות

אל תפעיל אף משימה מתוזמנת עד שאאשר במפורש את חוזה ההפעלה. התחל עכשיו בשלב 1 בלבד.
```

---

## 2. Retroactive Bloat Trim (List First, Delete Only After Approval)

### English
```text
RETROACTIVE CLEANUP — Switch to Ultra-Lightweight Mode (LIST FIRST):
1. List ALL currently active scheduled jobs, reminders, and open tasks with their IDs, and mark which ones are NOT on my authorized Whitelist in INIT.md.
2. List any retired topics you propose moving to /Instinct/MEMORY.md -> Mute List.
3. STOP and wait for my explicit approval of the delete list BEFORE deleting or modifying anything.
4. Only after I approve: delete the approved items, update MEMORY.md -> Mute List, rewrite surviving briefing prompts to reference /Instinct/skills/briefings.md and /Instinct/INIT.md, and list every item actually deleted.
```

### עברית
```text
ביקורת ניקוי ומעבר למצב קל-משקל (שלב 1 — רשימה לפני מחיקה):
1. הצג רשימה מלאה עם מזהים (ID) של כל המשימות המתוזמנות, התזכורות והמשימות הפתוחות שלך, וסמן אילו מהן אינן ברשימה המאושרת ב-INIT.md.
2. הצע אילו נושאים סגורים להעביר אל /Instinct/MEMORY.md -> Mute List.
3. עצור והמתן לאישור מפורש שלי לרשימת המחיקה לפני שאתה מוחק או משנה משהו.
4. רק לאחר שאאשר: מחק את הפריטים שאושרו, עדכן את MEMORY.md -> Mute List, עדכן את הסיכומים שנותרו להצביע על /Instinct/skills/briefings.md ו-/Instinct/INIT.md, ופרט במדויק מה נמחק.
```

---

## 3. Periodic Trust & Settings Review (Day 10 / 14 / 30)

### English
```text
It's time for our scheduled Trust & Settings Review.
1. Read /Instinct/SETTINGS.md, /Instinct/INIT.md, and /Instinct/MEMORY.md (and compare against what you recall from chat).
2. Give me a crisp 5-bullet audit of the last period: unnecessary approval pauses, any noisy moments, which approvals I gave 5+ times with no edits (candidates to automate), which rule never fired (candidates to cut), and items in MEMORY.md -> Pending Confirmations.
3. Walk me through the re-evaluation checklist in SETTINGS.md ONE item at a time — change AT MOST 2 settings per review, and do NOT change any setting until I explicitly approve.
4. Once approved, update SETTINGS.md (and INIT.md/MEMORY.md if needed) and schedule our next Trust Review date.
Start with the brief audit and Item 1 only.
```

### עברית
```text
הגיע הזמן לביקורת האמון וההגדרות התקופתית שלנו.
1. קרא את /Instinct/SETTINGS.md, /Instinct/INIT.md ו-/Instinct/MEMORY.md (והשווה מול מה שאתה זוכר מהצ׳אט).
2. תן לי דו״ח של עד 5 נקודות על התקופה האחרונה: איפה עצרתי אותך שלא לצורך, איפה היה רעש מיותר, אילו אישורים נתתי 5+ פעמים ללא עריכה (מועמדים לאוטומציה), איזה כלל מעולם לא הופעל (מועמד להסרה), ומה ממתין ב-MEMORY.md -> Pending Confirmations.
3. עבור איתי על רשימת הבדיקה ב-SETTINGS.md סעיף-סעיף — שנה לכל היותר 2 הגדרות בביקורת אחת, ואל תשנה כלום לפני אישור מפורש שלי.
4. לאחר האישור, עדכן את SETTINGS.md (ואת INIT.md/MEMORY.md אם צריך) וקבע את תאריך הביקורת הבאה.
התחל בדו״ח הקצר ובסעיף 1 בלבד.
```

---

## 4. Stop and Recover (Graded Recovery Sequence)

### English

**Step 1 — Plain-Language Stop (send once):**
```text
STOP. Cancel everything you are doing now. Do not start anything new. Reply with one line: what was running and what you cancelled.
```

*(Wait 30–60 minutes. If still silent, send ONE short status ping: `Status check — are you online?` Escalate to a longer wait or support only if still silent.)*

**Step 2 — Targeted Re-Read (once responsive):**
```text
Re-read /Instinct/INIT.md and /Instinct/SETTINGS.md now (read skills/ only when needed). List your active reminders and schedules. Reply in 3 lines: (1) what you read, (2) active schedules, (3) anything that conflicts with the files.
```

### עברית

**שלב 1 — עצירה בשפה פשוטה (שלח פעם אחת):**
```text
עצור (STOP). בטל מיד כל פעולה שאתה מבצע כעת. אל תתחיל שום דבר חדש. ענה בשורה אחת בלבד: מה רץ ומה ביטלת.
```

*(המתן 30–60 דקות. אם עדיין אין מענה, שלח הודעת סטטוס קצרה אחת: `בדיקת סטטוס — האם אתה זמין?` עבר להמתנה ארוכה יותר או לתמיכה רק אם עדיין אין תגובה.)*

**שלב 2 — קריאה חוזרת ממוקדת (כשהסוכן חוזר להגיב):**
```text
קרא מחדש עכשיו את /Instinct/INIT.md ו-/Instinct/SETTINGS.md (קרא את skills/ רק בעת הצורך). הצג את התזכורות והתזמונים הפעילים שלך. ענה ב-3 שורות בלבד: (1) מה קראת, (2) תזמונים פעילים, (3) כל התנגשות מול הקבצים.
```

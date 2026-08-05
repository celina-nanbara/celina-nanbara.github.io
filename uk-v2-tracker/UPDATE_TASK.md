# UK V2 Tracker - update task

This is the instruction set for keeping the UK V2 Tracker dashboard current. Point Claude Cowork (as a scheduled task) or Claude Code at it. The dashboard is two files in the `celina-nanbara.github.io` repo under `uk-v2-tracker/`:

- `index.html` - the dashboard shell. Rarely changes.
- `data.json` - the tracker content. This is the ONLY file that changes on a normal update.

Live at: https://celina-nanbara.github.io/uk-v2-tracker/
`data.json` is the single source of truth. The old Excel workbook is retired.

---

## Ready-to-use task prompt

> Update the UK V2 Tracker. Read `uk-v2-tracker/data.json` in the celina-nanbara.github.io repo as the current state. Then review my Gmail, Slack, Notion meeting notes, Granola meeting notes, and Gemini meeting notes since the date in `data.json`'s `updated` field, and apply any genuine changes to the questions and risks. Follow UPDATE_TASK.md exactly: keep the lifecycle stages, fields and name formatting as they are; only change rows where there's new information; flag inferences vs confirmed facts; never put sensitive figures (bank account numbers, sort codes, IBANs, card or personal data) in the file. Set `updated` to today. Then commit the updated `data.json` (and `index.html` only if it changed) to `uk-v2-tracker/` with message "Update UK V2 tracker <date>".

---

## Sources to read each run

Look for anything dated after `data.json`'s `updated` value.

- **Gmail**: threads touching the workstream. Useful keywords: Adare, Atlar, NatWest, Stripe, novation, TUPE, I&E, affordability, Metro, Ireland, Klarna, hub, Vonage, Philips, invoicing.
- **Gemini meeting notes**: emails from `gemini-notes@google.com` (subjects are meeting titles, e.g. "UK V2 Project Update", "V1 Plan", "Stripe Connect & V2 Payments"). Open and read the summary + action items. These are auto-generated and prone to transcription errors (misspelled names like "Intrim"/"Adair"/"Patty") — treat as lower-confidence and flag accordingly.
- **Granola meeting notes**: use `query_granola_meetings` for open-ended questions (e.g. "What's new on UK V2 since <date>?") or `list_meetings`/`get_meetings` to browse by date range and pull full notes. Granola notes are captured live by a human host, so they're generally more reliable than auto-generated Gemini notes, but still confirm names/figures before treating as fact.
- **Slack**: UK V2 channels, e.g. `#external-ophelos-v2-uk-launch`, `#payments`, `#gen-cloud-cross-market`, plus DMs on these topics.
- **Notion**: meeting notes (SteerCos, UK V2 updates) - search then fetch the relevant pages.

## Regeneration rules

1. Diff against the current `data.json`. Only change rows with new information; leave everything else byte-for-byte.
2. Update `status` / `answer` / `next` for questions and `rag` / `notes` / `next` for risks as the evidence dictates.
3. Distinguish confirmed from inferred. If something isn't confirmed, say so in the text (e.g. "to confirm", "working assumption") rather than stating it as fact.
4. Keep lifecycle stages, field names, row order and name formatting exactly as-is.
5. Exclude sensitive figures. Record that details were received and the entity involved, never the numbers.
6. Set `updated` to today's date (format like "3 Jul 2026").
7. Add a new row only for a genuinely new question or risk; keep it under the right lifecycle stage.
8. Write `detail`, `answer` and `next` as short, concise fragments. When a field has more than one distinct point, write each point on its own line prefixed with `• ` (the dashboard renders multi-line fields as a bullet list automatically; single-line fields render as plain text). Keep each bullet to one sentence where possible.
9. Never include content that reads as negative feedback, criticism, or a complaint about a named stakeholder (pace, competence, responsiveness, etc.) — even if it appeared that way in a source email, meeting note, or Slack message. Reframe as a neutral, substantive open item instead (what needs deciding/owning/building), not as commentary on who is or isn't performing. This applies especially to the Account Management & Governance stage: keep those questions focused on structural topics — who from Intrum UK owns day-to-day account management, who runs MBRs/QBRs and how often, how complaints/disputes are handled — not on critiques of any team's delivery pace.

## Data schema (`data.json`)

```
{
  "updated": "3 Jul 2026",
  "launch": "2026-09-11",
  "questions": [
    { "stage","question","detail","market","owner","stakeholders","priority","status","answer","next" }
  ],
  "risks": [
    { "area","owner","rag","notes","next" }
  ]
}
```

- **Lifecycle stages** (order): Onboarding & Contract, Ingestion & Placement, Communications, Payments / Plans / Settlements, Customer Care, Closures & Updates, Reporting & Finance, Account Management & Governance.
- **Question status**: Open, To confirm (legal), In progress, Partially answered, Answered, Parked.
- **Risk RAG**: At risk, In progress, To scope, On track.
- **Priority**: High, Med, Low. **Market**: UK, IE, UK&IE.

## Name formatting

First name + surname initial, no full stop (e.g. Celina N). In `owner` and `stakeholders` fields use this short form; in prose (`answer`, `next`, `notes`) the short form is fine too. Non-person tokens stay as words: client, Legal, Compliance, HR lead, Adare, NatWest RM, Payments team.

Two people share a first name, so watch these:
- **Fran** defaults to **Fran B** = Francesca Byrne (Intrum UK project manager). **Fran G** = Francis Go (Ophelos), used on the SMS / comms items.
- **Chris** defaults to **Chris C** = Christopher Clarke (Ophelos). **Chris K** = Christopher Kays (Intrum UK, Head of Compliance), used on affordability / I&E.
- Note there are also two Pauls: **Paul V** = Paul Verner (Intrum UK). A separate "Paul" (paul@ophelos.com) appears on Hub/Klarna items; keep them distinct.

Known people:
Celina N (Nanbara), Fran B (Francesca Byrne), Fran G (Francis Go), Chris C (Christopher Clarke), Chris K (Christopher Kays), Roman K (Khromaev), Sam C (Coates), Shannon L (Lavery), Veronica A (Almeida), Chia-Ling S (Sung), Jacopo A (Attolini), Ellie H (Eleanor Hunt-Pain), Lana T (Townsend), Martin S (Svoboda), Phil H (Henney), Doug D (Down), Cian D (Dunne), Sharon C (Callaghan), Gavin F (Flynn), Matthew H (Hinett), Arjun P (Patel), Paddy G (Gilling), Paul V (Verner), Luke T (Tucker), Lily O (O'Donnell, legal), Neil B (Burrows), George B (Badejo-Adegbenga, Head of Legal; abbreviate to "George" in prose), David L (Lang), Simon L (Lao), Will R (Robertson, People/HR), Lynn K (Kennedy, HR), Dan F (Forrest).

## Deploy

Commit to `celina-nanbara/celina-nanbara.github.io`, path `uk-v2-tracker/`. Commit message: `Update UK V2 tracker <date>`. GitHub Pages serves the new `data.json` at the same URL; viewers just refresh. No re-sharing.

## Schedule

Weekly is a sensible default (e.g. Monday morning), or run on demand before a SteerCo. If run as a Cowork scheduled task, mirror the setup used for the Klarna outbound dashboard.

---

## Cowork scheduled task - settings

Set up as a local Cowork scheduled task (same shape as the Klarna outbound dashboard task: a scheduled run that edits files in a local repo clone and pushes).

**Create it:** in a Cowork session type `/schedule`, or click "Scheduled" in the sidebar then "+ New task".

**Settings:**
- **Cadence:** Weekly (recommended for a risk tracker). The Klarna task runs Daily; use Daily or Weekdays if you want the same parity, but weekly keeps the diffs meaningful.
- **Day / time:** Monday 10:00, Europe/London. Adjust to sit just before your SteerCo if you prefer.
- **Working folder:** your local clone of the `celina-nanbara.github.io` repo, so the task can edit `uk-v2-tracker/data.json` and git commit + push (this is where the GitHub write happens, exactly like the Klarna task).
- **Connectors enabled in Cowork:** Gmail, Google Drive (for the Gemini notes), Slack, Notion, Granola. Databricks is not needed for this task.
- **Model:** default is fine.

**Task prompt to paste:**

> Update the UK V2 Tracker in this repo. Read `uk-v2-tracker/data.json` as the current state and `uk-v2-tracker/UPDATE_TASK.md` for the rules. Review my Gmail, Slack, Notion meeting notes, Granola meeting notes, and the meeting-note emails from gemini-notes@google.com dated after `data.json`'s `updated` value. Apply genuine changes only: update status/answer/next for questions and rag/notes/next for risks where there is new information, leave unchanged rows exactly as they are, flag inferences vs confirmed facts, keep the lifecycle stages, fields and name formatting, and never write sensitive figures (bank account numbers, sort codes, IBANs, card or personal data). Set `updated` to today. Then commit `uk-v2-tracker/data.json` (and `index.html` only if it changed) and push, with message "Update UK V2 tracker <today>". Reply with a short summary of what changed.

**Notes:**
- Commit `UPDATE_TASK.md` into the repo (e.g. `uk-v2-tracker/UPDATE_TASK.md`) so the task can read its own rules.
- Cowork rewrites the prompt into standing instructions after the first run, so review the first run's diff carefully before trusting it.
- Local tasks only run while the computer is awake and Claude Desktop is open; enable keep-awake if you schedule it for early morning.
- If you want it to run even when your laptop is closed, or to trigger on a GitHub event, use a Cloud Routine instead of a local task (same prompt).

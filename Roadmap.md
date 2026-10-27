# TaskMatch 2.0 — Roadmap

TaskMatch started as a Final Year Project (UTP). It works and scored 4.76/5.
The idea is good. The engineering around it is what still reads "student project".
This roadmap turns it into something production-grade, in three levels.

**Rule: finish Level 1 before Level 2.** Solid engineering on a simple matcher
reads as professional. A clever matcher on untested code is still a student project.

---

## Level 1 — Make it production-grade

Same features. Real engineering. This is the current focus.

| # | Task | Why it matters | Status |
|---|---|---|---|
| 1 | Remove hard-coded Supabase keys | secrets never in code | ✅ done |
| 2 | Token-based identity on `/assign` `/start` `/complete` `/unassign` | stop forged actions | ✅ done |
| 3 | Lock CORS to known origins | any site could call the API | ✅ done (`CORS_ORIGINS`) |
| 4 | Validate request bodies with typed schemas (Pydantic) | reject bad data at the door | ✅ done |
| 5 | Handle DB/Supabase errors gracefully | no raw 500s | ✅ done (global handler) |
| 6 | Rate limiting | protect the free tier from abuse | ✅ done |
| 6b | Login required on read endpoints + row-level security on every table | the public key alone can't read or write data | ✅ done (`supabase/rls.sql`) |
| 7 | Test suite for the matcher + core logic | change code safely | ✅ done (pytest) |
| 8 | CI on every push (lint, type-check, tests) | catch breaks automatically | ✅ done (lint now **blocking**) |
| 9 | API README + setup guide | a marker/dev can run it | ✅ done |
| 10 | Structured logging + `/health` detail | see what the server is doing | ✅ done (`/health` reports version, uptime, service-role state, `?deep=1` DB probe) |

**Left in Level 1:** ~~storage policies for the `avatars` bucket.~~ Done — `supabase/storage_avatars.sql` (public read, authenticated writes). Run it once in the SQL Editor.

### UI refresh (runs alongside Level 1)

Moving every page onto the design system (`app/globals.css` tokens +
`app/components/ui.tsx`) so light and dark mode both work.

| Page | Status |
|---|---|
| Landing, Login | ✅ done |
| Tasks list, Students list | ✅ done |
| Task detail, Student detail, My Tasks, Profile | ✅ done |
| Toasts + confirm dialog | ✅ done |
| Dashboard | ◐ partly (some panels still use legacy classes) |
| Logs, Signup | ☐ todo |

---

## Feature overhaul (runs alongside)

Making TaskMatch feel like a complete team platform, one phase at a time. Each phase
ships as its own pull request with before/after screenshots.

| Phase | Scope | Status |
|---|---|---|
| 1 | Dashboards and analytics (trends, needs attention, matching health, workload heatmap, skills coverage) + assignment modes (best match, round robin, least loaded) | ✅ done ([PHASE1-DASHBOARD.md](Phase-1-Dashboard)) |
| 1b | Tasks and People pages rebuilt (list/board/calendar, search, saved views, bulk actions, people filters, skills matrix) | ✅ done ([PHASE1B-TASKS-PEOPLE.md](Phase-1b-Tasks-and-People)) |
| 1c | My Tasks focus page, task and person quick views, create task in a side panel, People cards | ✅ done ([PHASE1C-WORKSPACE.md](Phase-1c-My-Tasks-and-Quick-Views)) |
| 2 | Roles and permissions, audit trail, user management, "away" status | ✅ done ([PHASE2-ROLES-AUDIT.md](Phase-2-Roles-and-Audit)) |
| 3 | AI assist: suggested skills, hours and severity for new tasks, each with a confidence level, confirmed by a person | ✅ done ([PHASE3-AI-ASSIST.md](Phase-3-Task-Suggestions)) |
| 3b | Workspaces and projects (multi-org, like Jira): one workspace per team or company, projects inside it, a role per person per workspace | ✅ done ([PHASE3B-WORKSPACES.md](Phase-3b-Workspaces-and-Projects)) |
| 3d | People page and smarter matching: explainable fit score, proven skills, team insights (gaps, single points of failure, mentors, hours), Find a match, "Who could take this?" in New task, smarter free suggestions | ✅ done ([PEOPLE-MATCHING.md](People-Matching)) |
| 3c | Notification centre, approvals | ✅ done ([PHASE3C-NOTIFICATIONS.md](Phase-3c-Notifications-and-Approvals)) |
| 4 | Search, Ctrl+K, exports, settings, onboarding | ✅ done (Ctrl+K palette, /settings, CSV exports, Getting Started checklist) |

---

## Level 2 — Deepen the premise (smarter matching)

The dissertation itself flagged these: workload scored lowest, skills are pure
self-declaration. These add real value for TaskMatch specifically.

| Task | Why | Status |
|---|---|---|
| Skill *evidence* from completed tasks, not just claims | trust the skill data | ✅ proven skills ([PEOPLE-MATCHING.md](People-Matching)) |
| Skill *decay* over time | stale skills fade | ✅ evidence halves every 180 days (`EVIDENCE_HALF_LIFE_DAYS`) |
| Per-person / per-role capacity (not a flat WIP of 3) | real teams differ | ◐ hours count as well as tasks (`CAPACITY_HOURS`); per-person capacity still todo |
| Explainable, tunable match score | leaders trust and adjust it | ✅ fit score with its four parts shown; weights in `matching.py` |

---

## Level 3 — Reframe as a product

Biggest scope. "Startup", not "FYP".

| Task | Why |
|---|---|
| Multi-team / multi-org | beyond one UTP class (✅ workspaces, Phase 3b) |
| Integrations (GitHub Issues, Jira) | ✅ done — GitHub **and** Jira import (preview → pick → import, dedup by issue URL/key). [PHASE-LEVEL3.md](Level-3-Integrations) |
| Outcome feedback loop retrains the matcher | ✅ done — calibration report (predicted skill level vs real completion score, per skill + overall) **plus** auto-tune: it proposes re-balanced fit weights from how well each factor predicted outcomes; a leader applies them (off by default, never silent). [PHASE-LEVEL3.md](Level-3-Integrations) |

---

## Known debt (tracked, not urgent)

- ~~Old repo history still contains the public *publishable* Supabase key.~~ Done: the
  key was rotated in Supabase and RLS is on for every table.
- ~~The `avatars` storage bucket has no storage policies yet (RLS covers tables only).~~ Done: `supabase/storage_avatars.sql` (public read, authenticated insert/update/delete on the bucket).
- "Complete" still uses the browser's `prompt()` box for hours; replace it with a
  themed dialog.
- `role.ts` UI role-toggle is a testing aid; the server now ignores it (correct),
  but it should not reach production unchanged.
- ~~Supabase client is created separately in ~8 frontend files — one shared helper.~~ Done: `app/lib/supabase.ts`.
- `taskmatch-api/main.py` is a single large file; split into modules as it grows.
- Frontend lint has legacy `any` types and the strict React-Compiler rules
  (`react-hooks/set-state-in-effect`, `immutability`, `exhaustive-deps`) fire on
  standard data-loading patterns. These are set to **warning**, so lint is now a
  **blocking** CI gate for real errors (type errors, syntax, impure render calls)
  while the `any`/compiler cleanup is tracked here. Type-check and tests are also
  blocking gates.

---

## Level 4 — Beyond the FYP: where TaskMatch could go (Kiro's suggestions, 2026-10-27)

Levels 1–3 took a student project to production-grade. This level is the **product vision** — ideas worth considering if TaskMatch keeps growing past a portfolio piece. Nothing here is started; it's a menu, roughly grouped by theme and ordered by value-for-effort within each group. Pick based on who actually uses it.

### Theme A — Close the integration loop (highest near-term value)
The import exists but is one-directional and one-shot. Making it *live* is the biggest jump in perceived quality.

| Idea | What it does | Effort |
|---|---|---|
| **Import status re-sync** | When a GitHub/Jira issue closes, the matching TaskMatch task updates automatically (uses the `external_ref` already stored). A scheduled job or a webhook. | medium |
| **Two-way sync** | Completing a task in TaskMatch comments/closes the source issue. Turns TaskMatch from a copy into a real front-end for the team's backlog. | medium-large |
| **More sources** | Linear, Trello, Asana, GitLab — same preview→pick→import→dedupe frame, cheap once the pattern exists. | small each |
| **Slack / Teams bot** | "assign TASK-12 to me", approval prompts, daily digest — meet the team where they already talk. | large |

### Theme B — Make the matcher a selling point
The explainable, self-tuning matcher is TaskMatch's actual differentiator. Lean into it.

| Idea | What it does | Effort |
|---|---|---|
| **Matcher explainability in the UI** | Show the per-factor breakdown ("skills 42, record 28…") on every recommendation, so leaders trust and can challenge it. | small |
| **Per-person capacity model** | Replace the flat WIP/hours cap with real per-person availability (part-time, leave, focus time). The dissertation flagged workload as the weakest signal. | medium |
| **"What-if" assignment** | Preview how a new assignment shifts everyone's workload before confirming. | medium |
| **Skill-gap hiring/training view** | "Your team is one step short on X" — turn the skills-coverage data into an actionable recommendation. | medium |
| **Learning-curve suggestions** | Deliberately assign a stretch task to grow a skill (with a mentor pairing) — aligns with the FYP's development angle. | large |

### Theme C — Reporting & insight (PM-facing)
The data already exists in audit + assignments; this is surfacing it.

| Idea | What it does | Effort |
|---|---|---|
| **Insights/reporting page** | Completion rate, on-time %, workload per person, matcher-calibration trend over time, cycle time. | medium |
| **Exportable reports / scheduled digests** | Weekly email/PDF summary for a lead or stakeholder. | medium |
| **Burndown & velocity per project** | Standard delivery charts, scoped per project key. | medium |

### Theme D — Collaboration & scale
Features that matter once more than one small team uses it.

| Idea | What it does | Effort |
|---|---|---|
| **Email notifications** | The bell is in-app only; real email on assign/approval/decision. Needs an email provider (Resend). | small-medium |
| **Comments & activity on a task** | Discussion thread + @mentions per task, feeding the notification centre. | medium |
| **Recurring & templated tasks** | For repeatable work; templates with pre-filled skills/severity. | small |
| **Dependencies & subtasks** | "blocked by", parent/child — real project structure. | medium |
| **Mobile-responsive polish / PWA** | Usable on a phone; installable. | medium |
| **Public API + tokens** | Let teams build their own automations on top. | large |

### Theme E — Trust, polish, and portfolio shine
Cheap wins that make it *look* like a real product (it's a portfolio piece too).

| Idea | What it does | Effort |
|---|---|---|
| **Onboarding tour** | First-run walkthrough beyond the Getting Started checklist. | small |
| **Accessibility pass** | Keyboard nav audit, ARIA, contrast — already partly there (palette is keyboard-first). | small-medium |
| **Audit-log export & retention** | Compliance-friendly audit history. | small |
| **Billing/plan scaffolding** | If it ever becomes multi-tenant SaaS, a plan/seat model (Stripe — the pattern exists from mylokalevent). | large |
| **Demo/sandbox mode** | A one-click reset-to-demo workspace for showing it off. | small |

### Kiro's recommended path (if I had to pick 3)
1. **Import status re-sync** (Theme A) — turns the headline integration feature from a gimmick into something alive. Builds on what's already stored.
2. **Matcher explainability in the UI** (Theme B) — small effort, directly showcases the product's unique angle, and makes the auto-tune feature legible to a leader.
3. **Insights/reporting page** (Theme C) — the data is already there; it gives the PM-facing story a strong finish and reads very well in a portfolio.

Everything above is a suggestion, not a commitment — the point is to have the map written down so either assistant (or the owner) can pick the next move deliberately.

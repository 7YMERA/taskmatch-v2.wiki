# TaskMatch 2.0 — Visual Changelog

> Moved here from `docs/` in the code repo on 2026-10-27. Edit it here in the Wiki from now on.

Every release of TaskMatch 2.0, newest first. Every "before" is **v1**, the original Final Year
Project ([`taskmatch-git`](https://github.com/7YMERA/taskmatch-git)), so each entry shows how far
the app has come since the FYP. v1 only had a dark theme, so light-mode rows compare against v1's
dark screens. Each entry links to its pull request and to a full write-up.

**Want the whole picture at once? See [[v1 vs Now|v1-vs-Now]]**: every page of the FYP next to
today's app, in light and dark.

| Release | What changed | PRs | Write-up |
|---|---|---|---|
| [No more failed preview emails](#no-more-failed-preview-emails) | Explains the failed Vercel previews and adds shared repo rules for Claude and Kiro (no UI change) | #34 | this page |
| [People page and Find a match](#people-page-and-find-a-match) | Students becomes People at `/people`; Find a match gets its own page and a sidebar entry | #33 | this page |
| [API on Vercel](#api-on-vercel) | The API moves from Render into the site's Vercel project, under `/api`: no 50-second wake-up | #31 | this page |
| [New logo](#new-logo) | Overlap mark, two-tone wordmark, favicon and app icons | #29 | this page |
| [Bell and Ctrl+K polish](#bell-and-ctrlk-polish) | Notification panel opens on screen, grouped, with icons; palette scrolls, ranks and highlights | #28 | this page |
| [Review fixes + Level 3 merged](#review-fixes-and-level-3) | Approvals hardened, Jira hosts limited, GitHub/Jira import and matcher auto-tune shipped | #27 | [Level 3 Integrations](Level-3-Integrations) |
| [Phase 4: search, settings, exports](#phase-4-search-settings-exports-onboarding) | Ctrl+K palette, Settings page, CSV exports, Getting Started checklist | #24 | [Kiro Notes](Kiro-Notes) |
| [Phase 3c: notifications and approvals](#phase-3c-notifications-and-approvals) | Notification bell, approvals inbox for critical tasks | #21, #22 | [Phase 3c Notifications and Approvals](Phase-3c-Notifications-and-Approvals) |
| Level 1 finished | Detailed `/health`, blocking lint in CI, no failing Vercel previews | #19, #20 | [Roadmap](Roadmap) |
| [People page and smarter matching](#people-page-and-smarter-matching) | Fit score out of 100 with its reasons, proven skills, Team insights, Find a match | #18 | [People Matching](People-Matching) |
| Demo data | A lived-in demo workspace, a second workspace, two months of history | #13 – #17 | [README](https://github.com/7YMERA/taskmatch-2.0#2-the-database) |
| [Phase 3b: workspaces and projects](#phase-3b-workspaces-and-projects) | Multi-team like Jira: switcher, invite links, roles per workspace, projects | #12 | [Phase 3b Workspaces and Projects](Phase-3b-Workspaces-and-Projects) |
| [Phase 3: suggestions for new tasks](#phase-3-suggestions-for-new-tasks) | Skills, hours and severity suggested with a confidence level; free by default | #10, #11 | [Phase 3 Task Suggestions](Phase-3-Task-Suggestions) |
| [Phase 2: roles and audit trail](#phase-2-roles-and-audit-trail) | Admin / lead / member / viewer, Members & roles page, audit trail, away status | #9 | [Phase 2 Roles and Audit](Phase-2-Roles-and-Audit) |
| [Phase 1c: My Tasks and quick views](#phase-1c-my-tasks-and-quick-views) | Personal focus page, side-panel quick views, People cards | #8 | [Phase 1c My Tasks and Quick Views](Phase-1c-My-Tasks-and-Quick-Views) |
| [Phase 1b: Tasks and People](#phase-1b-tasks-and-people) | List / board / calendar, saved views, bulk actions, skills matrix | #7 | [Phase 1b Tasks and People](Phase-1b-Tasks-and-People) |
| [Phase 1: dashboard](#phase-1-dashboard) | KPI trends, needs attention, workload heatmap, skills coverage, auto-assign | #5 | [Phase 1 Dashboard](Phase-1-Dashboard) |
| [Modern redesign](#modern-redesign) | Neutral theme, one accent colour, light mode that works everywhere | #2, #4 | [Modern Redesign](Modern-Redesign) |
| Security | Login on every endpoint, rate limiting, row-level security on every table | #1, #3 | [README](https://github.com/7YMERA/taskmatch-2.0#old-vs-new-at-a-glance) |
| [v1 vs today](#v1-vs-today) | The original project's main pages next to today's app | — | [[v1 vs Now|v1-vs-Now]] |

---

## No more failed preview emails

**PR [#34](https://github.com/7YMERA/taskmatch-v2/pull/34)** · repo housekeeping, no UI change, so no screenshots.

**Before:** the owner got a "failed deployment" email for almost every push. GitHub Actions were all green; the failures were Vercel preview builds of `wiki-staging` (Wiki pages only, so no `vercel.json`) and Kiro's old `level-3b-jira-autotune` branch (an older `vercel.json` that missed branch names with a slash). Vercel reads `vercel.json` from the branch being pushed, and on the Hobby plan builds of commits not tied to the owner's account fail.

**After:** a shared `AGENTS.md` (loaded by `CLAUDE.md` for Claude and `.kiro/steering/repo-rules.md` for Kiro) says: branch from `main`, never push to old branches, never stage Wiki pages on a code branch, commit as the owner's GitHub no-reply address, never commit secrets.

## People page and Find a match

**PR #33.** The owner couldn't find **Find a match**, the feature that gives TaskMatch its name. It
was the fifth of five tabs on the People page, after Roster, Cards, Skills matrix and Team insights,
and on a narrower window the tab row ran off the edge of the screen. The page also still lived at
`/students`, a name left over from the FYP.

- **Find a match has its own page** at `/match`, with an entry in the sidebar right under People,
  a button at the top of People, and a Ctrl+K action. A short three-step strip explains it: say
  what the work needs, see who fits, choose someone.
- **`/students` is now `/people`** (and `/people/<id>` for a profile). Old bookmarks and shared
  links redirect, including the old `?view=find` tab link, which now opens Find a match.
- **Start from a skill or a task.** "Find people" in Team insights opens Find a match with that
  skill picked, and `/match?task=<id>` starts from an open task.
- **The view tabs no longer run off-screen.** They come first, never wrap mid-label, and scroll
  sideways on a phone.
- **Wording follows the page name**: "Add person", "New person", "Nobody in this group" instead
  of "student". The database table is still called `students`, so nothing needs migrating.

| v1 (FYP) | Now, light | Now, dark |
|---|---|---|
| ![Students, v1](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/people-dark.png) | ![People, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-page/after-people-light.png) | ![People, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-page/after-people-dark.png) |

v1 had no page for this. A leader could only see a ranked list from inside one task. Now it has a page of its own:

| Find a match, light | Find a match, dark |
|---|---|
| ![Find a match, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-page/after-match-light.png) | ![Find a match, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-page/after-match-dark.png) |

On a phone the tabs scroll sideways instead of running off the edge:

![People on a phone](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-page/after-people-mobile-light.png)

---

## API on Vercel

**PR #31.** The API used to live on Render's free plan, which goes to sleep after a quiet spell, so the
first visit after a break waited about 50 seconds for it to wake up. It now runs in the **same Vercel
project as the site**, using Vercel Services: the site is at `/` and the API at `/api` on the same domain.

| | v1 (FYP) | Now |
|---|---|---|
| Where the API runs | Render free web service, separate domain | Vercel, same project and domain as the site (`/api`) |
| First request after a quiet spell | About 50 s while Render wakes up | A second or two |
| Cross-site (CORS) setup in production | Needed, the site and API are on different domains | Not needed, one domain |
| Settings | Split between Render and Vercel | One Vercel project |

How it works: a `vercel.json` at the repo root declares two services, `web` (`taskmatch/`) and `api`
(`taskmatch-api/`, FastAPI), and sends `/api/...` to the API. Vercel passes the full path through, so
`StripApiPrefix` in `main.py` drops the `/api` and every route keeps its name on Render, locally and on
Vercel; the interactive docs work at `/api/docs`. The rate limiter reads each visitor's IP from
Vercel's own `x-real-ip` header (only on Vercel, where it can't be forged).

No UI change, so no screenshots. Render stays as a fallback host until the switch-over is confirmed.

---

## New logo

TaskMatch finally has a logo of its own. The old one was a placeholder: a dot and a square on a
purple tile. Four concepts were drawn (Spark Check, Overlap, Match Graph, Magnet) and **Overlap**
was picked.

![The four concepts](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/concepts.png)

- **The mark.** The person (indigo circle) meets the task (green tile), and the glowing amber
  overlap is the match. It uses fixed colours, so it looks the same on light and dark.
- **The wordmark.** **Task**Match, with "Match" in an indigo-to-violet gradient. Light mode uses
  darker ends so the text keeps its contrast.
- **Icons.** New favicon (16/32/48 px), a sharp SVG browser icon and a home-screen icon for phones.
- One shared `Logo` component, so the sidebar, landing page, sign-in pages and footer all changed together.

| v1 (FYP) | After |
|---|---|
| ![Sidebar before, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Sidebar after, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/after-sidebar-dark.png) |
| ![Sidebar before, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Sidebar after, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/after-sidebar-light.png) |
| ![Landing before, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/landing-dark.png) | ![Landing after, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/after-landing-dark.png) |
| ![Sign in before, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/login-dark.png) | ![Sign in after, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/after-login-light.png) |
| ![Sign in before, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/login-dark.png) | ![Sign in after, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/logo/after-login-dark.png) |

---

## Bell and Ctrl+K polish

**Notification bell.** It used to sit in a crowded footer row, and its panel opened downward off
the bottom of the screen and spilled out of the narrow sidebar, so most of it couldn't be seen. The
bell now sits next to the logo. Its panel is placed on screen wherever the bell is, and shows:

- an icon and colour for each kind of notification (assigned, completed, approval requested, approved, rejected)
- **Today** and **Earlier** groups, an **All / Unread** switch, and a "3 new" count
- unread rows tinted with a dot, plus links to **Open approvals** (leaders) and **Notification settings**
- Esc to close; opening one marks it read straight away

| v1 (FYP) | After |
|---|---|
| ![Bell before, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Bell after, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/after-bell-dark.png) |
| ![Bell before, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Bell after, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/after-bell-light.png) |

v1 had no notifications at all, so the left column shows v1's dashboard for reference.

**Ctrl+K palette.** Moving with the arrow keys used to leave the highlighted row out of sight, the
search box showed a heavy focus outline, Windows users were shown ⌘ instead of Ctrl, and every task
had the same grey tick. Now:

- the highlighted row stays in view, and the arrow keys wrap around at the ends
- results are ranked (starts with, then word starts with, then anywhere) and the matched text is highlighted
- tasks show a coloured status tag, projects their key, and each group has its own icon colour
- groups are **Go to**, **Create**, **Tasks**, **People**, **Projects** and **Export**
- the shortcut reads **Ctrl K** on Windows and **⌘ K** on a Mac
- data reloads each time the palette opens, so new tasks show up without refreshing the page
- a search button in the mobile top bar opens it on phones

| v1 (FYP) | After |
|---|---|
| ![Palette search before, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Palette search after, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/after-palette-search-light.png) |
| ![Palette before, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Palette after, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/after-palette-dark.png) |

---

## Review fixes and Level 3

No visual change. The Level 3 work (GitHub Issues and Jira import, matcher calibration and
auto-tune, on the **Integrations** page) was merged into `main`. Approvals were made safer: members
only see their own requests, a critical-task request can't carry a hand-made payload, and a request
can only be decided once. Jira import only talks to `*.atlassian.net`. See
[Claude Notes](Claude-Notes#review-of-kiros-work-since-18-written-2026-10-26).

---

## Phase 4: search, settings, exports, onboarding

New in Phase 4, so there is no "before". **Settings** holds the theme, the notification check
(on or off, and how often), your workspace and a link to your profile. Exports and the Getting
Started checklist live in the palette and on the dashboard.

| Dark | Light |
|---|---|
| ![Settings, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/new-settings-dark.png) | ![Settings, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/new-settings-light.png) |

---

## Phase 3c: notifications and approvals

New in Phase 3c. When a member asks to take a **Critical** task, it waits here for a team lead or
admin to approve or reject it, and the member is told either way.

| Dark | Light |
|---|---|
| ![Approvals, dark](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/new-approvals-dark.png) | ![Approvals, light](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/bell-palette/new-approvals-light.png) |

---

## People page and smarter matching

| v1 (FYP) | After |
|---|---|
| ![People before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/people-dark.png) | ![People after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-matching/after-people-light.png) |
| ![Quick view before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/person-detail-dark.png) | ![Team insights](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/people-matching/after-insights-dark.png) |

---

## Phase 3b: workspaces and projects

| v1 (FYP) | After |
|---|---|
| ![Switcher before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Switcher after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase3b/after-switcher-dark.png) |
| ![Members before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/people-dark.png) | ![Members after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase3b/after-members-light.png) |

---

## Phase 3: suggestions for new tasks

| v1 (FYP) | After |
|---|---|
| ![New task before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/new-task-dark.png) | ![New task after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase3/after-newtask-light.png) |

---

## Phase 2: roles and audit trail

| v1 (FYP) | After |
|---|---|
| ![Activity log before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/logs-dark.png) | ![Audit trail after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase2/after-audit-dark.png) |
| ![Students before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/people-dark.png) | ![Members & roles](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase2/after-team-light.png) |

---

## Phase 1c: My Tasks and quick views

| My Tasks | Complete dialog |
|---|---|
| ![My Tasks](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1c/after-my-tasks-light.png) | ![Complete dialog](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1c/after-my-tasks-complete-dark.png) |

---

## Phase 1b: Tasks and People

| v1 (FYP) | After |
|---|---|
| ![Tasks before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/tasks-dark.png) | ![Tasks after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1b/after-tasks-light.png) |
| ![Students before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/people-dark.png) | ![Skills matrix](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1b/after-students-matrix-dark.png) |

---

## Phase 1: dashboard

| v1 (FYP) | After |
|---|---|
| ![Dashboard before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Dashboard after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1/after-dashboard-dark.png) |
| ![Workload before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/workload-dark.png) | ![Workload after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1/after-workload-light.png) |

---

## Modern redesign

| v1 (FYP) | After |
|---|---|
| ![Dashboard before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Dashboard after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/redesign/after-dashboard-light.png) |
| ![Sign up before](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/signup-dark.png) | ![Sign up after](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/redesign/after-signup-light.png) |

---

## v1 vs today

The original project's main pages next to today's app. More pages, in both themes, on
[[v1 vs Now|v1-vs-Now]].

| Page | v1 (FYP) | Today |
|---|---|---|
| Landing | ![Landing, v1](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/landing-dark.png) | ![Landing, today](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/now/landing-light.png) |
| Sign in | ![Sign in, v1](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/login-dark.png) | ![Sign in, today](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/now/login-dark.png) |
| Dashboard | ![Dashboard, v1](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/dashboard-dark.png) | ![Dashboard, today](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/now/dashboard-dark.png) |
| Tasks | ![Tasks, v1](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/v1/tasks-dark.png) | ![Tasks, today](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/now/tasks-light.png) |

> All screenshots are 1440×900, taken with Playwright against mocked Supabase and API data, so no
> real data is shown.

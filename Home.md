# TaskMatch 2.0 Wiki

TaskMatch 2.0 matches tasks to the right people by skills, proven experience, availability and
track record. It is a rebuild of my UTP Final Year Project
([taskmatch-git](https://github.com/7YMERA/taskmatch-git)) as a standalone product with a modern look.

**Live app:** https://taskmatch-umber.vercel.app · **Code:** [7YMERA/taskmatch-2.0](https://github.com/7YMERA/taskmatch-2.0)

![TaskMatch 2.0 dashboard](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/phase1/after-dashboard-dark.png)

This Wiki holds the project's updates, so the code repository stays clean: what changed in each
release with before/after screenshots, a write-up per phase, the roadmap, and notes from the two AI
assistants that build it with me (Claude and Kiro).

## Start here

| Page | What's in it |
|---|---|
| [[Changelog]] | Every release, newest first, with before/after screenshots in light and dark |
| [[v1 vs Now\|v1-vs-Now]] | Every page of the original FYP next to today's app |
| [[Roadmap]] | Level 1 (production-grade), Level 2 (smarter matching), Level 3 (product) and what's done |
| [[Claude Notes\|Claude-Notes]] | What Claude built, challenges, limitations, review findings, next steps |
| [[Kiro Notes\|Kiro-Notes]] | The same, from Kiro (KiroCrew) |

## Write-ups per phase

| Phase | Page |
|---|---|
| Modern redesign | [[Modern Redesign\|Modern-Redesign]] |
| Phase 1: dashboard and assignment modes | [[Phase 1 Dashboard\|Phase-1-Dashboard]] |
| Phase 1b: Tasks and People pages | [[Phase 1b Tasks and People\|Phase-1b-Tasks-and-People]] |
| Phase 1c: My Tasks and quick views | [[Phase 1c My Tasks and Quick Views\|Phase-1c-My-Tasks-and-Quick-Views]] |
| Phase 2: roles and audit trail | [[Phase 2 Roles and Audit\|Phase-2-Roles-and-Audit]] |
| Phase 3: suggestions for new tasks | [[Phase 3 Task Suggestions\|Phase-3-Task-Suggestions]] |
| Phase 3b: workspaces and projects | [[Phase 3b Workspaces and Projects\|Phase-3b-Workspaces-and-Projects]] |
| Phase 3c: notifications and approvals | [[Phase 3c Notifications and Approvals\|Phase-3c-Notifications-and-Approvals]] |
| People page and smarter matching | [[People Matching\|People-Matching]] |
| Level 3: GitHub/Jira import and matcher auto-tune | [[Level 3 Integrations\|Level-3-Integrations]] |

## Keeping the Wiki up to date

Every pull request updates the repo's `README.md` **and** this Wiki: a new entry at the top of
[[Changelog]] (light + dark screenshots where the UI changed) and a row in the author's notes page.

- **In the browser:** open a page, click **Edit**, change it, click **Save page**.
- **With git:** `git clone https://github.com/7YMERA/taskmatch-v2.wiki.git`, edit the `.md` files,
  commit and push. Screenshots go in `images/<release>/` and are shown with
  `![alt](https://raw.githubusercontent.com/wiki/7YMERA/taskmatch-v2/images/<release>/<file>.png)`.
- Wiki edits go live immediately (there is no pull request), so double-check before saving.
- The repo is public: **never put passwords, keys or tokens on any page.**

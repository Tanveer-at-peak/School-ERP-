# School ERP PWA — Project Blueprint

## Stack & Deployment
- Next.js (App Router), TypeScript, Tailwind CSS, Framer Motion, and Supabase (PostgreSQL + Auth).
- Deployable via GitHub to Vercel as a responsive internal PWA.

## Login & Role Routing
- Single login screen with username and password only (no role-selector buttons).
- Enforce role from database matching username prefix:
  - `STU-...` -> Student portal only (`/student/*`), no teacher/admin/parent routes or links.
  - `TCH-...` -> Teacher workspace (`/teacher/*`); submissions enter `PENDING_ADMIN_APPROVAL` until approved.
  - `ADM-...` -> Admin control center (`/admin/*`).

## Key Features
1. **Admin Class & Student Roster (`ADM-`):** Create/edit/remove classes and sections, add or remove `STU-...` students, and transfer students between classes/sections while keeping history intact.
2. **Approval Queue & Audit Log (`ADM-`):** Review, edit, approve, or reject teacher submissions (homework, attendance, remarks, marks, notices) with an audit log and unpublish/rollback option.
3. **AI Substitute / Proxy Matcher (`ADM-` & `TCH-`):** On teacher leave, find free teachers for affected periods ranked by subject match, daily load, and proxy history, then update timetables on approval.
4. **Student Portal (`STU-`):** Approved homework, results, attendance, categorized remarks, timetable with proxy updates, missed-work catch-up feed, weak-topic radar, conflict judge, chapter videos, digital library, quizzes/streaks/XP/mini-games, meal menu, transport info, and calendar.
5. **Campus Modules (`ADM-` & `TCH-`):** Timetable and lab clash guard (with half-day compression), admission enquiries, staff HR/leave, library issue/return, visitor log, and circulars (zero banking, fees, or payment logic).

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

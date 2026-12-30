---
role: "Developer (end to end)"
timeframe: "2026"
outcome: "An access-clock dashboard grew into a portal built around the person: records, hours, requests and training in one place, with every change logged and no server of its own to run."
metaDescription: "A company portal built around the person: records, hours, requests and training, on Vue, Cloudflare Workers and Supabase, with every change logged."
heroImageAlt: "Portal home with hours worked, shifts, items to resolve and a chart of hours per day"
gallery:
  - src: "/images/gallery/personnel-portal/home.webp"
    alt: "Administrator home with period metrics, an hours chart and a list of pending items"
    caption: "Home: hours, shifts and what needs attention, compared with the previous period"
  - src: "/images/gallery/personnel-portal/people.webp"
    alt: "People list with filters by company, role and contract type"
    caption: "People: active and deactivated, with search, filters and selectable columns"
  - src: "/images/gallery/personnel-portal/person.webp"
    alt: "A person's record showing the change history of their data"
    caption: "Record: what changed, who changed it, before and after, with the option to revert"
  - src: "/images/gallery/personnel-portal/onboarding.webp"
    alt: "Onboarding screen listing what each person is missing"
    caption: "Onboarding: a computed checklist where each module adds its own items"
  - src: "/images/gallery/personnel-portal/roles.webp"
    alt: "Job roles and which roles can cover for others"
    caption: "Job roles: who can cover for whom"
  - src: "/images/gallery/personnel-portal/punches.webp"
    alt: "This month's punch table with filters and a summary"
    caption: "Punches: the clock's records, with filters, summary and CSV export"
  - src: "/images/gallery/personnel-portal/shifts.webp"
    alt: "Shifts with hours, shift count and average per person"
    caption: "Shifts: punches paired into hours worked"
  - src: "/images/gallery/personnel-portal/review.webp"
    alt: "List of punches to review with buttons to create the missing one"
    caption: "To review: missing entries or exits and double punches"
  - src: "/images/gallery/personnel-portal/clock-users.webp"
    alt: "Users enrolled on the clock, including those with no person in the portal"
    caption: "Clock users: who is on the device and who still needs linking"
  - src: "/images/gallery/personnel-portal/changes.webp"
    alt: "Pending and failed clock changes, plus history"
    caption: "Changes: pending or failed requests and the history of corrections"
  - src: "/images/gallery/personnel-portal/my-punches.webp"
    alt: "Phone view of a person's own punches"
    caption: "On a phone, each person checks their own hours"
  - src: "/images/gallery/personnel-portal/training-board.webp"
    alt: "Table of people by sport with green, yellow and red training dates"
    caption: "Training: last session per person and sport, colored by eligibility"
  - src: "/images/gallery/personnel-portal/training-attendance.webp"
    alt: "Attendance screen for one sport and date with six people checked"
    caption: "Attendance: pick the sport and date, then tick who came"
  - src: "/images/gallery/personnel-portal/my-training.webp"
    alt: "Phone view of a person's eligibility by sport"
    caption: "On a phone, each person sees which sports they are eligible for"
  - src: "/images/gallery/personnel-portal/requests.webp"
    alt: "List of requests with their status and approve and reject buttons"
    caption: "Requests: pending ones first, approved or rejected with a comment"
  - src: "/images/gallery/personnel-portal/home-light.webp"
    alt: "Portal home in the light theme"
    caption: "Light theme"
---

*The screenshots are the real portal running against fictitious data: names, ID numbers, emails, phone numbers, cards and the device are made up. The interface is in Spanish.*

## Where it comes from

It started as [Anviz Cloud Sync](/projects/anviz-cloud-sync/): taking an access-control clock that only spoke over the local network to the cloud. It worked well, and once hours were available the next step was to stop treating the clock as the system and make the **person** the central entity. The clock is now one module of the portal.

## What it does

- **People:** identity, work and personal data, emergency contacts, bank details and availability.
- **Onboarding:** shows what each person is missing and links to where it gets filled in. Nothing is stored: it is computed every time.
- **Access and permissions:** temporary passwords, per-module permissions, and a general administrator who can't be removed without a replacement.
- **Clock:** punches, shifts, punches to review, device users and changes, with the device's time as the source.
- **Requests:** vacation, early leave and other requests, approved or rejected by an administrator, with email notices and a daily reminder of what starts that day.
- **Training:** attendance by sport and date, and an eligibility traffic light computed from each person's last session, with badges on their record and CSV export of the history.
- **My record:** each person completes their own data and checks their punches, requests and training, on a phone too.

![A corrected punch with its history open, down to the clock's original time](/images/gallery/personnel-portal/punch-history.webp)

A correction never hides the original: the row shows who made it, why, and what it said before.

## How it's built

The front end (Vue 3 and Quasar) and the API (Express) are two Cloudflare Workers. The browser sees a single origin: the front end passes calls to the API inside Cloudflare. The database is Supabase, and the Python agent from the previous project still writes to the same tables from the local network.

| Decision | Why |
| --- | --- |
| One modular app with the person at the center | Each module owns its tables and uses another's only through a published contract |
| Passwords and lockout in Postgres | The Workers free plan allows 10 ms of CPU per request, and bcrypt doesn't fit |
| Eligibility computed, never stored | It comes from the last attendance date, so correcting attendance corrects the color |
| Auditing by trigger | The change and its log entry land together, without relying on the API to remember |
| Database access only through the API | RLS on with no policies: the browser never talks to the database |
| The agent's contract stays the same | A user added by hand on the clock can't break the sync |

## Stack and status

| Layer | Technology |
| --- | --- |
| Front end | Vue 3, Quasar, Pinia, Vue Router |
| API | Express 5 on Cloudflare Workers, Zod, JWT |
| Data | Supabase: Postgres, functions and triggers |
| Clock | Python agent over the device's binary protocol |
| Email | Cloudflare email sending and a daily Cron Trigger |
| Tests | Vitest, with in-memory Postgres (PGlite) |
| Development | Assisted with Claude Code |

The people, clock and requests modules are done, with nearly 500 tests across the API and front end. The training module is the newest one: it is built, and its tests are still to be written. A module for statements of work is planned, not built yet.

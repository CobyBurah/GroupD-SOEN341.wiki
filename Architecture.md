# Architecture

CareerConnect is a single Next.js application backed by Supabase. There is no separate backend server: pages, server actions and API route handlers all run in the Next.js server, and the database enforces who can read and write what.

```mermaid
flowchart LR
  B[Browser] -->|pages, forms| N[Next.js 16 server<br/>App Router, server actions,<br/>route handlers in src/app/api]
  N -->|Supabase JS client<br/>user's session| S[(Supabase<br/>PostgreSQL + RLS)]
  N --> A[Supabase Auth]
  N --> F[Supabase Storage<br/>private 'resumes' bucket]
  N -->|resume text, job text| O[Ollama on localhost<br/>llama3.1:8b]
  N -->|city search| G[Geoapify API]
```

## Code layout

| Location | Role |
|---|---|
| `src/app/` | Pages, layouts and React components. Signed-in pages live under `src/app/(protected)/`, whose layout redirects anonymous visitors to `/login`. Forms post to colocated server actions (`actions.ts`). |
| `src/app/api/` | HTTP route handlers: `job-matches`, `resumes/[id]/feedback`, `notifications`, `locations` |
| `src/lib/` | Domain logic shared by pages and routes: job search and filtering, applications, notifications, resume text extraction, the Ollama client (`ollama.ts`), AI prompts and output parsers (`resume-feedback.ts`, `job-matching.ts`), Supabase clients (`supabase/`) |
| `src/proxy.ts` | Refreshes the Supabase session cookie on each request |
| `supabase/migrations/` | 21 ordered SQL migrations: tables, functions, triggers, storage and every access policy |
| `tests/` | Unit and database tests; `tests/browser/` Playwright tests; `tests/fixtures/` fake services used by tests |

## Data model

| Table | Holds |
|---|---|
| `profiles` | One row per user: name, roles (job seeker, recruiter, or both), active role, headline, location, bio |
| `resumes` | Metadata for uploaded PDF/DOCX files; the files live in the private `resumes` storage bucket |
| `jobs` | Postings owned by a recruiter: title, company, location, category, employment and workplace type, application deadline, archived/deleted flags |
| `applications` | A seeker's application to a job with the resume used; status is one of Applied, Under Review, Interview, Offered, Rejected |
| `application_status_history` | Every status change, written by a trigger |
| `favourites` | Saved jobs |
| `notifications` | In-app notifications: new application, status change, interview, deadline reminder |
| `resume_feedback` | Saved AI feedback for a resume |

## Security model

- **Row level security is enabled on every table.** Seekers see only their own profile, resumes, applications and notifications. Recruiters see only their own postings and the applications and resumes submitted to them. The migrations workflow fails if any public table is missing RLS.
- **Writes that the user should not control are done by database triggers** (`SECURITY DEFINER`), for example notifications and status history, so there is no insert policy for them.
- **Resume files are private.** Users can only touch files in their own folder; recruiters can open a file only if it was submitted to one of their postings; a file referenced by an application cannot be deleted, so recruiters always see the version that was submitted.
- **Business rules are enforced in the database, not just the UI.** For example, the insert policy on `applications` rejects archived, deleted or past-deadline postings (migration 0021).
- **AI runs locally.** Resume text is sent only to the Ollama server on the same machine, never to a third-party API.

## Notifications

Triggers on `applications` create notifications when a seeker applies (to the recruiter) and when a recruiter changes a status (to the seeker; an Interview status is sent as an interview invitation). Deadline reminders come from `refresh_deadline_reminders()`, which the notifications API calls when the app opens and every 30 seconds while a page is visible. It reminds seekers about saved or applied jobs whose deadline is within 3 days, without duplicates.

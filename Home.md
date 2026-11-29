# CareerConnect

CareerConnect is a job search and application tracking platform built for SOEN 341 (Fall 2026) by Group D. Job seekers build a profile, upload resumes, search and apply for jobs, and follow each application through its statuses. Recruiters post jobs, review applicants and update their status. Two generative AI features, resume feedback and job matching, run on a local Ollama model.

## The problem

Job seekers apply to many positions on different sites and lose track of deadlines, which resume they sent, and where each application stands. Recruiters need a simple way to post openings and manage the applicants they receive. CareerConnect keeps both sides in one place.

## Wiki pages

| Page | What it covers |
|---|---|
| [[Architecture]] | System components, data model, security model |
| [[Setup]] | Running the app locally, environment variables, database, Ollama |
| [[Features]] | Every feature, by user type, with the user stories it delivers |
| [[AI Features]] | Resume feedback and job matching: inputs, prompts, validation, limits |
| [[Testing and CI]] | Unit, database and browser tests, the 9 CI workflows, static analysis |
| [[Development Workflow]] | Branching, pull requests, code review, issues, labels, milestones, board |
| [[Team]] | Members and what each person owned |

## Quick links

- Repository: https://github.com/CobyBurah/GroupD-SOEN341
- Project board: https://github.com/users/CobyBurah/projects/2
- Milestones: https://github.com/CobyBurah/GroupD-SOEN341/milestones
- Documentation index in the repo: [docs/README.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/README.md)
- User stories: [User_Stories.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/User_Stories.md)

## Technology

TypeScript, Next.js 16 (App Router), React 19, Supabase (PostgreSQL, Auth, Storage, row level security), Ollama with `llama3.1:8b` for AI features, Geoapify for location autocomplete, GitHub Actions for CI, `node:test` + PGlite and Playwright for tests.

# Development Workflow

## Planning

- **Milestones:** one per sprint (Sprint 1 due Sep 28, Sprint 2 Oct 26, Sprint 3 Nov 16, Sprint 4 Dec 7). Every issue and PR belongs to one.
- **User stories** are issues labelled `user story` (US-01 to US-21). Each is broken into `task` issues and `Acceptance Test` issues, attached as sub-issues so the story shows its progress. Example: AI job matching, US-21, has 18 sub-issues.
- **Project board:** https://github.com/users/CobyBurah/projects/2. Fields: Status, Priority (P0–P2), Size (XS–XL), Estimate, Iteration (one per sprint), Start date and Target date. Views: Backlog (table), Board (by status), Current iteration, Roadmap (timeline of start and target dates across the four sprints), My items.
- **Sprint workplans** are in `Sprint Deliverables/Sprint#N/`.

## Labels

| Label | Used for |
|---|---|
| `user story` | A user story |
| `task` | Work under a story |
| `Acceptance Test` | A Given/When/Then test case for a story |
| `AI feature` | Anything for the AI features |
| `bug`, `fixed bug` | Defects |
| `documentation`, `project management` | Docs, reports, minutes, logs |
| `testing`, `ci/cd`, `static analysis`, `security`, `maintenance`, `dependencies`, `repository` | Quality and maintenance work |

Priority is tracked with the board's Priority field rather than a label.

## Branching

- `main` is the only long-lived branch and is protected: changes arrive through pull requests, 8 CI checks must pass and one teammate other than the author must approve before merging (enforced since Nov 29, #193) (see [[Testing and CI]]).
- Work happens on short-lived branches named `<type>/<description>`, for example `feature/ai-job-matching`, `fix/job-deadline-enforcement`, `ci/split-workflows`, `docs/sprint4-planning`. The `pr-checks` workflow enforces the naming.

## Pull requests and code review

1. Open a PR from the branch, fill in the template (what and why, how it was tested), link the issue with `Closes #N`, add a label and the sprint milestone.
2. CI runs all required checks.
3. A teammate other than the author reviews correctness, maintainability, security, performance, tests and docs, using the checklist in [docs/quality/code-review.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/quality/code-review.md).
4. The author addresses comments with follow-up commits; the reviewer approves; the PR is merged and the issue closes.

Example of a full review cycle: [PR #67](https://github.com/CobyBurah/GroupD-SOEN341/pull/67) (job search and filtering), with review comments, follow-up commits and an approval.

## Definition of Done

From the team process agreed in Sprint 1 ([Team Process.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/Sprint%20Deliverables/Sprint%231/Team%20Process.md)), an issue is Done when:

- all acceptance criteria are met;
- the work is merged into `main` through an approved pull request;
- the implemented features are tested and work without errors;
- related documentation is up to date;
- any AI use is recorded in the AI logs;
- the issue is closed and in the Done column.

## Records

- Meeting minutes: `Meeting_Minutes/`
- Contribution logs: `Sprint Deliverables/Sprint#N/<Name>_Contribution_Log.md`
- AI usage logs: `AI_Log/<Name>_AI_Log/`

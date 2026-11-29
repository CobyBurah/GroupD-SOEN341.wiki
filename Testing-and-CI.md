# Testing and CI

## Tests

| Kind | Where | Count | Runs against |
|---|---|---|---|
| Unit and database tests | `tests/*.test.mjs` (`node:test`) | 147 tests in 27 files | PGlite: an in-process PostgreSQL that runs the real migrations, so RLS policies are tested too |
| Browser acceptance tests | `tests/browser/*.spec.mjs` (Playwright) | 43 tests in 16 files | The built app with a fake Supabase API and a stubbed AI service |
| Acceptance test cases | GitHub issues labelled `Acceptance Test` (`AT-USxx-nn`), linked as sub-issues of their user story | about 60 | Given/When/Then, with results recorded on the issue and in `docs/` |

Good examples:

- **Unit:** `tests/resume-feedback-route.test.mjs`, "POST maps every failure to its status and code": checks 401, 404, 422, 503 (Ollama down), 502 (bad model output) and 500, and that the model is not called or the row not saved when it shouldn't be.
- **Acceptance:** `tests/browser/job-matches.spec.mjs` with issue #180 (AT-US21-01): a seeker gets AI matches with reasons and skills to strengthen, sees a clear error when the AI is down, and cannot run it as a recruiter.

## CI workflows (`.github/workflows/`)

All run on every pull request and push to `main` with Node.js 24.

| Workflow | Checks |
|---|---|
| `build.yml` | `next build` succeeds |
| `lint.yml` | ESLint with zero warnings allowed |
| `typecheck.yml` | `tsc --noEmit` in strict mode |
| `unit-tests.yml` | All unit and database tests, JUnit report uploaded |
| `e2e.yml` | Playwright in Chromium, HTML report uploaded |
| `codeql.yml` | CodeQL security-and-quality analysis (also weekly) |
| `dependency-audit.yml` | `npm audit` for high/critical CVEs, plus dependency review on PRs |
| `migrations.yml` | All migrations apply cleanly and every table has RLS (when migrations change) |
| `pr-checks.yml` | The PR links an issue, has a label and milestone, explains what and why, and uses a `<type>/<description>` branch name |

These checks are required on `main`. Until Sprint 3 one `ci.yml` job ran everything in sequence; Sprint 4 split it so the PR checks list shows exactly what failed. See [docs/quality/ci-cd.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/quality/ci-cd.md).

## Static analysis

CodeQL results appear in **Security > Code scanning** and inline on PR diffs; npm audit and ESLint results are in the job logs and artifacts. Every finding and the commit that fixed it is listed in [docs/quality/static-analysis.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/quality/static-analysis.md). Examples:

- npm audit found critical Next.js vulnerabilities; PR #226 upgraded to 16.4.6.
- CodeQL alert #3 (`js/user-controlled-bypass`) in the email confirmation route; fixed by PR #237 with input validation and a unit test.
- CodeQL alert #4 (`js/regex-injection`) flagged on PR #245's diff; fixed before merge in commit `94c4d9d`.

## A failure that was fixed

PR #226 first failed every workflow because the lock file was missing a package ([run 44970551424](https://github.com/CobyBurah/GroupD-SOEN341/actions/runs/44970551424)). Commit `326e2ea` restored it and the checks passed ([run 44970726046](https://github.com/CobyBurah/GroupD-SOEN341/actions/runs/44970726046)) before merging.

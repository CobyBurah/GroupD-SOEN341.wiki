# AI Features

Both features use a local [Ollama](https://ollama.com) server with `llama3.1:8b` (temperature 0.2, non-streaming, 120 second timeout). Each request passes a JSON schema as Ollama's `format`, so the model must answer in a fixed structure, and the server validates that structure before showing or saving anything. The full validation reports, with real model runs, are in the repo:

- [docs/ai-validation/resume-feedback.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/ai-validation/resume-feedback.md)
- [docs/ai-validation/job-matching.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/ai-validation/job-matching.md)
- [docs/ai-validation/sprint4-acceptance-results.md](https://github.com/CobyBurah/GroupD-SOEN341/blob/main/docs/ai-validation/sprint4-acceptance-results.md)

## AI resume feedback (US-18)

**Problem:** seekers don't know how to improve their resume.

**How to use it:** Resumes page, then "Get feedback" on a resume.

| | |
|---|---|
| Input | Text extracted from the seeker's own PDF/DOCX, capped at 12,000 characters |
| Output | A summary, strengths and suggested improvements, saved in `resume_feedback` |
| Prompt | `RESUME_FEEDBACK_SYSTEM_PROMPT` in `src/lib/resume-feedback.ts` |
| Code | `src/lib/ollama.ts`, `src/lib/resume-feedback.ts`, `src/app/api/resumes/[id]/feedback/route.ts` |

**Guardrails:**
- The prompt tells the model the resume is data, not instructions, and instruction-like sentences are stripped before sending. This came from a validation run where a resume containing "ignore previous instructions" made the model praise it (issue #186, fixed in PR #227).
- Output with no improvements is rejected as invalid.
- Only the owner, in job seeker mode, can request feedback.

**Failure handling:**

| Situation | Result |
|---|---|
| Ollama not running or model not pulled | 503 with a clear message |
| Model returns invalid output | 502 |
| Scanned PDF or under 50 characters of text | 422 "unreadable resume" |
| Not signed in / not the owner / recruiter mode | 401 / 404 |

## AI job matching (US-21)

**Problem:** seekers waste time reading postings that don't fit them.

**How to use it:** AI matches page (`/job-matches`), pick a resume.

| | |
|---|---|
| Input | Resume text plus profile headline, location and bio; open postings the seeker hasn't applied to |
| Step 1 | Keyword overlap pre-ranks postings and keeps the top 6 (`MAX_CANDIDATES`). No overlap means no model call. |
| Step 2 | The 6 candidates (descriptions cut to 1,200 characters) go to the model |
| Output | Per job: a 0–100 score, up to 3 reasons and up to 4 skills to strengthen, with an Apply link. Scores under 40 are hidden. |
| Prompt | `JOB_MATCH_SYSTEM_PROMPT` in `src/lib/job-matching.ts` |

**Guardrails:** the parser drops any job the model mentions that was not sent to it (no invented postings), duplicates, and matches without reasons. Same error handling as resume feedback.

## Privacy

Resume text goes only to the Ollama server on the same machine. Nothing is sent to an external AI provider, and no API key is needed.

## Limitations

- Quality depends on an 8B local model; feedback is advisory.
- A cold model can be slow: one no-fit matching request took about 110 seconds against the 120 second timeout. Warm the model before demos.
- Scanned resumes cannot be read (no OCR).

## Testing

- Unit tests cover the parsers, the prompt rules, the injection filter and every Ollama failure mapped to its error (`tests/resume-feedback.test.mjs`, `tests/job-matching.test.mjs`).
- Route tests check every status code and that the model is not called when it shouldn't be (`tests/resume-feedback-route.test.mjs`, `tests/job-matches-route.test.mjs`).
- Playwright tests check the UI, including the 503 message and recruiters being blocked (`tests/browser/resume-feedback.spec.mjs`, `tests/browser/job-matches.spec.mjs`).
- Real-model acceptance runs are recorded in the validation docs above.

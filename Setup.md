# Setup

The full reference is the [README](https://github.com/CobyBurah/GroupD-SOEN341#setup-instructions). This page is the short version.

## Requirements

- Node.js and npm, Git
- Access to the team Supabase project (or your own, see Database below)
- A Geoapify API key (needed only for posting jobs with a location)
- Ollama with `llama3.1:8b` (needed only for the AI features)

## Run locally

```bash
git clone https://github.com/CobyBurah/GroupD-SOEN341.git
cd GroupD-SOEN341
npm ci
cp .env.example .env.local   # then fill in the values below
npm run dev                  # http://localhost:3000
```

| Variable | Required | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Yes | Supabase publishable key |
| `GEOAPIFY_API_KEY` | For posting jobs | City suggestions in the job form |
| `NEXT_PUBLIC_SITE_URL` | Optional | Base URL for password reset links |
| `OLLAMA_BASE_URL` | Optional | Defaults to `http://127.0.0.1:11434` |
| `OLLAMA_MODEL` | Optional | Defaults to `llama3.1:8b` |

## Database

On a new Supabase project, run the files in `supabase/migrations/` in number order (0001 to 0021) in the SQL Editor. `scripts/sql/seed-jobs.sql` adds sample jobs; run it once only, since running it twice duplicates them. The team project already has every migration applied.

## AI features (Ollama)

```bash
ollama pull llama3.1:8b
ollama serve                                   # if the desktop app is not running
ollama run llama3.1:8b "hi" --keepalive 60m    # warm the model before a demo
```

Without Ollama the rest of the app works; the AI buttons show that the service is unavailable.

## Checks

```bash
npm run lint
npm run typecheck
npm test                 # unit + database tests (no Supabase access needed)
npm run build:test && npm run test:browser   # Playwright, first time: npx playwright install chromium
```

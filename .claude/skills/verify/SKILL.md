---
name: verify
description: Boots the ResuBoost FastAPI backend (mock LLM, throwaway SQLite) and the Next.js frontend, then registers a user, logs in and runs an ATS analysis on the sample resume to check a real score comes back.
---

# Verify ResuBoost AI

No API key needed: `LLM_PROVIDER=mock`, and `/api/ai/ats-analyze` is algorithmic. Needs `jq`. Run from the repo root.

```bash
# install
(cd backend && uv sync --frozen --group dev) && (cd frontend && bun install --frozen-lockfile)
# boot: backend on :8000, frontend on :3000
(cd backend && DEBUG=true LLM_PROVIDER=mock DATABASE_URL=sqlite:///./data/verify.db \
  uv run uvicorn app.main:app --port 8000) &
(cd frontend && bun run dev) &
# exercise
A=localhost:8000
curl -s $A/health
P='Verify-12345-throwaway!'   # throwaway credential for the local database
jq -n --arg p "$P" '{username:"verify_user", email:"verify@example.com", password:$p}' \
  | curl -s -o /dev/null -w 'register %{http_code}\n' -X POST $A/api/auth/register -H 'content-type: application/json' -d @-
TOKEN=$(curl -s -X POST $A/api/auth/login -d 'username=verify_user' --data-urlencode "password=$P" | jq -r .access_token)
jq -n --rawfile r test_files/resume.txt --rawfile j test_files/job_description.txt '{resume_content:$r, job_description:$j}' \
  | curl -s -X POST $A/api/ai/ats-analyze -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' -d @- \
  | jq -c '{overall_score, keyword_match_score}'
curl -sL localhost:3000/ | grep -o '<title>[^<]*</title>' | head -1
```

Expected:

```
{"status":"healthy","database":{"status":"healthy","database":"sqlite","pool":"static"},"sentry_enabled":false}
register 201
{"overall_score":65,"keyword_match_score":71}
<title>Search-First Job Search Workspace | ResuBoost AI</title>
```

Stop and clean up: `kill %1 %2`, then `rm -rf backend/data` (the throwaway database) and `git checkout frontend/next-env.d.ts` (`next dev` rewrites it).

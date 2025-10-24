# LMS Agents (Vercel Serverless)

Zero-CLI-friendly backend to run your LMS agents on Vercel Functions.
- **Node.js** serverless (no Python installs)
- **OpenAI SDK (Node)** with budget guardrail
- Optional **Upstash Redis** to persist usage across requests/deploys
- Simple endpoints for Manager / Architect / Backend / Frontend / Reviewer agents

## 1) One‑click Deploy
1. Create a new repo on GitHub (empty is fine).
2. Upload these files (or push with Git).
3. Go to **Vercel → New Project → Import your repo**.
4. In "Environment Variables", add at least:
   - `OPENAI_API_KEY` = your key
   - `OPENAI_DEFAULT_MODEL` = gpt-4o-mini
   - `BUDGET_USD_MONTHLY` = 20 (or what you prefer)
   - `BUDGET_WARN_AT` = 0.8
   - `BUDGET_HARD_STOP` = true
   - (Optional) `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`
5. Deploy. Vercel will give you a URL like `https://your-app.vercel.app/`.

## 2) Try it
- Budget health: `GET /api/health/budget`
- Run a prompt (guarded): `POST /api/ai/prompt` with JSON: `{ "q": "Hello", "max_tokens": 256 }`
- Agents:
  - `POST /api/agents/manager/plan` with `{ "goal": "Add lessons endpoint" }`
  - `POST /api/agents/architect/spec` with `{ "topic": "Lessons contract" }`
  - `POST /api/agents/backend/build` with `{ "spec": "Create /lessons GET endpoint" }`
  - `POST /api/agents/frontend/build` with `{ "spec": "Build Lessons list page" }`
  - `POST /api/agents/reviewer/review` with `{ "diff": "<code diff or summary>" }`

> These return structured plans/content you can copy into your repo or wire into GitHub PR bots later.

## 3) Notes
- If you don't set Upstash Redis env vars, usage is kept in memory; each new function instance won't share state.
- For real persistence: add Upstash Redis (free tier), copy its REST URL + TOKEN into Vercel env vars.
- You can call these endpoints from your existing web app (or a Postman/Insomnia client).

## 4) Security
- Vercel adds TLS by default.
- To restrict who can call your endpoints, set `AGENT_API_KEY` and include header `x-agent-key: <value>` on every request.

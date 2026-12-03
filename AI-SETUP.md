# Enable AI in the Dashboard

The dashboard's skill search works locally without an API. Actual AI answers need the secure Cloudflare Worker backend in `ai-worker/worker.js`; the GitHub Pages static site cannot keep API keys secret.

1. Deploy `ai-worker/worker.js` as a Cloudflare Worker.
2. Bind a Cloudflare KV namespace named `RATE_LIMIT_KV`.
3. Add secret `GEMINI_API_KEY` (from Google AI Studio) and text variable `ALLOWED_ORIGIN=https://wnjaisys-code.github.io` in Worker settings. For another published domain, set that exact origin instead.
4. In dashboard → **AI SKILL FINDER → API SETUP**, save the deployed Worker URL ending `/chat`.

Do not put the API key in `index.html`, GitHub, or the dashboard browser field. Read the full guide at `ai-worker/README.md`. Web search is an explicit button and opens Google in a separate tab. Chat prompts and matched library snippets are sent to Gemini when AI is enabled; don't send secrets, customer information, or confidential Seller Central data.

## Skill freshness checks
In the Design Skills or Amazon & E-commerce Skills shelf, open **SKILL FRESHNESS CHECK** and click **CHECK SKILLS**. This reads public GitHub repo metadata on demand (push date, stars, license, archived flag), caches it for one hour in that browser, and does not install, run or security-audit any code. It is not an automatic background updater; GitHub may rate-limit anonymous requests.

## Mission Launchpad
The floating **MISSION LAUNCHPAD** button builds a local Amazon 10-step launch plan (or a general e-commerce checklist for another channel), matches library skills, opens explicit market searches and saves progress in this browser. It does not need the AI Worker. **ASK JARVIS TO REFINE** can hand the plan to the optional AI chat if configured. Mission information is stored locally; don't enter secrets or customer personal data.

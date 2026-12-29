# mbzuai-interview

**MBZUAI Interview Coach** — a web app for practising AI admissions interviews: pick an interview type, answer questions from an AI interviewer that adapts to your candidate profile, and get a scored feedback report at the end.

## How it works

1. **Sign in** — accounts, candidate profiles and interview history are stored in Supabase (`lib/accounts.js`, `lib/db.js`), so past sessions and reports stay available between visits.
2. **Choose a format** — seven interview types, each with its own focus and length: General, Motivation (why AI, why MBZUAI), Technical (maths, probability, programming, ML), Research, Behavioral, Stress, and a longer Full Mock Interview (`lib/interview.js`).
3. **Interview** — the AI interviewer asks one question at a time, calibrates difficulty to your profile and answers, and pushes vague answers toward specifics. Answers can be typed or given by voice input in the browser (`public/interview.html`, `public/interview.js`).
4. **Report & coaching** — finishing a session generates a feedback report with scores, and a coach endpoint turns the session into concrete advice on what to improve before the real interview.

AI calls run through a multi-provider fallback chain (Groq, Cerebras, OpenRouter, Mistral, Gemini, GitHub Models, OpenAI) with per-model cooldowns, so a rate-limited provider doesn't kill a session (`lib/ai.js`). The app is **bring-your-own-key**: on the deployed site users paste their own free provider key on the keys page (`public/keys.html`) and it is sent per-request — the server never spends the owner's keys. Server-side env keys are honoured only in local development.

## Tech stack

Node.js (ES modules), Express, vanilla HTML/CSS/JS frontend, Supabase (REST) for accounts and history, Vercel for deployment (`vercel.json`). Only two runtime dependencies: `express` and `dotenv`.

## Running it

```bash
git clone https://github.com/momoazm/mbzuai-interview.git
cd mbzuai-interview
npm install
npm start          # http://localhost:3100
```

Accounts and history need a Supabase project: set `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` in a local `.env` (gitignored). For local AI calls, add at least one provider key (e.g. `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `GEMINI_API_KEY`); without one, use the bring-your-own-key page in the app instead. `npm run dev` restarts the server on file changes.

## Project structure

```
api/index.js     Express app entry point (also the Vercel function)
lib/accounts.js  Registration, login and sessions
lib/interview.js Interview types, session flow, reports, coaching
lib/ai.js        Multi-provider AI fallback chain + bring-your-own-key
lib/db.js        Supabase REST client
public/          Sign-in, interview and API-key pages
```

## License

[MIT](LICENSE)

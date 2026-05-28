# sirXbane Content Pipeline

Autonomous X content pipeline for @sirXbane — generate, approve, and schedule tweets using any LLM provider.

## Stack

- **Next.js 14** (App Router)
- **Supabase** — auth + database
- **Multi-LLM** — Anthropic, Groq, OpenAI, Ollama (switchable in UI)
- **Buffer API** — scheduling with real queue metrics
- **GitHub Actions** — daily automated cron

## Setup

\`\`\`bash
npm install
\`\`\`

Copy env and fill in your keys:

\`\`\`bash
cp .env.example .env.local
\`\`\`

Run the Supabase schema in your dashboard SQL editor:

\`\`\`bash
# copy scripts/supabase-schema.sql into Supabase SQL editor and run it
\`\`\`

Run locally:

\`\`\`bash
npm run dev
\`\`\`

## Deploy to Vercel

\`\`\`bash
npx vercel --prod
\`\`\`

Add all env vars from .env.example in your Vercel dashboard under Settings > Environment Variables.

## Daily cron

Add these secrets to your GitHub repo (Settings > Secrets):

- `ANTHROPIC_API_KEY`
- `GROQ_API_KEY`
- `BUFFER_ACCESS_TOKEN`
- `BUFFER_PROFILE_ID`
- `SUPABASE_SERVICE_KEY`
- `LLM_PROVIDER` (anthropic, groq, openai)

The workflow runs daily at 7am UTC automatically.
\`\`\`
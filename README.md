# LifeOS

LifeOS is a personal life dashboard MVP built with Next.js, TypeScript, Tailwind CSS, and React.

## Features

- Clean public homepage for the LifeOS concept
- Private-style dashboard layout with sidebar navigation
- Daily Check-in form saved to browser `localStorage`
- Dashboard summary cards and simple CSS bar charts
- Study, fitness, mood and sleep, finance, goals, and feedback pages
- Transparent rule-based feedback engine prepared for a future ML recommender

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Database

LifeOS now includes a Prisma schema for PostgreSQL/Supabase. Copy `.env.example` to `.env`, add your Supabase connection strings, then run:

```bash
npm run db:generate
npm run db:push
```

Use `npm run db:migrate` when you are ready to manage migration history.

For Supabase, apply `supabase/rls.sql` after creating the tables to enable row-level security policies that limit each authenticated user to their own records.

## Authentication

The current app includes local MVP authentication at `/login`. Dashboard routes require a signed-in user, and check-ins are stored under a user-specific browser storage key. This keeps demo accounts separated today while the Prisma/Supabase schema is ready for production auth.

## Machine Learning

LifeOS includes a simple Python productivity predictor in `ml/productivity_model.py`. It trains a standard-library linear regression model from `ml/sample_productivity_data.csv` and predicts tomorrow's productivity score from sleep, study, mood, stress, workout minutes, and spending.

```bash
python ml/productivity_model.py --sleep-hours 7.5 --study-hours 3 --mood 4 --stress 2 --workout-minutes 30 --spending 18
```

## Notes

The UI still uses local mock data and browser storage. The Prisma database layer is ready for the next step: server actions or API routes that persist real user data.

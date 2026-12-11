# JonJobs — Search & Application

A personal job-search CRM that organises vacancy search, triage and applications into one structured process.

Live application (sign-in required): https://jonjobs-search-application.vercel.app/

## The business problem

A serious job search quickly becomes an unmanaged process: vacancies are scattered across job boards, notes and spreadsheets, deadlines and follow-ups are easy to miss, and there is no consistent way to decide which roles deserve an application. JonJobs treats the job search as a process to be designed and managed, rather than a pile of open browser tabs.

## The solution

JonJobs brings the search into a single, authenticated workspace. Based on the product documentation in [`docs/`](docs/), the application is designed around a clear flow:

1. **Search and collect** — gather vacancies from different sources into one place.
2. **Triage** — assess each vacancy against defined criteria before investing time in an application.
3. **Apply and track** — record applications and follow their progress through defined stages.
4. **Review** — use the recorded history to see where the search is working and where it is stalling.

The repository includes product documentation (implementation plan, data model and requirements notes in `docs/`), a Supabase-backed data layer (`supabase/`) and a Next.js application (`src/`).

## Business analysis behind it

- **Requirements analysis** — the problem, users and scope are documented before features, in the implementation plan and requirements notes under `docs/`.
- **Business rules** — triage criteria and application stages turn subjective "apply or skip" decisions into consistent, repeatable rules.
- **User-journey and process design** — the search → triage → application → follow-up flow is designed as an end-to-end process with clear states, instead of disconnected screens.
- **Data modelling** — vacancies, applications and their relationships are modelled explicitly (see the data-model documentation in `docs/`), so reporting on the search is possible.
- **Process improvement** — recording every stage makes bottlenecks visible, so the search strategy can be adjusted on evidence rather than impression.

## Tech stack

- Next.js 16 and React 19
- Supabase (authentication and data)
- Tailwind CSS 4
- JavaScript (App Router, `src/app/`)
- Deployed on Vercel

## Getting started

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Supabase configuration is required for authentication and data — see `.env.example` for the environment variables to set.

Other scripts defined in `package.json`: `npm run build`, `npm run start`, `npm run lint`.

## Status

Deployed and in personal use as a job-search management tool; the live application requires sign-in. Product documentation in `docs/` describes the intended scope and data model.

## Author

Jonatha L Teixeira — Business Analyst working in digital transformation, organisational change management and process improvement.

- Portfolio: https://jonatha-teixeira-portfolio.vercel.app/
- LinkedIn: https://www.linkedin.com/in/jonatha-l-teixeira-jlt/

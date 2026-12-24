# TalentFlow AI

TalentFlow AI is a job board that shows how well a resume fits a job before you apply. Applicants see which skills they match and which are missing. Recruiters see their applicants ranked by fit, with the reasons behind each score.

I built the full app and trained the matching model as a freelance project, delivered in December 2026. The visual theme and much of the product design came from the client. This is the finished version and is no longer updated. I continue the work in [Hiremate](https://github.com/lysanderuy/hiremate).

<p align="center">
  <img src="docs/screenshots/browse-jobs.png" alt="Five open jobs sorted by best match, each with a score, a band and the matched and missing skills"><br>
  <em>Jobs sorted by best match</em>
</p>

<p align="center">
  <img src="docs/screenshots/match-analysis.png" alt="A UI developer job with a score of 63, five of six skills matched, Vue.js missing and a short explanation"><br>
  <em>Match analysis before applying</em>
</p>

<p align="center">
  <img src="docs/screenshots/new-listing.png" alt="A new back-end job with eight skills found in its description, beside a preview for applicants"><br>
  <em>Skills suggested from a job description</em>
</p>

<p align="center">
  <img src="docs/screenshots/ranked-applicants.png" alt="Six applicants for a front-end job ranked from 98 to 0, with missing skills and application status"><br>
  <em>Applicants ranked by score</em>
</p>

<p align="center">
  <img src="docs/screenshots/sign-up.png" alt="First sign-up step with a choice between applicant and recruiter"><br>
  <em>Sign-up</em>
</p>

The people, companies and jobs in these screenshots are made up. The trained model calculated the scores, except for the sample on the sign-up page.

## Product overview

A keyword filter can turn away a good applicant who describes the same work in different words. TalentFlow AI compares the meaning of a resume and a listing as well as the skills in each. The score helps people decide where to spend their time. It never blocks an application or rejects anyone.

| Feature             | How it works                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------- |
| Match analysis      | See a score out of 100, its band, the skills matched and missing, and a sentence explaining the result.    |
| Job search          | Filter open listings by keyword, location, employment type and minimum salary, or sort them by best match. |
| Applications        | Send a PDF resume, follow the status of each application and withdraw when plans change.                   |
| Listings            | Post a job with suggested skills, then edit, close or reopen it.                                           |
| Applicant review    | Rank applicants by score, filter them by band or status and shortlist from the original resume.            |
| Platform moderation | Approve recruiters, suspend accounts, remove listings and check platform activity.                         |
| CSV exports         | Download applications as a recruiter, or users, listings and applications as an administrator.             |

## Tech stack

| Area             | Technology                                                             |
| ---------------- | ---------------------------------------------------------------------- |
| Interface        | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, shadcn/ui |
| API              | Next.js route handlers, Zod, OpenAPI and Scalar                        |
| Data             | Supabase PostgreSQL, Drizzle ORM                                       |
| Accounts         | Supabase Auth                                                          |
| State            | TanStack Query and Zustand                                             |
| Machine learning | scikit-learn Ridge regression, SBERT embeddings, FastAPI               |
| Testing          | Vitest                                                                 |

## Project structure

```text
src/
├── app/          Landing page, sign-in, a dashboard for each role and API routes
├── components/   Screens and shared interface components
├── hooks/        Data hooks used by the interface
├── services/     Business rules and database access
├── validators/   Request and response schemas
├── lib/          Matching, skill extraction, access checks and API utilities
├── stores/       Interface state
└── db/           Drizzle schema, migrations and the skills list
matcher/          Python service that turns text into embeddings
ml/               Training pipeline that produces the matching model
scripts/          Database checks and seed data
docs/             Product, design and engineering guides
```

## How matching works

A small Python service turns each resume and job description into an embedding, a list of 384 numbers that represents its meaning. The app stores it when the resume or listing is saved. When someone opens a listing, a trained model combines the similarity of the two embeddings with four skill measures and predicts a rating from 0 to 4. That rating becomes the score.

Scoring runs inside the app from saved data, so showing a score never waits on the Python service. Each application keeps the score, reasons and resume it was sent with, even if the model or the resume changes later.

The model learned from 600 pairs of tech resumes and jobs rated by AI agents using a written rubric. On 89 held-out pairs, its band matched the rating 75% of the time. No person has checked the ratings yet, and the model tends to miss strong matches. The [training guide](ml/README.md#known-limits) lists its limits.

## Documentation

Start with the [documentation index](docs/README.md). The [product brief](docs/product-brief.md) explains who TalentFlow AI is for, the [architecture guide](docs/architecture.md) follows a resume from upload to score, and the [development guide](docs/development.md) covers setup and testing.

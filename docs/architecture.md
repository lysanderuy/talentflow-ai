# TalentFlow AI architecture

[Documentation](README.md) · [Product requirements](prd.md) · [Development](development.md)

TalentFlow AI is a Next.js app with a Supabase database and a separate Python service for embeddings. The app handles pages, the API, business rules and scoring. The Python service only turns text into numbers.

## From a page to PostgreSQL

```text
page or component
  → src/hooks               TanStack Query hooks
  → src/lib/api/client.ts   fetch wrapper
  → src/app/api             access checks and Zod validation
  → src/services            business rules and queries
  → src/db                  Drizzle ORM and Supabase PostgreSQL
```

Route handlers stay thin, and services never touch requests or cookies. Responses share one [envelope](../src/types/api.ts) with a few exceptions, such as PDF files, CSV exports and sign-in redirects. [AGENTS.md](../AGENTS.md) defines the layer rules, the exceptions and the steps for adding a resource.

The running app describes its API at `/api/docs` and `/api/openapi.json`. The [specification](../src/lib/api/openapi.ts) is maintained by hand. Both pages are public.

## Preparing a resume or listing

A score needs two things from each side: its skills and its embedding, a list of 384 numbers that represents the meaning of the text. TalentFlow AI stores both ahead of time.

1. The [resume reader](../src/lib/resume/read-resume-pdf.ts) extracts text from the PDF. Scanned files with too little text are rejected.
2. The [skill extractor](../src/lib/skills/extract-skills.ts) finds known skills in the resume. For a listing, it suggests skills and the recruiter makes the final choice.
3. The [matcher client](../src/services/matcher.service.ts) asks the Python service for the embedding and waits up to 8 seconds.

If the matcher is missing, slow or down, the save still succeeds. The resume is marked Failed or the listing stays unprepared, and its owner can retry every 30 seconds. Applicants cannot apply to a listing until its recruiter has prepared it. Editing a listing's description clears its embedding, so an old one is never compared with new text.

## Scoring a match

The [scoring code](../src/lib/matching/predict.ts) runs in TypeScript and never calls the Python service. It gives five values to a Ridge regression, a linear model that keeps its weights small.

| Input                | Meaning                                           |
| -------------------- | ------------------------------------------------- |
| `sbert_cosine`       | How close the two texts are in meaning            |
| `skills_overlap`     | Share of the listing's skills found in the resume |
| `matched_count`      | Number of matching skills                         |
| `job_skill_count`    | Number of skills on the listing                   |
| `resume_skill_count` | Number of skills found in the resume              |

The model predicts a rating from 0 to 4. Multiplying it by 25 gives the score. The weights and band cutoffs live in [model.json](../src/lib/matching/model.json), which the [training pipeline](../ml/README.md) generates together with the skills list. Fixtures from the same run check that the TypeScript and Python calculations agree.

Because the model is linear, the score can be split into a starting value, points from skills and points from the resume's wording. The [insight sentence](../src/lib/matching/insights.ts) comes from that split.

Best match sorting applies the search filters in PostgreSQL, then scores up to 500 of the newest results in memory. This avoids a vector index, at the cost of leaving older listings out of a very large result.

## Applying to a listing

The [application service](../src/services/application.service.ts) checks everything again in one transaction. The listing must be open, its recruiter active and both sides prepared. It locks the listing and resume while it calculates the score.

The application saves the resume text, a link to the PDF, the score, the skills, the breakdown and the model version. Recruiters always see the result from the day of the application. Replacing a resume keeps the old PDF if an application still uses it. A partial unique index allows one active application per listing, and another after a withdrawal.

## Accounts and access

A [database trigger](../src/db/migrations/0005_recruiter-prereqs-rls-trigger.sql) creates the profile at sign-up. Applicants start active. Recruiters start pending until an administrator approves them. Sign-up can never create an administrator.

- **Pages.** The [request proxy](../src/proxy.ts) sends signed-out visitors to the login page. [Page checks](../src/lib/auth/require-role.ts) then confirm the role.
- **API.** [API checks](../src/lib/auth/api-auth.ts) confirm the role and account status. Services limit each query to the signed-in user's own records.
- **Roles.** The role is read from the database. The copy in the user's sign-in metadata is never trusted, because users can edit it.
- **Suspension.** A suspended user loses access on their next request. With the service role key configured, Supabase also blocks new sign-ins. A suspended recruiter's open listings disappear from search until the account is restored.
- **Password reset.** A short-lived cookie marks a fresh recovery link, so a normal session cannot open the reset page.

Resumes are stored in PostgreSQL and served only through the app. The applicant can open their own, and a recruiter can open one sent to their listing. Administrators cannot open any.

## Database safeguards

Drizzle connects with a role that bypasses row-level security, so access checks happen in the app. Row-level security still has to be on for every table. It closes Supabase's generated REST API, which would otherwise expose the data to anyone with the public key. The [migration check](../scripts/verify-db.mjs) fails if a table has it turned off.

The [runtime client](../src/db/index.ts) uses Supabase's transaction pooler, which does not support prepared statements. Each app instance opens one connection and stops queries after 10 seconds. The [read retry helper](../src/lib/database/retry.ts) repeats a read once after a brief connection failure.

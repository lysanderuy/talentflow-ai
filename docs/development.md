# Developing TalentFlow AI

[Documentation](README.md) · [Architecture](architecture.md) · [Product requirements](prd.md) · [Project rules](../AGENTS.md)

Use Node.js 22 to match [CI](../.github/workflows/ci.yml), npm and a dedicated development Supabase project. Matching also needs Python 3.10 to 3.13. Run commands from the repository root. Install the locked dependencies with `npm ci`.

## Configure the project

Set the following variables in the local development environment. The repository root has an example settings file to copy. The [server configuration](../src/lib/env.ts) validates the application settings. [Drizzle Kit](../drizzle.config.ts) and the database scripts read their connection separately.

| Variable                        | Value                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_SUPABASE_URL`      | Supabase project URL                                                               |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | The same project's anonymous key                                                   |
| `DATABASE_URL`                  | Transaction pooler connection on port 6543 for the running app                     |
| `DIRECT_URL`                    | Session pooler connection on port 5432 for migrations and scripts                  |
| `MATCHER_URL`                   | Optional. Address of the embedding service, `http://localhost:8000` for local work |
| `MATCHER_API_KEY`               | Optional. A shared key of at least 16 characters, the same one the matcher uses    |
| `SUPABASE_SERVICE_ROLE_KEY`     | Optional. Lets a suspension also block sign-in at Supabase                         |

Keep the two ports as shown. Migrations fail through the transaction pooler, and Supabase's direct connection address may need IPv6.

**Check which database the settings point to before running a script.** Migrations and the skills and administrator seeds change that database without asking.

In Supabase Authentication, add `http://localhost:3000/api/auth/callback` to the redirect URLs. Add the deployed address too when testing a hosted copy. Confirmation and password reset links fail without it.

## Create the first accounts

1. Run `npm run db:migrate`. It applies the migrations and checks row-level security.
2. Run `npm run db:seed-skills`. Listings and matching need the skills list.
3. Run `npm run dev` and create an account at [sign-up](http://localhost:3000/signup). Confirm the email if your Supabase project requires it.
4. Run `npm run db:seed-admin -- you@example.com` with that account's email to make it an administrator.
5. Sign up as a recruiter with another email, then approve the account from the administrator's Approvals page.

To add sample applicants, run `npm run db:seed-applicants`. For a hosted development database, add `-- --allow-remote` to confirm the target. `npm run db:cleanup-applicants` finds them again, and needs `--yes` before it deletes anything.

## Run the matcher

The app works without the matcher, but new resumes are marked Failed and new listings stay unprepared. Nobody can apply until both are ready.

1. Follow the [matcher setup](../matcher/README.md) to create its Python environment and key.
2. Activate that environment in your terminal. The npm command uses whichever `python` is active, so a system Python fails with missing modules.
3. Run `npm run dev:all` to start the app and matcher together, or `npm run matcher:dev` for the matcher alone. The first start downloads the embedding model.

## Check the main flow

Use made-up people, companies and resumes in the development project.

1. As the recruiter, post a tech job with at least three skills. Check that it finishes preparing.
2. As an applicant, upload a text-based PDF resume and check that it becomes Ready.
3. Open the listing. Check the score, band, matched and missing skills and the explanation.
4. Apply, then open the application as the recruiter. The score should match and the status should change to Viewed.
5. Stop the matcher and upload the resume again. It should be saved as Failed. Start the matcher and retry.

## Database changes

Define tables in [the shared schema](../src/db/schema) and export them from [the schema index](../src/db/schema/index.ts). Follow the migration rules in [AGENTS.md](../AGENTS.md).

1. Generate a migration with `npm run db:generate -- --name=create-things`, using a descriptive name.
2. Turn on row-level security for each new table with `ALTER TABLE "things" ENABLE ROW LEVEL SECURITY;`. For SQL that the schema cannot express, create a custom migration with `npx drizzle-kit generate --custom --name=enable-things-rls`.
3. Apply it with `npm run db:migrate`. Run `npm run db:verify` to repeat the security check on its own.

## Verification and tools

Run these checks after changes.

```sh
npx tsc --noEmit
npm run lint
npm test
```

The tests run in Node and cover logic such as validators, scoring, skill extraction, CSV output and PDF helpers. They do not use a live database, the matcher or a browser. The commit hook lints and formats staged files and runs the type check. CI repeats those checks and runs the tests.

| Tool                                                                                           | Use                                                                          |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `npm run test:watch`                                                                           | Rerun affected tests while editing                                           |
| `npm run format:check`                                                                         | Check formatting without rewriting files                                     |
| `npm run db:studio`                                                                            | Browse the configured database in Drizzle Studio                             |
| `npm run db:auth-users`                                                                        | List recent sign-ups and their confirmation status. Keep the output private. |
| [Scalar](http://localhost:3000/api/docs) and [OpenAPI](http://localhost:3000/api/openapi.json) | Browse the running API and its specification                                 |

See [package scripts](../package.json) for every command. The [pull request bot](../.github/workflows/pr-description-bot.yml) writes descriptions with Gemini and needs a `GEM_KEY` repository secret.

## Deployment

The Next.js app can run on Vercel. The matcher needs its own server that stays on and uses HTTPS. This repository does not deploy it.

Without a hosted matcher, leave its two variables unset. A deployed site cannot reach `localhost` on your computer. Accounts, administration and exports still work, but new resumes and listings cannot be scored.

## Updating the model

Run `python ml/run.py --test` after following the [training guide](../ml/README.md). It rebuilds the model and skills list used by the app. If the skills changed, run `npm run db:seed-skills` and correct the skills on existing listings by hand.

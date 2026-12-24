# TalentFlow AI brand guidelines

[Documentation](README.md) · [Product brief](product-brief.md) · [Product requirements](prd.md)

The interface should feel calm and direct, like a friend who knows the job market and tells you straight. The score gets the most attention, and its reasons stay beside it.

## Voice

Use plain words and short sentences. Prefer a number to an adjective, and say what someone can do next.

| Moment           | Write                                                             | Avoid                                     |
| ---------------- | ----------------------------------------------------------------- | ----------------------------------------- |
| Explain a match  | “You have 6 of 8 skills this job asks for.”                       | “Unlock your dream career with AI magic!” |
| Name a gap       | “Missing: Docker, AWS.”                                           | “You are not qualified.”                  |
| Report a problem | “We could not read text from this file. Upload a text-based PDF.” | “Oops! Something went wrong.”             |
| Summarize a list | “12 applicants. Top match: 84.”                                   | “Revolutionary candidate intelligence.”   |

- Say **score**, **match** and **fit**. Avoid “grade” and “verdict”.
- Tell applicants about their own fit. Never suggest that they are being ranked against other people. Ranking language belongs on recruiter screens.
- Claim only what has been measured. Avoid invented user counts, testimonials and accuracy claims.
- Write pay as a monthly range, such as “PHP 25,000 to 35,000 per month”.

## Presenting a score

The [match analysis card](../src/components/shared/match-analysis.tsx) shows the score, band, skills and explanation in that order. Applicants and recruiters see the same card.

| Band   | Score     | Text      | Background |
| ------ | --------- | --------- | ---------- |
| Strong | 70 to 100 | `#0f6b4c` | `#e3f5ee`  |
| Fair   | 40 to 69  | `#975004` | `#fdf1df`  |
| Weak   | 0 to 39   | `#566074` | `#eef0f3`  |

- Write the score as “78 /100” with its band name. Never use a percent sign.
- Keep green and amber for scores. A weak match is gray because a low score is information, not a failure.
- Never rely on color alone. Matched skills use a solid chip, and missing skills use a dashed outline.
- Never show a score without its reasons, or wording that suggests the system decides who gets hired.

## Color and type

[Global styles](../src/app/globals.css) define the live values.

| Color                            | Where it appears                                                             |
| -------------------------------- | ---------------------------------------------------------------------------- |
| Indigo `#4f39f6`                 | Primary buttons, links, active navigation and the logo mark                  |
| Pale indigo `#eeebff`            | Matched skills and soft highlights                                           |
| Ink `#101828` and gray `#475467` | Headings and body text                                                       |
| White `#ffffff` and `#f7f8fa`    | Cards and page backgrounds                                                   |
| Night `#0f172a`                  | Sidebars, the footer, the recruiter card and short notifications             |
| Red `#d92d20`                    | Errors, rejected or removed items and destructive actions. Never for a score |

Space Grotesk carries headings, the wordmark and score numbers. Inter carries everything else. Scores and counts use figures of equal width so they line up in tables. The interface has a light theme only.

## Layout and controls

- **Surfaces.** White cards with thin borders, light shadows and 16 px corners. Buttons and fields use 10 px corners. Badges and skill chips are fully rounded.
- **Dashboards.** Each role has a dark [sidebar](../src/components/shared/app-sidebar.tsx) that shrinks to icons. Below 961 px it becomes a menu.
- **Actions.** One primary button per section, labeled with a verb. Destructive actions ask for confirmation.
- **Status labels.** [Application and listing labels](../src/components/shared/status-pill.tsx) avoid the score colors so the two are never confused.
- **Touch and focus.** Buttons and fields grow from 40 to 44 px high on phones. Keyboard focus shows a 3 px indigo outline.
- **Motion.** Short transitions for hover, menus and dialogs. Avoid looping or decorative animation.
- **Images.** Show parts of the real interface with sample data. Avoid stock photos, robots and glowing brains.

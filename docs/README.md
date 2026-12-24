# TalentFlow AI documentation

[TalentFlow AI](../README.md) scores a resume against a job listing and shows applicants and recruiters the reasons.

## Product and design

| Guide                                   | What it covers                                                                  |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| [Product brief](product-brief.md)       | The problem, who uses TalentFlow AI and what a score is for.                    |
| [Product requirements](prd.md)          | Workflows for each role, business rules, permissions, states and unbuilt ideas. |
| [Brand guidelines](brand-guidelines.md) | How the interface presents scores, colors, type and wording.                    |

## Engineering

| Guide                                   | What it covers                                                                         |
| --------------------------------------- | -------------------------------------------------------------------------------------- |
| [Architecture](architecture.md)         | Request flow, matching, applications, account access and database safeguards.          |
| [Development](development.md)           | Local setup, the first accounts, the matcher, database changes, checks and deployment. |
| [Matcher service](../matcher/README.md) | The Python service that creates embeddings, and its API.                               |
| [Model training](../ml/README.md)       | Training data, the pipeline, exported files and known limits.                          |

See the [project instructions](../AGENTS.md) for engineering rules and verification requirements.

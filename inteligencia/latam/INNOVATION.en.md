# Innovation: make judgments auditable

[Português](INOVACAO.md) · [LATAM guide](README.en.md)

**Product proposal · 2026-11-29 · None of these capabilities is presented as deployed.**

APT4ALL's next step is to show what supports a conclusion, where it is fragile and which collection could change a decision. This roadmap complements the catalog and existing profile-similarity calculation. Similarity is not a probability of shared identity or attribution.

## Six proposed capabilities

| ID | Capability | Decision supported | Acceptance criterion |
|---|---|---|---|
| INO-01 | Knowledge-gap map | Where should research and visibility improve? | Every geographic view shows evidence, period, coverage and unknowns; absent reporting never means safety |
| INO-02 | Evidence-dependency graph | Which conclusions depend on a single observation? | Disabling a source exposes affected claims and derivative reports; republications retain their common origin |
| INO-03 | Next discriminating collection | Which information separates competing hypotheses? | Every task explains differentiated hypotheses, expected result, decision impact, cost and feasibility; human review required |
| INO-04 | Business dependencies | What enables impact and where are controls missing? | Documented behavior links to dependencies, potential impact and missing telemetry; hypothetical scenarios remain labeled; TCE integration requires its own contract and tests |
| INO-05 | Judgment history | What could reasonably be concluded at a past date? | Versions preserve previous judgment, new evidence, reason and consequences; publication does not replace event time |
| INO-06 | Test your attribution | Does the judgment survive removal of its main source? | One case, three hypotheses, explicit dependencies, reversible simulation and note export; no automated attribution |

## First increment: INO-06

Use **LATAM-012, Grandoreiro**, as the documentary pilot to distinguish persistence of the family, distributors and operators after intervention. Sources and caveats are in [chapter 18](CADERNO.md#m18). Claims require editorial review before becoming a prototype dataset.

Working hypotheses: H1, continuity of the same operational unit; H2, independent distributors using the family; H3, succession or partial transfer of capabilities. They are not assumed exhaustive or mutually exclusive across every period. Define the time window before comparing them.

Proposed workflow:

1. Open the case question, time window, recipient and three hypotheses.
2. Inspect each claim, source, locator and dependency.
3. Disable an original observation; derivative reporting stops counting as independent support in the simulation.
4. Show withdrawn and remaining grounds, plus alternatives not distinguished. Unsupported in this selection does not mean false.
5. Suggest public collection that differentiates alternatives, explaining what result would warrant a revised judgment.
6. Export a note containing the human judgment, active sources, simulated exclusions, limitations and date. Restore the view without changing the original record.

## Proposed minimum data contract

| Entity | Essential fields | Constraint |
|---|---|---|
| Case | ID, question, recipient, window, decision | A matching name never creates an alias relationship |
| Source | ID, URL, publisher, publication, review, access | Unknown dates are null, never the execution date |
| Observation | ID, source, locator, period, origin, derivatives | Dependency cycles and missing references are errors |
| Claim | ID, statement, scope, observations, caveats | Separate observation, interpretation and vendor attribution |
| Hypothesis | ID, case, statement, alternatives | Record supporting, contradicting and non-discriminating evidence |
| Judgment | ID, version, author/reviewer, date, rationale, supersedes | Preserve history; avoid unnecessary personal data |
| Collection | ID, discriminating question, permitted sources, cost, decisive result | No actor contact, credentials or testing third-party systems |

This is a specification, not a schema accepted by the Atlas or TCE. Geographic fields need semantic roles: target, attributed operation, language, infrastructure or jurisdiction. Shared evidence retains the same origin ID.

## Prototype acceptance tests

- Two articles derived from one report count as one origin; removing the origin affects both.
- Independent evidence remains visible after another source is removed, without artificial confidence increases.
- Contradictory evidence remains represented instead of being discarded to improve the conclusion.
- Unknown dates, missing IDs and cycles produce clear messages; invalid input cannot produce an apparently valid note.
- User-supplied text is rendered as text, links use safe protocols and arbitrary URLs are not fetched automatically.
- Keyboard access, mobile reading and readable export are checked before release.
- A synthetic case tests the mechanism alongside the real case without presenting exercise data as factual intelligence.

## Implementation sequence

| Stage | Deliverable | Dependency and exit condition |
|---|---|---|
| 1 · Curation | Pilot claims and normalized bibliography | Primary sources and independence reviewed; no automatic alias promotion |
| 2 · Data | Versioned schema, validator and synthetic case | Dates, types, references and cycles tested; Python backend uses the standard library only |
| 3 · Prototype | Static reading and removal simulation | Functional criteria pass; exported note receives human review |
| 4 · Integration | Site entry and editorial Atlas link | PT/EN, accessibility, links and separation from generated data checked |
| 5 · Expansion | INO-01 through INO-05 as needed | Each capability has a demonstrated use case and utility measure before portfolio expansion |

## Measuring utility

Measure traceable judgments, discovered dependencies, hypotheses actually distinguished, correction time and changed defensive decisions. Counts of names, links and maps do not replace these measures.

Do not invent confidence percentages or turn Atlas similarity scores into attribution probabilities. The system organizes reasons for a revisable judgment; analytical responsibility remains human.

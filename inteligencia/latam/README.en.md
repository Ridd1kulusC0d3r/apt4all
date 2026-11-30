# Brazil–LATAM: evidence-led intelligence

[Português](README.md) · [Full research notebook, Portuguese](CADERNO.md) · [Innovation proposals](INNOVATION.en.md) · [Campaigns](../../campanhas/README.en.md)

**Editorial review: 2026-11-29 · TLP:CLEAR · Status: documentary research and investigation agenda.**

This module brings together Brazilian research, its Latin American expansion and 19 investigation questions. It supports defensive decisions while exposing uncertainty. An open case does not establish attribution, current activity or a completed investigation.

## Delivered scope

The Portuguese notebook contains 24 main chapters, historical annexes and reference families S01–S47, R1–R6 and N01–N18. Different identifiers may refer to the same publication: these are not independent-source counts. This English guide summarizes the scope and case portfolio; it is not a complete translation of the notebook. The guide and innovation roadmap are available in both languages and in the site's document reader. The full notebook remains Markdown in the repository.

The Atlas still uses its existing generation pipeline. This contribution does not change country labels, aliases, scores, IOCs or detection rules. The evidence graph and attribution stress test are proposals, not deployed features.

## Case portfolio

Priorities in the notebook are editorial choices for particular audiences, not a universal risk ranking. Set the recipient, observation window and decision before collecting more information.

| Case | Core question | Evidence in the notebook |
|---|---|---|
| LATAM-001 · JanelaRAT | Do Brazil–Mexico variants distinguish operators or configurations? | [Part III, C3; R1](CADERNO.md#anexo-carteira) |
| LATAM-002 · TA558 | What supports continuity after payload changes? | [Part III, C4; R2/R5](CADERNO.md#anexo-carteira) |
| LATAM-003 · BlindEagle | Do Portuguese-language links reflect collaboration, suppliers or reuse? | [Chapter 4; S42/N02](CADERNO.md#m04) |
| LATAM-004 · FamousSparrow | Which regional government exposure is documented? | [Chapter 4; S44/N01](CADERNO.md#m04) |
| LATAM-005 · NGate | Which fraud mechanism is demonstrated and what telemetry is missing? | [Chapter 7; N03](CADERNO.md#m07) |
| LATAM-006 · Mexico–Colombia extortion | Shared operator or converging methods? | [Chapter 7; N04](CADERNO.md#m07) |
| LATAM-007 · Exilware/BraZetsu | Which supplier–customer relationships have evidence? | [Chapter 7; S03/N11](CADERNO.md#m07) |
| LATAM-008 · SAMBA/Malteiro/UNC5176 | Aliases, overlapping scopes or different operators? | [Chapter 6; S04–S07](CADERNO.md#m06) |
| LATAM-009 · PLUMP/BREEZE | Where does access supply end and financial intrusion begin? | [Chapter 6; S01–S02](CADERNO.md#m06) |
| LATAM-010 · Pegasus in Mexico | Does forensics establish the product, operator or sponsor? | [Chapter 7; N07](CADERNO.md#m07) |
| LATAM-011 · Costa Rica 2022 | Which dependencies amplified service disruption? | [Chapter 7; N10](CADERNO.md#m07) |
| LATAM-012 · Grandoreiro | Did the family, distributor or operator persist after 2024? | [Chapter 18; S14–S16/N12–N14](CADERNO.md#m18) |
| LATAM-013 · Prilex | How can product, operation, affiliate and imitation be separated? | [Chapter 6; S12–S13](CADERNO.md#m06) |
| LATAM-014 · Mobile | Which labels identify families, variants or operations? | [Chapter 6; S30–S33/N03](CADERNO.md#m06) |
| LATAM-015 · Hacktivism | Which effects are independently confirmed beyond claims? | [Chapter 7 and Part II, B5](CADERNO.md#m07) |
| LATAM-016 · Machete/Poseidon | Is continuity demonstrated beyond historical reports? | [Chapter 6; S20/S43](CADERNO.md#m06) |
| LATAM-017 · Careto | What supports operational continuity? | [Chapter 19; N15](CADERNO.md#m19) |
| LATAM-018 · Zanubis | Does Peruvian specialization distinguish development from distribution? | [Chapter 19; N16](CADERNO.md#m19) |
| LATAM-019 · iServer/Kaerb | Which functions were investigated, disrupted and adjudicated? | [Chapter 19; N17–N18](CADERNO.md#m19) |

## Interpretation rules

1. Keep personas, clusters, campaigns, malware, services, infrastructure and victims distinct. A shared tool does not establish shared identity.
2. Separate nationality, operational base, language, hosting, target and jurisdiction. Targeting Brazil does not establish Brazilian origin.
3. Record publication, observation interval and editorial review separately. Reviewing a 2019 campaign in 2026 does not make it current.
4. Assess individual claims, including scope, caveats and justified confidence. Publisher reputation does not validate every inference.
5. Trace original observations. Republishing a report does not provide independent corroboration.
6. Negative evidence requires a documented collection method, coverage and time window. Lack of observation does not establish inactivity.
7. Leak-site claims, attempts, samples, devices and incidents are different units. Preserve unresolved discrepancies.
8. Publish relevant public evidence without inferred civil identities, victim data, credentials or infrastructure for exploitation.

## Starting an investigation

Choose a case and write three competing hypotheses. For each item of evidence, record its original source, locator and limits. Choose the next collection step for its ability to distinguish hypotheses and change a decision. Use the [learning-path templates](../../trilha/README.en.md), including the [ACH matrix, Portuguese](../../trilha/modelos/matriz-ach.md).

End the first round with a note containing the judgment, alternatives, justified confidence, limitations, defensive action and revision trigger. Insufficient attribution is a valid result. Hunting hypotheses require validation against the environment's actual telemetry before becoming detections.

## Provenance and maintenance

The notebook consolidates research from October 30 and November 10, 12, 28 and 29, 2026. Part I identifies updates while retaining historical annexes. Its original Atlas audit concerns commit `a87ca1fed26234841d14265a563aba767da8e44d`, not a continuously refreshed audit. This integration was prepared against `83beb15ee4e089240f0cb5e6c84ef1c0c7f4ff18`.

Recounting `docs/atlas/atores.json` at this base confirmed 1,355 records, including 11 labeled `pais=BR`. These are catalog labels, not independently established nationalities.

Publication does not represent a new complete review of every source. Access limitations and unresolved attribution remain documented. Future corrections should identify the claim, source, period and reason. Alias corrections follow [CONTRIBUTING.en.md](../../CONTRIBUTING.en.md); do not edit generated Atlas JSON.

Coverage varies by country and sector. This is a research portfolio, not an exhaustive regional threat inventory. Original project text is under [CC BY 4.0](../../LICENSE-CONTEUDO.md). Third-party materials retain their authors' rights; reports and samples are not mirrored.

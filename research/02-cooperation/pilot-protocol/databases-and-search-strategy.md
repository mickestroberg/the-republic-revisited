# Databases and Search Strategy

**Status: Pilot protocol — no empirical research begun**

## No-search status

No database has been queried for Phase II. The databases and query forms below are planned. Exact platform translations, dates, filters, and result counts may be recorded only after the protocol gate is merged and launch is authorised.

## Planned core databases

Pilot A should use a deliberately multidisciplinary core:

| Database or platform | Planned role | Boundary |
|---|---|---|
| PsycINFO | Psychological constructs, experimental and developmental work | Do not allow laboratory vocabulary to define institutional cooperation. |
| EconLit | Repeated interaction, commitment, trust, incentives, and experimental economics | Do not reduce cooperation to game outcomes or monetary contribution. |
| Scopus | Cross-disciplinary citation and field coverage | Broad retrieval requires strict query blocks and screening. |
| Web of Science Core Collection | Cross-disciplinary indexing and forward citation support | Record collection and coverage dates precisely. |
| Sociological Abstracts or SocINDEX | Relational, organisational, institutional, and power-sensitive studies | Platform availability must be confirmed before launch. |

## Planned supplementary sources

Use only when a frozen question requires them:

- HeinOnline or a comparable legal index for institutional obligation, contestability, and accountability;
- Business Source or ABI/INFORM for organisational commitment and institutional practice;
- Anthropology Plus or AnthroSource for ethnographic and cross-cultural coverage;
- PubMed for relevant health, trust, or institutional-cooperation contexts;
- ProQuest Dissertations & Theses or discipline-specific repositories for publication-bias checks;
- Crossref or OpenAlex for bibliographic verification and citation discovery, not as substitutes for quality appraisal.

Database substitution must be documented if access differs from the plan.

## Search construction

Queries must combine three blocks:

1. **relation or contribution block** — cooperation, coordinated contribution, conditional cooperation, reciprocity, commitment, or trust as appropriate;
2. **mechanism block** — repeated interaction, assurance, promise, contract, verification, vulnerability, trustworthiness, exit, or institutional obligation;
3. **context or outcome block** — contribution, continuation, withdrawal, compliance, institution, organisation, field setting, or another exact-question term.

Do not require every synonym in one query. Separate query families should preserve construct boundaries and be mapped to exact questions.

## Planned Pilot A base forms

The following are protocol-level base forms, not executed queries:

```text
(cooperat* OR "coordinated contribution" OR "conditional contribution" OR reciproc*)
AND (repeat* OR commitment OR promise* OR assurance OR verification OR exit)
AND (contribut* OR continu* OR withdraw* OR compliance)
```

```text
(trust OR trustworthiness OR reliance OR vulnerability)
AND (commitment OR assurance OR verification OR "repeated interaction" OR exit)
AND (cooperat* OR contribut* OR compliance)
```

```text
(institution* AND (reciproc* OR obligation OR accountability))
AND (justification OR transparency OR contestability OR influence OR information OR burden* OR corrigib*)
AND (contribut* OR compliance OR participation OR tax* OR regulation)
```

Before use, each form must be translated to platform syntax, tested for construct contamination without treating the test as a final search, versioned, and approved in the readiness gate.

## Query versioning

Every future search log must record:

- database and platform;
- exact query string;
- query version;
- search date;
- database coverage date;
- filters and language restrictions;
- document-type restrictions;
- result count;
- deduplication process;
- and deviations.

Where a query changes materially, retain both versions. Never overwrite an earlier query.

## Screening strategy

If authorised, screening should proceed through:

1. deduplication;
2. title and abstract screening;
3. full-text eligibility;
4. source-priority classification;
5. citation chaining;
6. targeted gap searching only under an expansion rule;
7. and documented stopping assessment.

Principal exclusion reasons must be pre-coded from [`inclusion-exclusion.md`](inclusion-exclusion.md).

## Citation chaining

Backward and forward citation searches should be recorded separately. Landmark inclusion must not bypass appraisal. Citation chaining may identify vocabulary gaps but cannot silently redefine the pilot.

## Grey literature

Grey-literature activity is targeted to replication challenges, null results, working papers in fast-moving areas, and publication-bias assessment. It must be logged and appraised; it is not a route to fill a preferred conclusion.

## Search launch prohibition

No planned query may be executed as Phase II research until the protocol is reviewed, founder approval is recorded, the protocol is merged, and the readiness checklist is assessed.

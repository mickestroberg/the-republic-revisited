# Pilot A Planned Queries

Status: Pilot A protocol — no empirical research begun

No query in this document has been executed. Syntax is a prospective translation based on official platform documentation. Technical compatibility must be confirmed before query freeze without beginning the Pilot A review.

## Shared rules

- **Version:** `draft-1`; a launch version will be frozen after founder review.
- **Planned coverage:** database inception through the future execution date.
- **Planned filters:** no open-access filter and no silent language filter at discovery. Document-type or date filters may be added only through the frozen version and preserved as deviations if later changed.
- **Status for every row:** **Planned query — not executed**.
- OpenAlex strings specify a planned Works `search` value.
- Crossref strings specify a planned `query.bibliographic` value.
- PubMed strings use planned title/abstract fields.
- Europe PMC strings use a planned title/abstract field translation.

## PQ-01 — Reciprocity and conditional cooperation

Purpose: discover records directly addressing reciprocal or conditionally cooperative contribution.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-01-OA | OpenAlex Works search, draft-1 | `search="reciprocity conditional cooperation conditional contribution"` | Shared rules | Semantic search may broaden beyond behavioural contribution | Planned query — not executed |
| PA-PQ-01-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=reciprocity conditional cooperation conditional contribution` | Shared rules | Term relevance depends on deposited metadata | Planned query — not executed |
| PA-PQ-01-PM | PubMed fielded query, draft-1 | `(reciprocity[Title/Abstract] OR "conditional cooperation"[Title/Abstract] OR "conditional contribution"[Title/Abstract])` | Shared rules | Domain coverage may omit economics, organisational studies, and political science | Planned query — not executed |
| PA-PQ-01-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:(reciprocity OR "conditional cooperation" OR "conditional contribution")` | Shared rules | Life-science emphasis and field syntax require technical confirmation | Planned query — not executed |

## PQ-02 — Repeated interaction

Purpose: distinguish one-shot from repeated, finite, indefinite, or future-interaction conditions.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-02-OA | OpenAlex Works search, draft-1 | `search="repeated interaction future interaction relationship duration cooperation"` | Shared rules | May retrieve broad relationship or repeated-game literature without measured contribution | Planned query — not executed |
| PA-PQ-02-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=repeated interaction future interaction relationship duration cooperation` | Shared rules | Boolean relationships are not assumed in this term query | Planned query — not executed |
| PA-PQ-02-PM | PubMed fielded query, draft-1 | `(("repeated interaction"[Title/Abstract] OR "future interaction"[Title/Abstract] OR "relationship duration"[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules | Truncation and field behaviour require technical confirmation before freeze | Planned query — not executed |
| PA-PQ-02-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:(("repeated interaction" OR "future interaction" OR "relationship duration") AND cooperat*)` | Shared rules | Field wildcard behaviour requires technical confirmation | Planned query — not executed |

## PQ-03 — Commitment and assurance

Purpose: discover studies of promises, credible commitment, costly commitment, and assurance before breach.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-03-OA | OpenAlex Works search, draft-1 | `search="promise commitment assurance credible commitment cooperation"` | Shared rules | Commitment may refer to organisational attachment or clinical adherence | Planned query — not executed |
| PA-PQ-03-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=promise commitment assurance credible commitment cooperation` | Shared rules | Sparse abstracts can make meaning ambiguous | Planned query — not executed |
| PA-PQ-03-PM | PubMed fielded query, draft-1 | `((promise*[Title/Abstract] OR commitment[Title/Abstract] OR assurance[Title/Abstract] OR "credible commitment"[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules | Clinical commitment usage may dominate | Planned query — not executed |
| PA-PQ-03-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:((promise* OR commitment OR assurance OR "credible commitment") AND cooperat*)` | Shared rules | Domain and wildcard limitations require confirmation | Planned query — not executed |

## PQ-04 — Trust calibration and trustworthiness

Purpose: distinguish willingness to rely from evidence about competence, integrity, benevolence, accountability, and warranted distrust.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-04-OA | OpenAlex Works search, draft-1 | `search="trust calibration trustworthiness reliance verification competence integrity benevolence accountability"` | Shared rules | Trust calibration is not used consistently across disciplines | Planned query — not executed |
| PA-PQ-04-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=trust calibration trustworthiness reliance verification competence integrity benevolence accountability` | Shared rules | Broad terms may reduce precision | Planned query — not executed |
| PA-PQ-04-PM | PubMed fielded query, draft-1 | `((trust[Title/Abstract] OR trustworthiness[Title/Abstract] OR reliance[Title/Abstract]) AND (calibrat*[Title/Abstract] OR verif*[Title/Abstract] OR competence[Title/Abstract] OR integrity[Title/Abstract] OR benevolence[Title/Abstract] OR accountability[Title/Abstract]))` | Shared rules | Health-care trust may dominate and require setting classification | Planned query — not executed |
| PA-PQ-04-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:((trust OR trustworthiness OR reliance) AND (calibrat* OR verif* OR competence OR integrity OR benevolence OR accountability))` | Shared rules | Field wildcard behaviour requires confirmation | Planned query — not executed |

## PQ-05 — Institutional settings

Purpose: identify evidence in formal institutions and distinguish interpersonal from institutional targets.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-05-OA | OpenAlex Works search, draft-1 | `search="institutional trust reciprocity commitment accountability coordinated contribution"` | Shared rules | May retrieve conceptual commentary without empirical study | Planned query — not executed |
| PA-PQ-05-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=institutional trust reciprocity commitment accountability coordinated contribution` | Shared rules | Institutional terminology is heterogeneous | Planned query — not executed |
| PA-PQ-05-PM | PubMed fielded query, draft-1 | `((institution*[Title/Abstract] OR organisation*[Title/Abstract] OR organization*[Title/Abstract]) AND (reciproc*[Title/Abstract] OR commitment[Title/Abstract] OR "institutional trust"[Title/Abstract]) AND (accountab*[Title/Abstract] OR contribut*[Title/Abstract] OR cooperat*[Title/Abstract]))` | Shared rules | Truncation and field behaviour require confirmation | Planned query — not executed |
| PA-PQ-05-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:((institution* OR organisation* OR organization*) AND (reciproc* OR commitment OR "institutional trust") AND (accountab* OR contribut* OR cooperat*))` | Shared rules | Institutional studies may be weakly covered | Planned query — not executed |

## PQ-06 — Field and organisational evidence

Purpose: supplement laboratory paradigms with field, workplace, organisational, and naturally occurring settings.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-06-OA | OpenAlex Works search, draft-1 | `search="field study organisational organizational reciprocity commitment trust cooperation"` | Shared rules | “Field” may be used in unrelated senses | Planned query — not executed |
| PA-PQ-06-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=field study organisational organizational reciprocity commitment trust cooperation` | Shared rules | Study setting may be absent from metadata | Planned query — not executed |
| PA-PQ-06-PM | PubMed fielded query, draft-1 | `(("field study"[Title/Abstract] OR workplace[Title/Abstract] OR organisation*[Title/Abstract] OR organization*[Title/Abstract]) AND (reciproc*[Title/Abstract] OR commitment[Title/Abstract] OR trust[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules | Occupational and health settings may dominate | Planned query — not executed |
| PA-PQ-06-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:(("field study" OR workplace OR organisation* OR organization*) AND (reciproc* OR commitment OR trust) AND cooperat*)` | Shared rules | Field syntax and domain limitations require confirmation | Planned query — not executed |

## PQ-07 — Cultural and developmental variation

Purpose: identify variation by age, development, culture, society, and comparative setting without presuming measurement equivalence.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-07-OA | OpenAlex Works search, draft-1 | `search="development cross-cultural cultural variation reciprocity commitment trust cooperation"` | Shared rules | Cultural labels may be broad and measurement equivalence may be unreported | Planned query — not executed |
| PA-PQ-07-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=development cross-cultural cultural variation reciprocity commitment trust cooperation` | Shared rules | Age and cultural sampling may be absent from metadata | Planned query — not executed |
| PA-PQ-07-PM | PubMed fielded query, draft-1 | `((develop*[Title/Abstract] OR child*[Title/Abstract] OR adolescen*[Title/Abstract] OR "cross-cultural"[Title/Abstract] OR "cultural variation"[Title/Abstract]) AND (reciproc*[Title/Abstract] OR commitment[Title/Abstract] OR trust[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules | Adult cross-cultural field evidence outside health indexes may be missed | Planned query — not executed |
| PA-PQ-07-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:((develop* OR child* OR adolescen* OR "cross-cultural" OR "cultural variation") AND (reciproc* OR commitment OR trust) AND cooperat*)` | Shared rules | Field wildcard behaviour and domain coverage require confirmation | Planned query — not executed |

## PQ-08 — Reviews, meta-analyses, and replication

Purpose: locate major evidence syntheses, replications, reanalyses, and robustness assessments.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-08-OA | OpenAlex Works search, draft-1 | `search="systematic review meta-analysis replication reanalysis reciprocity commitment trust cooperation"` | Shared rules; document type retained rather than assumed | Search terms do not guarantee review method or replication design | Planned query — not executed |
| PA-PQ-08-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=systematic review meta-analysis replication reanalysis reciprocity commitment trust cooperation` | Shared rules | Deposited type metadata is inconsistent | Planned query — not executed |
| PA-PQ-08-PM | PubMed fielded query, draft-1 | `(("systematic review"[Title/Abstract] OR meta-analy*[Title/Abstract] OR replicat*[Title/Abstract] OR reanaly*[Title/Abstract]) AND (reciproc*[Title/Abstract] OR commitment[Title/Abstract] OR trust[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules; publication-type filters considered only at freeze | Terminology may miss registered reports or multi-lab studies | Planned query — not executed |
| PA-PQ-08-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:(("systematic review" OR meta-analy* OR replicat* OR reanaly*) AND (reciproc* OR commitment OR trust) AND cooperat*)` | Shared rules | Preprint/publication pairs require careful deduplication | Planned query — not executed |

## PQ-09 — Challenges and contested interpretations

Purpose: seek limiting evidence, null results, alternative explanations, failed replications, and construct critiques.

| Query ID | Platform and syntax version | Exact planned string | Planned filters and coverage | Expected limitation | Status |
|---|---|---|---|---|---|
| PA-PQ-09-OA | OpenAlex Works search, draft-1 | `search="critique null result failed replication alternative explanation reciprocity commitment trust cooperation"` | Shared rules | Negative findings are inconsistently described and indexed | Planned query — not executed |
| PA-PQ-09-CR | Crossref REST `query.bibliographic`, draft-1 | `query.bibliographic=critique null result failed replication alternative explanation reciprocity commitment trust cooperation` | Shared rules | Publication bias and sparse metadata limit recall | Planned query — not executed |
| PA-PQ-09-PM | PubMed fielded query, draft-1 | `((critique[Title/Abstract] OR "null result"[Title/Abstract] OR "failed replication"[Title/Abstract] OR "alternative explanation"[Title/Abstract]) AND (reciproc*[Title/Abstract] OR commitment[Title/Abstract] OR trust[Title/Abstract]) AND cooperat*[Title/Abstract])` | Shared rules | Exact critique terms may have low recall | Planned query — not executed |
| PA-PQ-09-EP | Europe PMC fielded query, draft-1 | `TITLE_ABS:((critique OR "null result" OR "failed replication" OR "alternative explanation") AND (reciproc* OR commitment OR trust) AND cooperat*)` | Shared rules | Field terminology and domain coverage may miss disciplinary debates | Planned query — not executed |

## Revision conditions

A planned query may be revised before freeze when official syntax validation fails, a key disciplinary vocabulary is missing, a string exceeds a platform limit, or founder review narrows the pilot. After launch, any material change is a versioned protocol deviation. The original string is retained, and no result counts or relevance observations may be used to rewrite history.

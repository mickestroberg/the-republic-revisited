# Pilot A Precision-Test Plan and Execution Record

Status: Full-search protocol revision — full Pilot A search not begun

## Purpose

Precision testing evaluates whether proposed discipline-specific strings visibly retrieve the intended landscape. It is not the full search, systematic screening, source selection, evidence extraction, or claim formation.

Every execution in this document is labelled **PRECISION TEST — NOT FULL SEARCH**. Results remain outside the discovery source set and future full-search corpus.

## Budget

- Maximum two executions per disciplinary block per platform.
- Maximum twenty-five executions total.
- Fixed sample window: first ten relevance-ranked records unless a platform returns fewer.
- No pagination beyond the sample window.
- Retesting occurs only after a documented weakness or syntax problem.
- Comparative-living-systems executions: zero.

## Planned distribution

| Block | Initial platform | Second platform or bounded retest | Maximum planned executions |
|---|---|---|---:|
| 1 — Relationship responsiveness | OpenAlex | Crossref | 2 |
| 2 — Interdependence | OpenAlex | Crossref | 2 |
| 3 — Trust and assurance | OpenAlex | PubMed | 2 |
| 4 — Reciprocity and repetition | OpenAlex | Crossref | 2 |
| 5 — Commitment | OpenAlex | Crossref | 2 |
| 6 — Behavioural economics | OpenAlex | Crossref | 2 |
| 7 — Developmental responsiveness | PubMed | Europe PMC | 2 |
| 8 — Small groups and teams | OpenAlex | Crossref | 2 |
| 9 — Communicative response | OpenAlex | Crossref | 2 |
| **Total planned** |  |  | **18** |

## Record fields

Each execution records:

- precision-test ID and label;
- discipline block;
- platform;
- exact query and request parameters;
- UTC execution timestamp;
- filters;
- platform-reported result count;
- titles and persistent identifiers in the first sampled window;
- approximate relevance proportion based only on the fixed window;
- dominant false positives;
- obvious missing terminology;
- syntax or API problems; and
- recommended revision or freeze disposition.

Approximate relevance is a query-behaviour judgement, not source screening or evidence status.

## Special checks

Testing must make visible:

- clinical dominance of `social responsiveness`;
- broad semantic noise in OpenAlex;
- broad Crossref counts;
- differences between `responsiveness` and `responsivity`;
- overlap between relationship-science and developmental terminology;
- trust results concerning institutions or technology rather than human interaction;
- commitment results concerning medicine, employees, or technical systems; and
- Habermasian terminology retrieving theory rather than empirical work.

## Execution ledger

The bounded stage used all **25** permitted executions. The complete [precision-test log](precision-test-log.md) distinguishes usable sampled windows from two early logging failures. No entry authorises later full-search execution.

| Executions | Blocks | Outcome |
|---|---|---|
| PA-PT-01--06 | 1--3 | Requests executed; local serialization failed before the response record was retained |
| PA-PT-07--12 | 1--3 | Exact reruns executed; direct output exceeded the retained response window |
| PA-PT-13--24 | 4--9 | Counts and sampled windows retained |
| PA-PT-25 | 9 | Bounded revision test retained; precision remained weak |

The first twelve executions remain charged to the budget. Their missing response fields are marked `unavailable`; they have not been reconstructed or silently rerun. This deviation prevents the review from treating blocks 1--3 as fully auditable precision tests, even though their syntax executed and discovery records independently show the relevant vocabularies.

# Pilot A Full-Search Query Freeze Record

Status: Full-search protocol revision — full Pilot A search not begun

## Freeze meaning

This is a **draft query freeze**, not a search launch. Every entry preserves an exact future query and carries the required status **Frozen — authorised for future execution, not yet executed as full search**. PR #11 remains draft, explicit founder launch authorisation is absent, and the readiness review identifies a bounded precision-log remediation.

Frozen queries must later be copied unchanged into contemporaneous full-search logs. Any alteration requires a dated protocol amendment that preserves this version.

Freeze date: 2026-08-07.

## Frozen queries

### PA-FQ-B1-OA — relationship science

- Discipline block: 1 — relationship science and interpersonal responsiveness
- Platform: OpenAlex
- Exact syntax: `search="perceived partner responsiveness" relationship dyad`
- Filters: human actors; scholarly works; coverage dates unrestricted; full-text status not used as a discovery filter
- Rationale: targets the established relationship-science phrase without making `responsiveness` universal.
- Known limitations: likely privileges close adult relationships and English-language terminology.
- Precision-test reference: PA-PT-01 and PA-PT-07; response windows unavailable because of the recorded logging deviation.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B1-CR — relationship-science metadata

- Discipline block: 1
- Platform: Crossref
- Exact syntax: `query.bibliographic=perceived partner responsiveness relationship dyadic`
- Filters: later full search will preserve type and date parameters in its contemporaneous log
- Rationale: provides a reproducible bibliographic complement and DOI resolution path.
- Known limitations: Crossref matching is broad; it is not expected to define the corpus alone.
- Precision-test reference: PA-PT-02 and PA-PT-08; response windows unavailable.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B2-OA — interdependence theory

- Discipline block: 2 — interdependence theory and social psychology
- Platform: OpenAlex
- Exact syntax: `search="interdependence theory" interpersonal relationships transformation motivation`
- Filters: human social research; coverage dates unrestricted
- Rationale: anchors objective and perceived interdependence in a bounded theoretical vocabulary.
- Known limitations: may favour one theoretical tradition and adult dyads.
- Precision-test reference: PA-PT-03 and PA-PT-09; response windows unavailable.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B2-CR — interdependence bibliography

- Discipline block: 2
- Platform: Crossref
- Exact syntax: `query.bibliographic=interdependence theory interpersonal relationships Rusbult Van Lange`
- Filters: none beyond later logged type/date parameters
- Rationale: provides bibliographic and cited-work discovery around known terminology without treating named authors as evidence.
- Known limitations: author seeding can reinforce citation-network bias.
- Precision-test reference: PA-PT-04 and PA-PT-10; response windows unavailable.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B3-OA — relational trust

- Discipline block: 3 — trust, assurance, and vulnerability
- Platform: OpenAlex
- Exact syntax: `search="interpersonal trust" vulnerability reliance trustworthiness human relationships`
- Filters: exclude obvious automation, artificial-intelligence, and robot records during screening rather than through an opaque semantic filter
- Rationale: separates willingness to rely from evidence about trustworthiness.
- Known limitations: institutional and technological meanings can remain; assurance vocabulary may be sparse.
- Precision-test reference: PA-PT-05 and PA-PT-11; response windows unavailable.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B3-PM — relational trust in PubMed

- Discipline block: 3
- Platform: PubMed
- Exact syntax: `(("interpersonal trust"[Title/Abstract] OR trustworthiness[Title/Abstract] OR reliance[Title/Abstract]) AND (vulnerability[Title/Abstract] OR assurance[Title/Abstract]) AND humans[MeSH Terms]) NOT (automation[Title/Abstract] OR "artificial intelligence"[Title/Abstract] OR robot*[Title/Abstract])`
- Filters: `retmode=json`; future pagination and coverage-date parameters must be logged
- Rationale: tests the biomedical and behavioural intersection while excluding known technological noise.
- Known limitations: PubMed coverage is not representative of relationship science or economics.
- Precision-test reference: PA-PT-06 and PA-PT-12; response windows unavailable.
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B4-OA — reciprocity and repetition

- Discipline block: 4 — reciprocity and repeated interaction
- Platform: OpenAlex
- Exact syntax: `search="direct reciprocity" "conditional cooperation" "repeated interaction" human cooperation`
- Filters: human evidence retained through screening; no access filter
- Rationale: produced a concentrated sample spanning conditional cooperation and repeated interaction.
- Known limitations: may overrepresent formal games and network models; indirect and generalised reciprocity require later citation and construct checks.
- Precision-test reference: PA-PT-13
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B5-OA — relationship commitment

- Discipline block: 5 — commitment and relational maintenance
- Platform: OpenAlex
- Exact syntax: `search="relationship commitment" "investment model" alternatives satisfaction`
- Filters: actor and relationship type classified during screening
- Rationale: retrieves a coherent adult-dyad commitment literature and makes alternatives visible.
- Known limitations: consumer-brand and applied investment-model uses require exclusion or separate classification; credible commitments outside close relationships need other blocks.
- Precision-test reference: PA-PT-15
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B6-OA — repeated social dilemmas

- Discipline block: 6 — behavioural and experimental economics
- Platform: OpenAlex
- Exact syntax: `search="repeated prisoners dilemma" human experiment cooperation communication`
- Filters: humans; actor stratum and one-shot/repeated status classified during screening
- Rationale: visibly retrieves experiments involving repeated interaction and communication.
- Known limitations: approximate precision was 4/10; information cascades, AI agents, and broad collective action remain. This query must not dominate the pilot.
- Precision-test reference: PA-PT-17
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B7-PM — developmental dyads

- Discipline block: 7 — developmental responsiveness and attunement
- Platform: PubMed
- Exact syntax: `(caregiver responsiveness[Title/Abstract] OR maternal responsiveness[Title/Abstract] OR developmental attunement[Title/Abstract]) AND (infant[Title/Abstract] OR child[Title/Abstract]) NOT autism[Title/Abstract]`
- Filters: human developmental evidence; future dates logged prospectively
- Rationale: preserves a reproducible developmental-dyad entry point while excluding the known clinical dominance of social-responsiveness scales.
- Known limitations: clinical and intervention noise remains; paternal, child-to-caregiver, synchrony, and contingent-response terms may be missed.
- Precision-test reference: PA-PT-19
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B7-EPMC — developmental open-full-text complement

- Discipline block: 7
- Platform: Europe PMC
- Exact syntax: `TITLE_ABS:("caregiver responsiveness" OR "maternal responsiveness" OR "developmental attunement") AND TITLE_ABS:(infant OR child) NOT TITLE_ABS:autism`
- Filters: future request uses explicit cursor/page parameters; open-full-text status recorded but not required for identification
- Rationale: returned a strongly topical window and provides lawful retrieval routes.
- Known limitations: duplicate versions and preprints require explicit version deduplication.
- Precision-test reference: PA-PT-20
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B8-OA — small-group interdependence

- Discipline block: 8 — small-group and organisational interaction
- Platform: OpenAlex
- Exact syntax: `search="task interdependence" "team cooperation" "mutual adjustment"`
- Filters: human small groups and teams; exclude purely technical systems during screening
- Rationale: uses terminology exposed by PA-PT-22 to replace the overly restrictive phrase in PA-PT-21.
- Known limitations: this revised exact string has **not** received a retained precision test because the 25-execution cap was exhausted. It is a frozen candidate, not a launch-ready query.
- Precision-test reference: PA-PT-21 (superseded phrase) and PA-PT-22 (terminology source)
- Status: **Frozen — authorised for future execution, not yet executed as full search**

### PA-FQ-B9-OA — secondary communicative lens

- Discipline block: 9 — communicative, reason-oriented, and political responsiveness
- Platform: OpenAlex
- Exact syntax: `search="communicative responsiveness" reasons deliberation political interaction Habermas`
- Filters: conceptual and empirical status classified separately; no claim formation from conceptual records
- Rationale: preserves a narrow conceptual bridge for asking what an actor responds to.
- Known limitations: only two results appeared; evidence was primarily conceptual/institutional. PA-PT-25 showed that a broader revision increased noise. This query cannot define the empirical taxonomy.
- Precision-test reference: PA-PT-23 and PA-PT-25
- Status: **Frozen — authorised for future execution, not yet executed as full search**

## Freeze count and exclusions

Frozen query count: **13**.

The following tested strings are superseded or excluded from the frozen set:

- PA-PT-14, PA-PT-16, PA-PT-18, PA-PT-22, and PA-PT-24: Crossref matching was too broad for corpus definition; Crossref remains a resolver and targeted metadata source.
- PA-PT-21: exact phrase caused severe recall loss.
- PA-PT-25: revision increased semantic noise without locating a stable empirical construct.

## Unresolved freeze condition

The strings are preserved against silent editing, but the set is **not ready to launch**. One bounded, separately authorised remediation must capture auditable sample windows for blocks 1--3 and test PA-FQ-B8-OA. The current task cannot do so because all 25 permitted endpoint executions have been used. Explicit founder authorisation remains absent.

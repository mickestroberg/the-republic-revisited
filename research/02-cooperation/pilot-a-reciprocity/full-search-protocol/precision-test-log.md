# Pilot A Precision-Test Log

Status: Full-search protocol revision — full Pilot A search not begun

Every entry is labelled **PRECISION TEST — NOT FULL SEARCH**. The tests sampled retrieval behaviour only. No result entered the discovery set, screening flow, source records, or evidence synthesis.

## Method and budget

- Execution date: 2026-08-07.
- Fixed sample: first ten relevance-ranked results, or all results when fewer were returned.
- Pagination: none.
- Total endpoint executions: **25 of 25**.
- Comparative-living-systems executions: **zero**.
- Relevance estimates below concern topical query behaviour, not study eligibility or evidential quality.

## Logging deviation: PA-PT-01--12

The first batch executed six endpoint requests, but a local PowerShell serialization error occurred before response fields were retained. The exact six queries were rerun once. The reruns completed, but their combined direct output exceeded the retained tool-output window. All twelve executions remain charged to the budget. Counts, sampled titles, per-request timestamps, and relevance estimates are therefore `unavailable`; nothing has been reconstructed from memory.

The first batch ended no later than `2026-08-07T15:23:27.8814644Z`. Exact per-request timestamps for PA-PT-01--12 are unavailable. This is a protocol deviation and a blocker to claiming fully auditable precision testing for blocks 1--3.

| ID | Label | Block | Platform | Exact query | Filters | Retained outcome |
|---|---|---|---|---|---|---|
| PA-PT-01 | PRECISION TEST — NOT FULL SEARCH | 1 | OpenAlex | `"perceived partner responsiveness" relationship dyad` | `per-page=10` | Response not retained |
| PA-PT-02 | PRECISION TEST — NOT FULL SEARCH | 1 | Crossref | `perceived partner responsiveness relationship dyadic` | `rows=10` | Response not retained |
| PA-PT-03 | PRECISION TEST — NOT FULL SEARCH | 2 | OpenAlex | `"interdependence theory" interpersonal relationships transformation motivation` | `per-page=10` | Response not retained |
| PA-PT-04 | PRECISION TEST — NOT FULL SEARCH | 2 | Crossref | `interdependence theory interpersonal relationships Rusbult Van Lange` | `rows=10` | Response not retained |
| PA-PT-05 | PRECISION TEST — NOT FULL SEARCH | 3 | OpenAlex | `"interpersonal trust" vulnerability reliance trustworthiness human relationships` | `per-page=10` | Response not retained |
| PA-PT-06 | PRECISION TEST — NOT FULL SEARCH | 3 | PubMed | `(("interpersonal trust"[Title/Abstract] OR trustworthiness[Title/Abstract] OR reliance[Title/Abstract]) AND (vulnerability[Title/Abstract] OR assurance[Title/Abstract]) AND humans[MeSH Terms]) NOT (automation[Title/Abstract] OR "artificial intelligence"[Title/Abstract] OR robot*[Title/Abstract])` | `retmax=10` | Response not retained |
| PA-PT-07 | PRECISION TEST — NOT FULL SEARCH | 1 | OpenAlex | Same as PA-PT-01 | `per-page=10` | Rerun completed; response window unavailable |
| PA-PT-08 | PRECISION TEST — NOT FULL SEARCH | 1 | Crossref | Same as PA-PT-02 | `rows=10` | Rerun completed; response window unavailable |
| PA-PT-09 | PRECISION TEST — NOT FULL SEARCH | 2 | OpenAlex | Same as PA-PT-03 | `per-page=10` | Rerun completed; response window unavailable |
| PA-PT-10 | PRECISION TEST — NOT FULL SEARCH | 2 | Crossref | Same as PA-PT-04 | `rows=10` | Rerun completed; response window unavailable |
| PA-PT-11 | PRECISION TEST — NOT FULL SEARCH | 3 | OpenAlex | Same as PA-PT-05 | `per-page=10` | Rerun completed; response window unavailable |
| PA-PT-12 | PRECISION TEST — NOT FULL SEARCH | 3 | PubMed | Same as PA-PT-06 | `retmax=10` | Rerun completed; response window unavailable |

## Retained execution summaries

### PA-PT-13 — block 4, OpenAlex

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:25:49.2339453Z`
- Exact query: `"direct reciprocity" "conditional cooperation" "repeated interaction" human cooperation`
- Filters: `per-page=10`
- Reported count: 107
- Approximate topical relevance: 9/10
- Dominant noise: network models and broad cooperation commentary adjacent to, but not necessarily measuring, reciprocal response.
- Missing terminology: indirect and generalised reciprocity; dyadic relationship language.
- Syntax/API issue: none observed.
- Disposition: retain as a bounded reciprocity query; add separate terms through other blocks rather than broadening this string.
- Sample window: *Reinforcement Learning Explains Conditional Cooperation and Its Moody Cousin*; *Static network structure can stabilize human cooperation*; *Comparing reactive and memory-one strategies of direct reciprocity*; *The good, the bad and the discriminator—Errors in direct and indirect reciprocity*; *Human Cooperation and the Crises of Climate Change, COVID-19, and Misinformation*; *Reinforcement learning accounts for moody conditional cooperation behavior: experimental results*; *Crosstalk in concurrent repeated games impedes direct reciprocity and requires stronger levels of forgiveness*; *Conditional cooperation with longer memory*; *The shadow of the future promotes cooperation in a repeated prisoner’s dilemma for children*; *Learning dynamics explains human behaviour in Prisoner's Dilemma on networks*.

### PA-PT-14 — block 4, Crossref

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:25:49.7720631Z`
- Exact query: `direct reciprocity conditional cooperation repeated interaction human experiment`
- Filters: `rows=10`
- Reported count: 4,634,784
- Approximate topical relevance: 4/10, before duplicate removal
- Dominant noise: robot studies, repeated review records, and Crossref's very broad bibliographic matching.
- Missing terminology: relationship duration and exit.
- Syntax/API issue: syntax worked; count is not a usable estimate of a bounded corpus.
- Disposition: do not freeze as a primary discovery query; retain Crossref for bibliographic resolution and targeted verification.
- Sample window: three versions of *Human-robot cooperation in economic games*; four review records for *Evolution of conditional cooperation in collective-risk social dilemma with repeated group interactions*; *Motives for Conditional Cooperation: Reciprocity, Trust and Fairness*; *The Importance of Reciprocity: Investigating Individual Differences Underlying Conditional Cooperation*; *Cumulative reciprocity can sustain cooperation in repeated social interactions*.

### PA-PT-15 — block 5, OpenAlex

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:25:50.7311051Z`
- Exact query: `"relationship commitment" "investment model" alternatives satisfaction`
- Filters: `per-page=10`
- Reported count: 727
- Approximate topical relevance: 6/10
- Dominant noise: consumer-brand, health-app, and adjacent applied uses of the investment model.
- Missing terminology: assurance, credible commitment, and non-romantic relationships.
- Syntax/API issue: none observed.
- Disposition: freeze for adult-dyad commitment, with scope flags rather than exclusions that would hide transfer problems.
- Sample window: *Investment Model, Equity, and Social Support Determinants of Relationship Commitment*; *Marginalized Relationships*; two longitudinal tests of relationship commitment and stability; *Attachment and the investment model*; consumer-brand, brand commitment, and app-usage studies; an abusive-dating-relationship study; *Avoidance motivation and relationship commitment*.

### PA-PT-16 — block 5, Crossref

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:04.1064244Z`
- Exact query: `relationship commitment investment model alternatives satisfaction`
- Filters: `rows=10`
- Reported count: 4,325,054
- Approximate topical relevance: 5/10
- Dominant noise: organisational commitment, franchising, consumer relations, and broad Crossref matching.
- Missing terminology: credible commitment and assurance.
- Syntax/API issue: syntax worked; reported count is semantically unbounded.
- Disposition: do not freeze as a primary discovery query.
- Sample window: *The Investment Model Scale*; past-dating solidarity; consumer-brand commitment; franchisee loyalty; organisational support and commitment; expected relationship satisfaction; job characteristics and commitment; dyadic friendships; job commitment and turnover; partner gender and relationship commitment.

### PA-PT-17 — block 6, OpenAlex

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:04.6724228Z`
- Exact query: `"repeated prisoners dilemma" human experiment cooperation communication`
- Filters: `per-page=10`
- Reported count: 341
- Approximate topical relevance: 4/10
- Dominant noise: general collective-action work, information cascades, AI-agent studies, and studies whose primary mechanism is not repeated interaction.
- Missing terminology: indefinite repetition, continuation probability, beliefs, and one-shot comparison.
- Syntax/API issue: apostrophe-free spelling retrieved both relevant and broad semantic matches.
- Disposition: revise before freeze to include indefinite repetition and experimental-design terms.
- Sample window: *Divide and Conquer*; high-school cooperation; informational cascades; team discussion in indefinitely repeated Prisoner's Dilemma; machine psychology; ethnic diversity and public goods; collective action; multi-agent learning; cryptomarket reputation; ostracism and public goods.

### PA-PT-18 — block 6, Crossref

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:05.0814225Z`
- Exact query: `social dilemma experiment human cooperation beliefs communication`
- Filters: `rows=10`
- Reported count: 7,899,973
- Approximate topical relevance: 9/10, before duplicate removal
- Dominant noise: duplicate records and studies outside reciprocity, commitment, or trust calibration.
- Missing terminology: repeated/one-shot contrast and power asymmetry.
- Syntax/API issue: syntax worked; result count again reflects broad matching.
- Disposition: use Crossref only for targeted bibliographic support, not corpus discovery.
- Sample window: human-computer Prisoner's Dilemma; social norms in collective-risk dilemmas; assortative matching; reputation; classroom simulation; climate beliefs; stochastic games; two versions of communication, commitment, and cooperation; selected-member communication.

### PA-PT-19 — block 7, PubMed

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:22.0070015Z`
- Exact query: `(caregiver responsiveness[Title/Abstract] OR maternal responsiveness[Title/Abstract] OR developmental attunement[Title/Abstract]) AND (infant[Title/Abstract] OR child[Title/Abstract]) NOT autism[Title/Abstract]`
- Filters: `retmax=10`
- Reported count: 376
- Approximate topical relevance: 5/10
- Dominant noise: clinical intervention, nursing, abuse, neonatal, and physiological-attunement records not centred on reciprocal interaction.
- Missing terminology: contingent responsiveness, dyadic synchrony, paternal responsiveness, and child responsiveness.
- Syntax/API issue: none observed.
- Disposition: revise the frozen PubMed string to separate caregiver response from broader clinical context; treat developmental evidence as its own stratum.
- Sample window: infant-mother biobehavioural synchrony; children's rights in nursing; early relational health interventions; preterm parenting intervention; caregiver responsiveness and maternal traits; rural Zimbabwe interaction and development; cross-species dyadic framework; child sexual abuse; infant-clinician relationship; infant social-stress EEG.

### PA-PT-20 — block 7, Europe PMC

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:22.7980678Z`
- Exact query: `TITLE_ABS:("caregiver responsiveness" OR "maternal responsiveness" OR "developmental attunement") AND TITLE_ABS:(infant OR child) NOT TITLE_ABS:autism`
- Filters: `pageSize=10`
- Reported count: 296
- Approximate topical relevance: 10/10, with duplicate-version inflation
- Dominant noise: duplicate article/manuscript versions and mixed outcome emphasis.
- Missing terminology: paternal responsiveness, mutual regulation, and dyadic contingency.
- Syntax/API issue: none observed.
- Disposition: freeze with deduplication by DOI, PMID/PMCID, title, and version relation.
- Sample window: two versions of caregiver personality and responsiveness; Pakistan infant-development study; three versions of a Gambia contextual study; parental stress and responsiveness; arousal-contingent caregiving; maternal neural responsivity; rural Zimbabwe interaction and development.

### PA-PT-21 — block 8, OpenAlex

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:23.3413886Z`
- Exact query: `"team member responsiveness" interdependence cooperation organization`
- Filters: `per-page=10`
- Reported count: 1
- Approximate topical relevance: 1/1, but recall is visibly inadequate
- Dominant noise: none assessable from one record.
- Missing terminology: task interdependence, team cooperation, mutual adjustment, coordination, voice, and psychological safety.
- Syntax/API issue: exact phrase was too restrictive.
- Disposition: supersede; do not freeze this version.
- Sample window: *Out of sight – Out of trust? An analysis of the mediating role of communication frequency and quality in the relationship between workplace isolation and trust*.

### PA-PT-22 — block 8, Crossref

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:35.8147937Z`
- Exact query: `team member responsiveness interdependence cooperation organizational team`
- Filters: `rows=10`
- Reported count: 675,860
- Approximate topical relevance: 7/10
- Dominant noise: generic team composition and supplier/organisation records.
- Missing terminology: mutual adjustment, team voice, and small-group interaction.
- Syntax/API issue: broad count; the sample nevertheless exposed useful team-interdependence vocabulary.
- Disposition: use the terminology to create a bounded OpenAlex query; retain Crossref as resolver.
- Sample window: team conflict and effectiveness; team selection; teamwork preferences; task interdependence and team learning; team-member exchange; task conflict and identification; team composition; team attributes; supplier membership; Formula One team familiarity.

### PA-PT-23 — block 9, OpenAlex

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:36.4256896Z`
- Exact query: `"communicative responsiveness" reasons deliberation political interaction Habermas`
- Filters: `per-page=10`
- Reported count: 2
- Approximate topical relevance: 2/2 conceptually; empirical relevance unresolved
- Dominant noise: conceptual and institutional discussion rather than elementary interaction evidence.
- Missing terminology: reason-giving, deliberative responsiveness, mutual justification, dialogue, and response to evidence.
- Syntax/API issue: exact phrase plus `Habermas` was too narrow.
- Disposition: retain only as a secondary conceptual query; it must not determine the empirical taxonomy.
- Sample window: *Civil Society Involvement in the EU Regulations on GMOs*; *The Promise of Representative Democracy: Deliberative Responsiveness*.

### PA-PT-24 — block 9, Crossref

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:26:36.7936579Z`
- Exact query: `communicative responsiveness reasons deliberation political interaction Habermas`
- Filters: `rows=10`
- Reported count: 1,752,856
- Approximate topical relevance: 3/10 conceptually; no empirical proportion inferred
- Dominant noise: Habermasian theory, aesthetics, and generic political-process material.
- Missing terminology: empirically operationalised reason response and interpersonal dialogue.
- Syntax/API issue: broad Crossref matching made the count unusable.
- Disposition: do not freeze; Habermas remains a conceptual lens.
- Sample window: secular political deliberation; a political process model; communicative rationality; rationalisation of communicative interaction; strategic and communicative action; dialogic deliberation; Habermas and aesthetics; Adorno; communicative design; rational reconstruction of linguistic interaction.

### PA-PT-25 — block 9, OpenAlex revision

**PRECISION TEST — NOT FULL SEARCH**

- Timestamp: `2026-08-07T15:27:14.0244728Z`
- Exact query: `"deliberative responsiveness" reasons dialogue evidence political interaction`
- Filters: `per-page=10`
- Reported count: 9
- Approximate topical relevance: 3/9; elementary interaction relevance remained weak
- Dominant noise: broad democratic theory, institutional law, and unrelated title matches.
- Missing terminology: an established empirical construct joining reason-giving to reciprocal behavioural response.
- Syntax/API issue: none; construct availability, not syntax, is the main problem.
- Disposition: do not freeze as an empirical query. Preserve PA-PT-23 as a secondary conceptual query and withhold any unified communicative-responsiveness claim.
- Sample window: *Minimally Sufficient Deterrence*; corporations in global history; reflexive toleration; legal institutionalisation of public deliberation; Indigenous governments; democracy in court; an introduction; participatory democracy; health-technology reassessment.

## Cross-test findings

- `responsiveness` cannot serve as one database keyword: relationship, developmental, organisational, clinical, and political uses separate rapidly.
- `responsivity` appeared mainly in developmental, neural, or clinical contexts and should not be treated as a spelling substitute without block-specific justification.
- OpenAlex semantic search can recover strong topical clusters, but strict phrases can produce severe recall loss.
- Crossref result counts are too broad to define a corpus; its later role should emphasise DOI resolution, metadata verification, and narrowly seeded searches.
- Trust requires human, relational, and vulnerability terms plus negative controls for automation and technology.
- Commitment requires relationship or credible-commitment qualifiers; otherwise organisational, medical, consumer, and technical meanings dominate.
- Developmental responsiveness must remain a separate actor and construct stratum.
- Habermasian vocabulary primarily retrieved theoretical material and remains a secondary interpretive lens.

## Unresolved limitation

Blocks 1--3 lack retained sampled windows. The frozen strings for those blocks are therefore supported by discovery terminology and successful syntax execution, but not by a complete precision-test audit. The readiness review must preserve this limitation and require a post-merge, pre-launch remediation decision rather than treating the gap as resolved.

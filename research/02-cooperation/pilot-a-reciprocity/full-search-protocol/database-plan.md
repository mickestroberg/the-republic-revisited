# Pilot A Full-Search Database Plan

Status: Full-search protocol revision — full Pilot A search not begun

## Open discovery platforms

| Platform | Full-search role | Suitable blocks | Planned controls | Coverage limitations |
|---|---|---|---|---|
| OpenAlex | Primary cross-disciplinary discovery | 1–6, 8–9; selected developmental supplementation | Exact search string, type, date, language if used, page size, cursor, API behaviour, and export checksum | Semantic ranking can be noisy; abstract and field coverage vary; specialist indexing is incomplete |
| Crossref | Targeted bibliographic discovery, DOI verification, and metadata reconciliation | 1–2, 4–6, 8–9 | Narrow bibliographic terms; type filters; cursor pagination; never infer relevant field size from broad `total-results` | Metadata depends on deposits; relevance ranking and abstracts are inconsistent; broad counts are extremely loose |
| PubMed | Fielded human discovery for developmental, health, and asymmetric dyadic settings | 3 and 7 | Title/abstract fields, publication types where justified, human scope, exact ESearch/ESummary separation | Limited social-science reach; clinical terminology can dominate; indexing changes over time |
| Europe PMC | Biomedical and developmental supplement plus lawful full-text bridge | 3 and 7 | Fielded query, human context, result type, cursor, version relation, and explicit clinical exclusions | Life-science emphasis; preprint/version duplication; clinical “social responsiveness” noise |

Open discovery is not treated as equivalent to exhaustive multi-index systematic searching.

## Unavailable specialist indexes

The project has no institutional access to:

- PsycINFO;
- SocINDEX;
- Communication & Mass Media Complete;
- EconLit;
- Scopus; or
- Web of Science.

They are not required, not represented as searched, and not used as a hidden standard the open review can claim to meet. Their absence likely undercovers psychology-specific controlled vocabulary, sociology and exchange research, communication studies, economics journals, and citation-indexed interdisciplinary material.

## Compensating strategies

After frozen platform searches, the full protocol may use separately logged:

- backward and forward citation chaining from eligible review/framework seeds;
- reference-list screening;
- known review seeding from discovery records, without treating them as evidence before full-text review;
- repository searches for identified titles or authors;
- institutional and disciplinary repositories;
- open author manuscripts;
- PubMed Central and Europe PMC; and
- lawful publisher versions.

These strategies compensate partially; they do not erase subscription-index, language, publication, metadata, citation-network, or open-access selection bias.

## Platform responsibilities

Every full-search execution will record query ID, platform, exact request, timestamp, filters, coverage dates, reported count, page or cursor state, export format, checksum, and deviation. Credentials and personal contact parameters remain outside the repository.

Precision tests are recorded separately and cannot be imported into the full-search result set.


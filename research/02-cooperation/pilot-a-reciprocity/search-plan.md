# Pilot A Open-Access Search Plan

Status: Pilot A protocol — no empirical research begun

## Architecture

Pilot A will use a **Structured open-access scoping review** architecture. OpenAlex and Crossref are the primary discovery sources. PubMed and Europe PMC are domain supplements where biomedical, developmental, behavioural, or interdisciplinary coverage is relevant. Full-text aids support lawful retrieval but do not substitute for discovery records or full-text assessment.

No platform named here has been searched for Pilot A. Official technical documentation has been consulted only to specify prospective access, syntax, export, and pagination procedures.

## Discovery sources

| Platform | Role | Coverage contribution | Access requirements | Prospective export | Primary deduplication identifiers | Reproducibility and pagination | Known limitations |
|---|---|---|---|---|---|---|---|
| [OpenAlex](https://developers.openalex.org/) | Primary broad scholarly discovery and later citation-link support | Cross-disciplinary works, authors, venues, institutions, topics, and open-access metadata | Free account and API key may be required; credentials must remain outside the repository | Versioned raw JSON plus a normalised tabular export | DOI, OpenAlex work ID, PMID, title-year-author fallback | Exact parameters and API version preserved; cursor pagination used for result sets beyond basic paging | Abstract availability and indexing vary; concept/topic classifications and citation links may introduce coverage and model bias |
| [Crossref REST API](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | Independent primary metadata discovery and DOI verification | Publisher-deposited scholarly metadata across disciplines | Public access; responsible requests and polite identification practices required. Personal contact details require explicit approval and must not be committed casually | Versioned raw JSON plus normalised tabular export | DOI, Crossref record, title-year-author fallback | Exact endpoint, parameters, row count, cursor, date, and API behaviour recorded; cursor pagination used | Metadata completeness depends on deposits; abstracts, references, types, and affiliations are inconsistent; relevance search is not a disciplinary index |
| [PubMed](https://pubmed.ncbi.nlm.nih.gov/help/) | Domain supplement | Biomedical, behavioural, developmental, and selected social-science records indexed in MEDLINE/PubMed | Public web access; programmatic use, if later chosen, follows NCBI requirements | `.nbib`, CSV, or API output selected and versioned before launch | PMID, DOI, PMCID | Exact fielded query and filters preserved; export limits and any API paging documented | Limited coverage outside indexed health and life-science domains; indexing terms may lag or vary |
| [Europe PMC](https://europepmc.org/RestfulWebService) | Domain supplement and open-full-text bridge | Life-science literature, preprints, grants, citations, and linked full text where available | Public REST access subject to current service policies | Versioned JSON or XML; selected format frozen before launch | PMID, PMCID, DOI, Europe PMC ID | Exact query, result type, page size, and cursor recorded | Domain-limited coverage; record versions and preprint/publication links require careful deduplication |

Subscription indexes including PsycINFO, Scopus, Web of Science, and EconLit are not protocol requirements and will not be represented as searched. A contributor with legitimate future access may propose a prospective protocol amendment.

## Open-full-text and retrieval aids

| Aid | Prospective role | Access or export note | Limitation |
|---|---|---|---|
| [Unpaywall](https://unpaywall.org/products/api) | Locate lawful open versions from a known DOI | API use may require a contact parameter; no personal address or credential will be committed without approval | DOI-dependent; an OA indication does not guarantee retrievability or version equivalence |
| PubMed Central | Retrieve linked open biomedical full text | PMCID and version recorded | Domain coverage is selective |
| Europe PMC | Retrieve linked open or repository full text | Source and version recorded | Availability and licence vary |
| [DOAJ](https://doaj.org/) | Verify journal-level and article-level open-access routes | Metadata route and date recorded | Inclusion is not a quality grade and coverage is not exhaustive |
| Institutional and author repositories | Locate lawful accepted manuscripts or deposited versions | Repository, stable URL, version, and retrieval date recorded | Version, pagination, supplementary files, and completeness may differ from the version of record |
| OSF and PsyArXiv | Locate preprints, working materials, registrations, or supplements | Persistent identifier and version recorded | Publication status and version relation require explicit classification |
| Legally available publisher versions | Retrieve version of record or author-accessible full text | Licence/access route recorded | Public availability can change |

## Manual supplementary discovery

After the reproducible platform searches, a separately logged supplementary stage may include backward citation chaining, forward citation chaining, cited-by tools, author searches, reference-list checking, and Google Scholar verification. These activities begin only after launch authorisation and the seed-set rule in [stopping and completion](stopping-and-completion.md) is satisfied.

Google Scholar will not be the sole reproducible search source. Any use will record the exact purpose, date, query or seed record, visible result window, and selection decision, while acknowledging ranking and export limitations.

## Query and coverage rules

- Every executable string originates in [planned queries](planned-queries.md) and receives a frozen version before launch.
- Discovery will not apply an open-access filter. Accessibility is a retrieval status, not an inclusion criterion at discovery.
- Planned coverage is database inception through the future execution date unless a justified query-specific limit is frozen.
- Language is recorded. Discovery is not restricted silently; full-text assessment limits and translation constraints remain visible.
- Review, replication, developmental, cross-cultural, field, organisational, and institutional evidence receive targeted query families rather than assumed coverage from one broad string.
- Exact platform exports, query dates, coverage dates, pagination state, and deviations will be recorded contemporaneously after launch.

## Technical access confirmation before launch

Access, export, and pagination may be tested only after protocol review and without using Pilot A subject strings. A technical test must use official sample calls, known identifiers, or neutral test data; it must not collect a literature corpus or be repurposed as a search log. The test records only technical compatibility, not scholarly results.

OpenAlex API keys, other credentials, and private configuration remain untracked. Crossref polite-access identification will follow current public guidance, but personal contact information will not be committed without explicit approval.

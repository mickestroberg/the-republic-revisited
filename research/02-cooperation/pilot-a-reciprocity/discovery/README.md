# Pilot A Structured Open-Access Discovery Pass

Status: Structured open-access discovery pass — draft

This directory records a limited, reproducible orientation to the research landscape around the approved working question:

> Under what conditions do relatively autonomous human actors become responsive to one another in ways that enable, sustain, revise, or prevent relationships of interdependence?

The pass maps disciplines, constructs, theories, review literatures, measurement traditions, disagreements, and changes needed before a full Pilot A search. It does not answer the working question, create canonical evidence claims, assign evidence grades, begin Pilot B, activate comparative living systems, or propose institutional design.

## Designation and limits

This work is designated a **Structured open-access discovery pass**. It is exploratory mapping with a deliberately sampled subset, not a systematic review or full evidence synthesis.

- Maximum principal discovery queries: 20.
- Maximum narrowly justified follow-up queries: 10.
- Primary units: human individuals, dyads, and small human groups.
- Organisational or institutional sources: included only when they directly clarify elementary constructs or measurement.
- Comparative-living-systems budget: zero.
- The 36 planned full-search protocol queries remain unexecuted.

## Raw-export protocol amendment — 2026-08-06

The approved protocol required a repository location and format to be established before raw exports were stored. This discovery-only amendment designates [`raw-exports/`](raw-exports/) as that location.

Each raw response must:

- use the filename pattern `PA-DQ-<number>-<platform>-<utc-date>-raw.json` for principal queries or `PA-DF-<number>-<platform>-<utc-date>-raw.json` for follow-ups, with an optional component before `-raw.json` when an official workflow returns search and metadata responses separately;
- contain the unmodified official API response for the logged request;
- be accompanied by an entry in [`executed-search-log.md`](executed-search-log.md) recording the exact request, execution time, filters, count, pagination or sample, export method, and reason;
- receive a SHA-256 checksum in the search log;
- exclude credentials, access-identification contact parameters, private configuration, and inaccessible full text; and
- remain immutable after logging, with any corrected request receiving a new query identifier and file.

Normalized screening data and selected discovery records belong in Markdown files in this directory, not in a rewritten “raw” export. This amendment governs only the bounded discovery pass and does not freeze the later full-search storage design.

## Discovery documents

- [Founder decisions](founder-decisions.md)
- [Executed search log](executed-search-log.md)
- [Discovery records](discovery-records.md)
- [Terminology map](terminology-map.md)
- [Disciplinary map](disciplinary-map.md)
- [Candidate frameworks](candidate-frameworks.md)
- [Responsiveness assessment](responsiveness-assessment.md)
- [Scope revision](scope-revision.md)
- [Excluded or deferred material](excluded-or-deferred-material.md)
- [Discovery synthesis](discovery-synthesis.md)
- [Readiness for full search](readiness-for-full-search.md)

## Governance boundary

Discovery records are orientation records, not canonical source records or evidence claims. Metadata and abstracts may support landscape mapping and provisional terminology decisions; inaccessible full text cannot support a conclusion. Descriptive mechanisms, actor preferences, normative commitments, vulnerability and power, consent, domination, legitimacy, and third-party effects remain separate analytical fields.

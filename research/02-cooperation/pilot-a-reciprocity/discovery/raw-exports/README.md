# Pilot A Discovery Raw Exports

Status: Structured open-access discovery pass — approved raw-export location

This directory contains immutable JSON responses obtained through officially supported OpenAlex, Crossref, PubMed, or Europe PMC APIs for the bounded discovery pass.

Filenames use `PA-DQ-<number>-<platform>-<utc-date>-raw.json` for principal queries and `PA-DF-<number>-<platform>-<utc-date>-raw.json` for follow-ups. An optional component appears before `-raw.json` when an official workflow returns search and metadata responses separately. Checksums, exact requests, execution times, filters, result counts, sampling, and reasons are recorded in the parent [executed search log](../executed-search-log.md). Files contain platform-deposited scholarly metadata, not extracted paywalled full text. No credential, API key, access-identification contact parameter, or private configuration may be stored here.

The presence of a record in a raw export does not mean it was included, screened exhaustively, or accepted as evidence.

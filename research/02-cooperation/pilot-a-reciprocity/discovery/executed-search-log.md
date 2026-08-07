# Pilot A Discovery Executed Search Log

Status: Structured open-access discovery pass — execution log open

Designation: **Structured open-access discovery pass**.

All times are UTC. Principal queries use identifiers `PA-DQ-01` onward; narrowly justified follow-ups, if any, use `PA-DF-01` onward. API retrieval calls made only to fetch metadata for identifiers returned by the same discovery query are documented as export steps rather than counted as additional topical queries.

## Budget ledger

| Query class | Permitted | Executed |
|---|---:|---:|
| Principal discovery queries | 20 | 18 |
| Narrow follow-up queries | 10 | 8 |
| Comparative-living-systems queries | 0 | 0 |

## Executed queries

### Principal queries

| ID | Platform and UTC time | Exact query string | Filters, result count, and sample | Export and reason |
|---|---|---|---|---|
| PA-DQ-01 | OpenAlex, 2026-08-06T18:57:48Z–18:57:50Z | `interpersonal responsiveness relationships systematic review` | `type:review`; 3,866 results; first 25 relevance-ranked records; no pagination | [Raw JSON](raw-exports/PA-DQ-01-openalex-2026-08-06-raw.json) via official Works API; tested anonymous access and broad responsiveness coverage. |
| PA-DQ-02 | OpenAlex, 2026-08-06T18:58:25Z–18:58:26Z | `perceived partner responsiveness interpersonal relationships review` | `type:review`; 1,116 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-02-openalex-2026-08-06-raw.json); tested relationship-science terminology. |
| PA-DQ-03 | OpenAlex, 2026-08-06T18:58:26Z–18:58:27Z | `interdependence theory interpersonal relationships review` | `type:review`; 764 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-03-openalex-2026-08-06-raw.json); mapped interdependence frameworks. |
| PA-DQ-04 | OpenAlex, 2026-08-06T18:58:27Z–18:58:28Z | `social interdependence theory cooperation meta-analysis` | `type:review`; 602 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-04-openalex-2026-08-06-raw.json); tested group and educational evidence terminology. |
| PA-DQ-05 | OpenAlex, 2026-08-06T18:58:28Z–18:58:29Z | `reciprocity conditional cooperation repeated interaction meta-analysis` | `type:review`; 16 results; all 16 returned; no pagination | [Raw JSON](raw-exports/PA-DQ-05-openalex-2026-08-06-raw.json); mapped reciprocity and repeated interaction. |
| PA-DQ-06 | OpenAlex, 2026-08-06T18:58:29Z–18:58:30Z | `trust development vulnerability uncertainty relationships systematic review` | `type:review`; 3,571 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-06-openalex-2026-08-06-raw.json); mapped trust and vulnerability. |
| PA-DQ-07 | OpenAlex, 2026-08-06T18:58:30Z–18:58:31Z | `relationship commitment investment model meta-analysis` | `type:review`; 4,350 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-07-openalex-2026-08-06-raw.json); mapped commitment terminology. |
| PA-DQ-08 | OpenAlex, 2026-08-06T18:58:31Z–18:58:32Z | `shared intentionality joint commitment human interaction review` | `type:review`; 473 results; first 25; no pagination | [Raw JSON](raw-exports/PA-DQ-08-openalex-2026-08-06-raw.json); mapped shared-intentionality and joint-action leads. |
| PA-DQ-09 | Crossref, 2026-08-06T18:58:55Z–18:58:57Z | `interpersonal responsiveness relationships review measurement` | `type:journal-article`; 6,593,116 results; first 30 relevance-ranked records; no pagination | [Raw JSON](raw-exports/PA-DQ-09-crossref-2026-08-06-raw.json) via official REST API; sought constructs and measures independently of OpenAlex. |
| PA-DQ-10 | Crossref, 2026-08-06T18:58:57Z–18:58:58Z | `social influence interpersonal adaptation systematic review` | `type:journal-article`; 9,064,503 results; first 30; no pagination | [Raw JSON](raw-exports/PA-DQ-10-crossref-2026-08-06-raw.json); mapped influence and adaptation vocabulary. |
| PA-DQ-11 | Crossref, 2026-08-06T18:58:58Z–18:59:00Z | `cross-cultural reciprocity trust cooperation systematic review` | `type:journal-article`; 7,043,244 results; first 30; no pagination | [Raw JSON](raw-exports/PA-DQ-11-crossref-2026-08-06-raw.json); tested cross-cultural coverage and terminology. |
| PA-DQ-12 | Crossref, 2026-08-06T18:59:00Z–18:59:01Z | `trust development vulnerability assurance relationships systematic review` | `type:journal-article`; 8,755,317 results; first 30; no pagination | [Raw JSON](raw-exports/PA-DQ-12-crossref-2026-08-06-raw.json); mapped trust, assurance, and vulnerability. |
| PA-DQ-13 | PubMed, response written 2026-08-06T18:59:24Z | Effective submitted term: `parental` | No intended field filters reached PubMed; 609,121 results; first 50 PMID identifiers; no metadata retrieval or screening | [Raw ESearch JSON](raw-exports/PA-DQ-13-pubmed-2026-08-06-search-raw.json); erroneous local quoting execution, retained and counted for auditability. |
| PA-DQ-14 | PubMed, 2026-08-06T19:00:10Z | `("parental responsiveness"[Title/Abstract] OR "caregiver responsiveness"[Title/Abstract]) AND (meta-analysis[Publication Type] OR systematic review[Title/Abstract])` | PubMed relevance sort; 14 results; all 14 identifiers and summaries; no pagination | [ESearch](raw-exports/PA-DQ-14-pubmed-2026-08-06-search-raw.json) and [ESummary](raw-exports/PA-DQ-14-pubmed-2026-08-06-summary-raw.json); corrected developmental-responsiveness query. |
| PA-DQ-15 | PubMed, 2026-08-06T19:00:10Z–19:00:12Z | `("trust development"[Title/Abstract] OR "trust calibration"[Title/Abstract] OR "interpersonal trust"[Title/Abstract]) AND (review[Publication Type] OR meta-analysis[Publication Type]) AND humans[MeSH Terms]` | Humans and review/meta-analysis filters; 32 results; all 32 identifiers and summaries; no pagination | [ESearch](raw-exports/PA-DQ-15-pubmed-2026-08-06-search-raw.json) and [ESummary](raw-exports/PA-DQ-15-pubmed-2026-08-06-summary-raw.json); mapped human trust reviews. |
| PA-DQ-16 | Europe PMC, 2026-08-06T19:00:33Z–19:00:35Z | `TITLE_ABS:("interpersonal responsiveness" OR "perceived partner responsiveness" OR "social responsiveness") AND (TITLE_ABS:"systematic review" OR TITLE_ABS:"meta-analysis" OR TITLE_ABS:review)` | `resultType=core`; 86 results; first 50; no cursor pagination | [Raw JSON](raw-exports/PA-DQ-16-europepmc-2026-08-06-raw.json) via official REST service; tested biomedical meanings of responsiveness. |
| PA-DQ-17 | Europe PMC, 2026-08-06T19:00:35Z–19:00:36Z | `(TITLE_ABS:(reciprocity AND cooperation) OR TITLE_ABS:"conditional cooperation") AND (TITLE_ABS:"systematic review" OR TITLE_ABS:"meta-analysis" OR TITLE_ABS:review)` | `resultType=core`; 43 results; all 43 returned; no cursor pagination | [Raw JSON](raw-exports/PA-DQ-17-europepmc-2026-08-06-raw.json); tested reciprocity/cooperation review coverage. |
| PA-DQ-18 | Crossref, 2026-08-06T19:01:12Z–19:01:14Z | `responsiveness to reasons reason-giving deliberative responsiveness communicative action review` | `type:journal-article`; 6,170,228 results; first 30; no pagination | [Raw JSON](raw-exports/PA-DQ-18-crossref-2026-08-06-raw.json); bounded secondary strategic/communicative block. |

### Narrow follow-up queries

| ID | Platform and UTC time | Exact query string | Filters, result count, and sample | Export and justification |
|---|---|---|---|---|
| PA-DF-01 | Crossref, 2026-08-06T19:01:42Z–19:01:43Z | `perceived partner responsiveness review Reis relationship science` | `type:journal-article`; 13,162,734 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-01-crossref-2026-08-06-raw.json); broad searches missed the established relationship-science measure. |
| PA-DF-02 | Crossref, 2026-08-06T19:01:43Z–19:01:45Z | `investment model commitment meta-analysis Le Agnew` | `type:journal-article`; 7,923,077 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-02-crossref-2026-08-06-raw.json); located commitment meta-analyses obscured by generic “investment.” |
| PA-DF-03 | Crossref, 2026-08-06T19:01:45Z–19:01:46Z | `interdependence interaction relationships Rusbult Van Lange` | `type:journal-article`; 2,110,467 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-03-crossref-2026-08-06-raw.json); located the core interpersonal interdependence reviews. |
| PA-DF-04 | Crossref, 2026-08-06T19:01:46Z–19:01:47Z | `determinants cooperation infinitely repeated games survey Dal Bo Frechette` | `type:journal-article`; 999,571 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-04-crossref-2026-08-06-raw.json); isolated a review programme for repeated interaction. |
| PA-DF-05 | Crossref, 2026-08-06T19:01:47Z–19:01:49Z | `trust conflict cooperation meta-analysis Balliet Van Lange` | `type:journal-article`; 6,432,861 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-05-crossref-2026-08-06-raw.json); isolated meta-analytic links among trust, conflict, and cooperation. |
| PA-DF-06 | Crossref, 2026-08-06T19:01:49Z–19:01:50Z | `understanding sharing intentions origins cultural cognition Tomasello` | `type:journal-article`; 1,016,591 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-06-crossref-2026-08-06-raw.json); isolated the shared-intentionality framework. |
| PA-DF-07 | Crossref, 2026-08-06T19:03:44Z–19:03:45Z | `Promoting early adolescents achievement peer relationships cooperative competitive individualistic goals meta-analysis Roseth Johnson Johnson` | `type:journal-article`; 36,462 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-07-crossref-2026-08-06-raw.json); filled the social-interdependence meta-analysis gap. |
| PA-DF-08 | Crossref, 2026-08-06T19:03:45Z–19:03:46Z | `four elementary forms of sociality relational models theory Fiske 1992` | `type:journal-article`; 3,406,423 results; first 15; no pagination | [Raw JSON](raw-exports/PA-DF-08-crossref-2026-08-06-raw.json); filled the relational-models framework gap. |

## Execution deviation

PA-DQ-13 was intended to execute `("parental responsiveness"[Title/Abstract] OR "caregiver responsiveness"[Title/Abstract]) AND (meta-analysis[Publication Type] OR systematic review[Title/Abstract])`. PowerShell passed a malformed argument to `curl`, PubMed received only `parental`, and the response was written before the local command reported its quoting error. The response is preserved, counted as a principal query, and administratively excluded. PA-DQ-14 is the corrected request, executed through a fully URI-encoded official E-utilities URL. No result from PA-DQ-13 entered screening.

## Sampling and screening ledger

- Raw sampled rows returned: **650**.
- Administratively excluded malformed-query identifiers: **50**.
- Screenable sampled metadata rows: **600**.
- Duplicate rows removed by normalized DOI, then normalized title: **28**.
- Unique records subjected to title/metadata screening: **572**.
- Principal discovery records selected for deeper orientation: **23**.

Sampling was deliberately non-exhaustive. OpenAlex returned the first relevance-ranked 25 records, Crossref the first 30 for principal queries and 15 for follow-ups, PubMed all results up to 50, and Europe PMC up to 50. No platform was paginated beyond that window. Result counts are platform-reported counts, not counts of relevant sources; Crossref's very large counts demonstrate loose bibliographic matching rather than field size.

## Raw-export checksums

| File | SHA-256 |
|---|---|
| `PA-DF-01-crossref-2026-08-06-raw.json` | `e0ddd7d1fd59146eeaa08653b2787d41b593904f6dc20715d4b097513e546bca` |
| `PA-DF-02-crossref-2026-08-06-raw.json` | `408c95eda1faf57df04c2727dc656b4b3eef25f5e3536e7c596707ab0d75d80c` |
| `PA-DF-03-crossref-2026-08-06-raw.json` | `2b2f0c505a2c0c3761712d34e2c944bddee904132f4fe572de025ed4c54bcca7` |
| `PA-DF-04-crossref-2026-08-06-raw.json` | `d73c961bf9e54f1e0fc25f18085037182abb38b5c2e0d13e30988cf9981215bf` |
| `PA-DF-05-crossref-2026-08-06-raw.json` | `7f0753f430db2837e0e7027dc6c670bf630e939a4261f696bb0c575f8a78d315` |
| `PA-DF-06-crossref-2026-08-06-raw.json` | `a3d1e6117c5b0cdd1cf3dc452509db87368e74ad1888144ad9b94c35e28f0d58` |
| `PA-DF-07-crossref-2026-08-06-raw.json` | `dd825d0a258095f854e394df4660ad1086766aca3b321ebdd30a1bce058d7f2b` |
| `PA-DF-08-crossref-2026-08-06-raw.json` | `f48db5f749f7e8e962ca7930b3f4871070685ed81775a856cd9db1d97432e366` |
| `PA-DQ-01-openalex-2026-08-06-raw.json` | `d002c40be83baa40d9fc4b96f7928dbede0b8e3fa36596b0dc9f0ae5e28fb84d` |
| `PA-DQ-02-openalex-2026-08-06-raw.json` | `d61c3972834774cd5ec6686b96dc46dda11a909cce2ecb1f311dbb2499341cf9` |
| `PA-DQ-03-openalex-2026-08-06-raw.json` | `bfc02c5ca16ab67fa2a5969f173c6a306935df559d98d370758a3d8eef61061f` |
| `PA-DQ-04-openalex-2026-08-06-raw.json` | `77e4e71cab4dea9cb337c669ea368f25a4d994fd61550fd337c6871f81ca2c44` |
| `PA-DQ-05-openalex-2026-08-06-raw.json` | `05faf98a8ca23bfb77c3d4e25d13081e89e16d6cf6ba6a8c2b274c7cd236b3ce` |
| `PA-DQ-06-openalex-2026-08-06-raw.json` | `7c6bd1ca610ddd29def96f3d5b0f4634125039a106a915f874787959ce5b8962` |
| `PA-DQ-07-openalex-2026-08-06-raw.json` | `d2bc1cc4a01c9470de01209e7d37e62b388140516ddacf1a7ccbd8202aa45756` |
| `PA-DQ-08-openalex-2026-08-06-raw.json` | `98dfca718c0348c69500587f34811b224be80c88ac447c83ecd601cb830b7d05` |
| `PA-DQ-09-crossref-2026-08-06-raw.json` | `aea95d42d8c374ac5567b6cc77c59681fae0c89e9e13ab5e1fb92f4ad31bc63b` |
| `PA-DQ-10-crossref-2026-08-06-raw.json` | `72d91510c2677232b4e26541d5daf8e80c249f2dd02f315482f8bea9af5ec308` |
| `PA-DQ-11-crossref-2026-08-06-raw.json` | `b1954a4eb8ba2e5cbcbfd38b072e2e22b19357dc2e96d3a1d46a79088b536f30` |
| `PA-DQ-12-crossref-2026-08-06-raw.json` | `f97f9d16f5c3c38a1669cda19b7faeeb2af86f301d860db045d8712e893ff053` |
| `PA-DQ-13-pubmed-2026-08-06-search-raw.json` | `66f71484eae8d7ced01c750430cc0ea24d6cabf465545d265e2c6c0de8e55ac2` |
| `PA-DQ-14-pubmed-2026-08-06-search-raw.json` | `ebe156d8051205b3adaa0a4512117279085a2a5da64ab397a640c2324367ef19` |
| `PA-DQ-14-pubmed-2026-08-06-summary-raw.json` | `0b6c0ec4a9b262056e85ce7c7dca0bdd8576e9a928f6834b381a886a7f25088d` |
| `PA-DQ-15-pubmed-2026-08-06-search-raw.json` | `1a450866962f8e395e19757d4ac801023fc955389a6c6332a1b874c7becc8daf` |
| `PA-DQ-15-pubmed-2026-08-06-summary-raw.json` | `1f305f75f4cb53708a24e62d3651094541c907788e0ccce4cb4ede9ce557eee9` |
| `PA-DQ-16-europepmc-2026-08-06-raw.json` | `1edcdc21518f590667cab414d248eecb7b08d9cbac9346b4f3c87eeb084fa2ea` |
| `PA-DQ-17-europepmc-2026-08-06-raw.json` | `63ed8a2741e069662bdc6b38f7b846d2926bc10030ae3aaa64fe71915bc9e4b0` |
| `PA-DQ-18-crossref-2026-08-06-raw.json` | `d1ba9aec0dad5ddbd23a24cf46452f9494251ed1a09c8e577c6653cbb5e9b7fc` |

## Planned but unexecuted full-search queries

The 36 strings in [`../planned-queries.md`](../planned-queries.md) remain planned and unexecuted. They are not part of this log and will not be executed automatically.

# Evidence Protocol

**Status:** Stable draft for Phase I

## Purpose

This protocol turns the project's A–D evidence framework into a repeatable research practice. It governs how contributors classify claims, assess support, expose inference, record disagreement, and revise conclusions.

Grades attach to a precisely worded claim within stated scope conditions. They do not attach to an author, paper, method, journal, or research field as a whole. The protocol is an internal decision aid rather than a substitute for domain-specific appraisal tools, and its grades are not equivalent to GRADE or any other external rating system.

## Record types and traceability

The repository distinguishes six connected objects:

1. a **bibliographic citation** identifies a source;
2. a **source-extraction record** documents what one source reports and how it was appraised;
3. an **exact claim synthesis** combines one or more source records within explicit scope;
4. an **evidence grade** evaluates that exact empirical, theoretical, or interpretive claim, not its sources as wholes;
5. a **conditional design implication** states a function or risk that follows only if the graded evidence and an explicit normative commitment are accepted;
6. a **manuscript or podcast interpretation** communicates reviewed claims publicly while linking back to canonical research records.

The Phase I implementation uses a [`search log`](../research/01-human-nature/search-log-template.md), [`source-extraction template`](../research/01-human-nature/source-extraction-template.md), and separate [`synthesis template`](../research/01-human-nature/synthesis-template.md). Later phases may adapt their fields but must preserve the distinctions above.

## Claim taxonomy

Every substantive statement should be classifiable as one or more of the following. When a sentence combines types, split it or label the inferential transition.

### Empirical claim

A descriptive, comparative, causal, or predictive statement about observable phenomena. It specifies, where possible, the population or units, conditions, outcome, direction, magnitude, time horizon, and uncertainty.

Example: “In tasks of type T, under condition C, anonymous initial responses are associated with less conformity than public initial responses.”

Empirical claims receive an A–D evidence grade.

### Theoretical claim

A statement about an explanatory model, mechanism, construct, or relationship that organises observations and may generate predictions. A theoretical claim can be empirically informed without being directly observed.

Example: “Public commitment increases the reputational cost of revising a judgement.”

Theoretical claims receive an A–D grade based on explanatory fit, independent tests, comparative alternatives, and empirical support for the proposed mechanism.

### Interpretive synthesis

An explicit integration of findings, theories, historical material, or cases into a higher-level account. It should identify the included evidence, the rule of synthesis, important exclusions, and plausible competing interpretations.

Example: “Taken together, these studies suggest that independence is a conditional resource rather than an unconditional property of good aggregation.”

Interpretive syntheses receive an A–D grade for the empirical support they summarise, plus a written confidence rationale for the interpretive step.

### Normative claim

A statement about what is valuable, just, legitimate, permissible, required, or worthy of protection.

Example: “People subject to consequential authority should have an effective avenue of contestation.”

Normative claims do **not** receive empirical evidence grades. They require explicit premises, affected parties, source traditions, objections, and a project status such as strongly supported, provisional, or unresolved. Empirical evidence may test feasibility or consequences but cannot establish the normative premise by itself.

### Design implication

A conditional statement about a function, risk, or requirement that institutional design should address if specified empirical, theoretical, and normative premises are accepted.

Example: “If public commitment predictably suppresses warranted revision and corrigibility is valued, the process should preserve an independent pre-deliberation judgement.”

A design implication inherits no automatic grade. Its record must cite the grades of its empirical premises, state its normative premise, and explain the warrant connecting them.

### Design hypothesis

A falsifiable and revisable proposal that a rule, role, procedure, incentive, interface, or architecture could satisfy a design implication under stated conditions.

Example: “Private initial estimates followed by structured deliberation will improve error correction without materially reducing legitimacy in setting S.”

Before evaluation, a design hypothesis is normally **experimental**, regardless of how strong its background evidence is. After testing, the empirical predictions within it can be graded, while the design remains conditional on context and normative acceptability.

### Analogy

A structured comparison that transfers a question, relation, or possible mechanism from one domain to another.

Example: “Independent appeal channels may perform an error-detection function analogous to redundant fault detection.”

An analogy is not empirical evidence for the target domain and does not receive an evidence grade. It must state the relevant correspondence, important disanalogies, proposed mechanism, and a test independent of the source analogy.

When biological material is used across domains, label it as an **empirical comparison**, **heuristic analogy**, or **proposed design inspiration**. None of these statuses establishes a normative principle or demonstrates target-domain effectiveness.

### Speculation

A possibility offered with insufficient evidence or specification for a stronger claim type. Speculation can orient search or prototype generation but must be labelled and must not carry argumentative weight beyond that role.

Speculation is Grade D only when reformulated as an empirical or theoretical claim. Otherwise it remains ungraded.

## Evidence grades

### Grade A — Robust within stated scope

Use Grade A when:

- the claim is supported by convergent evidence across multiple high-quality methods, datasets, or independent research programmes;
- relevant systematic reviews or meta-analyses are methodologically sound and do not conceal decisive heterogeneity;
- major risks of bias, selective reporting, and confounding have been examined and are unlikely to reverse the conclusion;
- direct or conceptual replications support the specified effect or mechanism;
- the grade's scope is no broader than the sampled populations, settings, measures, and causal design justify;
- and credible alternatives have been tested or materially narrowed.

Grade A does not mean universal, exceptionless, large, normatively desirable, or permanently settled.

### Grade B — Strong but conditional

Use Grade B when:

- several credible sources converge, or one unusually strong programme provides direct evidence;
- important boundary conditions, heterogeneity, measurement limitations, or cultural variation are known;
- replication is supportive but incomplete, or causal identification is credible only in part of the evidence base;
- and the claim remains reliable when worded with those conditions.

Many institutionally useful claims are expected to remain Grade B because human behaviour is context-sensitive.

### Grade C — Plausible and contested

Use Grade C when:

- relevant evidence exists but is limited, inconsistent, indirect, or vulnerable to material bias;
- competing explanations fit the current evidence;
- replication or generalisation is uncertain;
- estimates are imprecise or strongly dependent on analytic choices;
- or a synthesis rests mainly on a narrow population, setting, method, or historical analogy.

Grade C claims can guide further research and low-risk exploration but cannot be the sole empirical basis for a high-stakes mechanism.

### Grade D — Exploratory

Use Grade D when:

- evidence is absent, preliminary, anecdotal, or too indirect for a stronger inference;
- the claim primarily formalises a speculation or analogy;
- key constructs or outcomes are not operationalised;
- or no credible test has yet distinguished the claim from alternatives.

Grade D is a legitimate research status, not a rhetorical mark of inferiority. It prevents an interesting idea from being mistaken for a finding.

## Assignment procedure

For each graded claim:

1. **Write the narrowest useful claim.** State units, conditions, outcome, direction, and causal status.
2. **Classify the claim type.** Split mixed descriptive, normative, and design language.
3. **Define scope conditions.** Record population, culture, time, task, setting, group size, level of organisation, scale, intensity, incentives, institutional context and ecology, and material exclusions.
4. **Map the evidence base.** Identify reviews, meta-analyses, primary studies, replications, null findings, qualitative evidence, and relevant cases.
5. **Appraise each source.** Assess design fitness, measurement validity, risk of bias, precision, transparency, independence, and directness.
6. **Compare findings.** Examine effect direction and magnitude, heterogeneity, competing explanations, and missing evidence.
7. **Assign a provisional grade.** Cite the specific reasons that satisfy or fail the criteria above.
8. **Record disagreement.** Preserve minority assessments and the evidence that would distinguish them.
9. **Set review triggers.** State a date, event, or new evidence that should prompt reassessment.

At least one reviewer other than the original author should examine Grade A claims and claims supporting high-stakes design. Until then, mark the grade as author-assessed.

During the next Phase I expansion tranche, Grade A is prohibited unless the exact claim has passed the project calibration procedure and received an independent external review. A same-author or Codex dual pass is not independent external review.

## How grades are revised

Grades are versioned judgements. A revision record should retain the previous wording and grade, the date, the new evidence, and the reason for change.

Upgrade when independent replication, stronger causal identification, broader sampling, improved measurement, or convergent synthesis materially reduces uncertainty. Downgrade when failed replications, corrected data, retraction, undisclosed dependence, publication bias, narrower scope, or a credible alternative explanation weakens the exact claim.

A claim may also be **re-scoped rather than re-graded**. For example, a broad Grade C claim may become a narrow Grade B claim when reliable boundary conditions are identified. Apparent contradiction between grades may therefore reflect different claim wording; compare wording before resolving the grade.

## Source and method standards

### Review literature and meta-analysis

Prefer recent, peer-reviewed systematic reviews for orientation, but appraise them rather than deferring to the label. Record:

- question and protocol or preregistration;
- search coverage, dates, languages, and grey-literature strategy;
- inclusion and exclusion criteria;
- duplicate screening and extraction where reported;
- risk-of-bias assessment;
- construct and outcome comparability;
- dependence among effect sizes;
- effect sizes and uncertainty rather than significance counts;
- statistical and substantive heterogeneity;
- sensitivity, subgroup, and multiverse analyses;
- non-reporting or small-study bias;
- conflicts of interest;
- and whether conclusions match the included evidence.

A meta-analysis does not automatically outrank a strong primary study. Pooling incomparable studies can produce a precise answer to an incoherent question. Where heterogeneity is substantial or directions conflict, do not use the pooled mean without explaining what it represents.

Use PRISMA as a reporting guide, not as a stand-alone quality score. Domain-appropriate appraisal tools should supplement it.

### Primary studies

Assess whether the design can answer the claim being made. Record:

- sampling frame, recruitment, inclusion criteria, and representativeness;
- sample size, precision, and prospective power reasoning where relevant;
- preregistration, registered reports, and deviations;
- construct validity, measurement reliability, and outcome multiplicity;
- randomisation, controls, blinding, attrition, and treatment fidelity where applicable;
- confounding, selection, reverse causation, and model dependence;
- effect size, uncertainty interval, practical significance, and null compatibility;
- robustness and sensitivity analyses;
- data, code, materials, and computational reproducibility;
- funding and conflicts of interest;
- and fit between the authors' results and the project's exact claim.

Prestige, citation count, and statistical significance are not proxies for validity.

### Replication and publication bias

Distinguish:

- **computational reproducibility:** whether reported results can be obtained from the same data and analysis;
- **direct replication:** whether a closely matched study produces a compatible result;
- **conceptual replication:** whether a theoretically related test supports the proposed mechanism under different operationalisation;
- **generalisability test:** whether the result travels to a new population, setting, or task.

Failed replication is evidence to interpret, not an automatic refutation. Examine power, fidelity, context differences, measurement, and expected heterogeneity. Successful repetition by the same team is useful but less independent than replication by other teams.

Search for registered studies, dissertations, working papers, null results, corrections, and retractions where material. Treat funnel plots and statistical bias tests as diagnostics with limitations, not proof that missing evidence is absent.

### Cross-cultural generalisation

Do not describe a finding as “human” merely because participants are human. Record country, language, subsistence or economic context, education, age, gender, institutional setting, and sampling method where available.

Claims of universality require deliberately diverse evidence and measurement work showing that constructs retain comparable meaning. Cross-national convenience samples are not necessarily cross-cultural tests. When evidence comes mainly from Western, educated, industrialised, rich, and democratic populations, narrow the claim or reduce confidence rather than adding a generic caveat.

Ethnographic, historical, and qualitative evidence can expose construct mismatch and scope conditions that standardised experiments miss. It should be appraised according to methods appropriate to those traditions rather than forced into an experimental template.

### Conflicting findings

Do not settle conflict by vote counting. Compare:

- claim wording and outcome definitions;
- populations and contexts;
- research designs and risk of bias;
- effect sizes and uncertainty;
- timing, incentives, and implementation;
- analytic choices;
- and whether the conflict reflects genuine heterogeneity.

Present the strongest live interpretations and identify evidence that would discriminate among them. If no interpretation dominates, retain Grade C or narrower conditional claims.

### Causal versus correlational evidence

Use causal language only when the design and assumptions warrant it. Randomisation supports causal inference within its implementation and scope; natural experiments, discontinuities, instruments, panels, and causal models require explicit identifying assumptions. Statistical adjustment alone does not eliminate unmeasured confounding.

For observational evidence, prefer “is associated with,” “predicts,” or another accurate formulation. A mechanism can be plausible without being demonstrated. Historical and comparative causal claims should identify case selection, counterfactual logic, process evidence, and alternative explanations.

### Scope conditions

Every Grade A–C claim should state material limits, including where known:

- population and cultural setting;
- developmental stage;
- task and measurement;
- group size and composition;
- level of organisation and scale;
- mechanism intensity and duration;
- incentives and stakes;
- communication structure and time horizon;
- authority and institutional context;
- technology or media environment;
- surrounding institutions, dependencies, and relevant cross-level interactions;
- and conditions under which the effect weakens, reverses, or is unknown.

Unknown scope is not evidence of broad scope.

### Inferential transparency

Readers should be able to reconstruct how a source supports a sentence and how that sentence supports a later implication. Use nearby citations, page or section locators for books and long reports, stable identifiers, and quotations only when wording matters.

Mark inference explicitly with formulations such as “the authors find,” “the project interprets,” “this suggests under condition C,” and “given normative commitment N, a design implication is.” State when an inference is the contributor's rather than the source's.

### Citation quality

Prefer:

1. original works for attributed classical arguments;
2. current high-quality systematic reviews and meta-analyses for the state of evidence;
3. primary studies for specific results and mechanisms;
4. major academic reference works for contested conceptual maps;
5. official datasets, legal texts, and institutional reports for their own claims.

Verify author, title, year, venue, edition, DOI or stable URL, and the proposition supported. Cite retractions and corrections. Secondary summaries can orient search but should not be the sole support for substantive claims. Do not cite a source solely because another paper cites it.

## Design threshold

No single Grade C or D claim may serve as the sole empirical foundation for a high-stakes institutional mechanism. Convergent Grade B or A evidence is preferred, but strong background evidence still does not validate a novel design. High-stakes proposals require explicit normative justification, competing mechanisms, contextual and cross-level analysis, failure-mode analysis, anti-capture safeguards, and staged, reversible evaluation.

Exploratory evidence may justify a low-risk research question, simulation, or institutional sandbox when exposure is bounded; consent, monitoring, third-party protection, and stopping rules are appropriate; and local failure is contained from systemic propagation.

## Reusable research-record template

The template below remains available as a stand-alone project record. Phase I normally separates its source-level fields from claim synthesis to avoid grading papers as wholes and duplicating extraction. Contributors should use the Phase I linked templates where they apply.

Copy the following template into a research note or synthesis record.

```markdown
# [Claim or phenomenon]

**Record status:** Draft | Under review | Stable draft
**Author(s):**
**Reviewer(s):**
**Created:** YYYY-MM-DD
**Last evidence search:** YYYY-MM-DD
**Next review trigger:**

## Question

[The narrow question this record answers.]

## Claim

**Exact wording:**
**Claim type:** Empirical | Theoretical | Interpretive synthesis
**Causal status:** Descriptive | Correlational | Causal | Predictive
**Evidence grade:** A | B | C | D
**Grade rationale:**

## Scope conditions

- Population and culture:
- Developmental stage:
- Task and measures:
- Group or interaction structure:
- Level of organisation:
- Scale:
- Mechanism intensity and duration:
- Incentives and stakes:
- Institutional context:
- Surrounding institutional ecology:
- Time horizon:
- Known boundaries or reversals:

## Contextual mechanism analysis

- Function:
- Inputs, actors, and interaction structure:
- Beneficial expression:
- Pathological expression:
- Interactions with other mechanisms:
- Trade-offs:
- Correction or containment mechanisms:
- Warrant for transfer across contexts or levels:

## Evidence base

| Source | Design and sample | Result and uncertainty | Risk of bias | Directness | Contribution |
|---|---|---|---|---|---|
| | | | | | |

## Replication, missing evidence, and conflicts

[Direct and conceptual replications, null findings, publication-bias concerns, corrections, and conflicting results.]

## Competing interpretations

1. [Interpretation and supporting evidence]
2. [Alternative and supporting evidence]

**Discriminating evidence:** [What would separate them?]

## Normative commitments

[Values or constraints relevant to any implication. Do not grade these A–D.]

## Design implication

**Conditional implication:** If [graded claim] and [normative commitment], then design should address [function or risk].
**Inferential warrant:**
**Important alternatives:**

## Candidate design hypotheses

- [Testable mechanism, predicted result, setting, and failure condition]

## Risks and trade-offs

[Including power, capture, exclusion, legitimacy, and unintended effects.]

## Revision history

| Date | Previous wording or grade | New wording or grade | Reason |
|---|---|---|---|
| | | | |

## Sources

- [Verified citation with DOI, stable URL, and page/section locator where useful]
```

## Methodological anchors

- Matthew J. Page et al., [“The PRISMA 2020 Statement: An Updated Guideline for Reporting Systematic Reviews”](https://doi.org/10.1136/bmj.n71), *BMJ* 372 (2021): n71. PRISMA governs transparent reporting; it is not itself a quality appraisal score.
- Julian P. T. Higgins et al., eds., [*Cochrane Handbook for Systematic Reviews of Interventions*, version 6.5](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current) (Cochrane, 2024), for review conduct, risk of bias, synthesis, heterogeneity, and missing evidence.
- National Academies of Sciences, Engineering, and Medicine, [*Reproducibility and Replicability in Science*](https://doi.org/10.17226/25303) (National Academies Press, 2019), for terminology and research-system recommendations.
- Joseph Henrich, Steven J. Heine, and Ara Norenzayan, [“The Weirdest People in the World?”](https://doi.org/10.1017/S0140525X0999152X), *Behavioral and Brain Sciences* 33, nos. 2–3 (2010): 61–83, for the generalisation problem in behavioural research.

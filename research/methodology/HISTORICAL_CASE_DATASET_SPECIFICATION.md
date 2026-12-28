# Historical Case Dataset Specification v0.1

**Status:** Initial data specification  
**Version:** 0.1.0  
**Depends on:** Research Charter, Forecasting Methodology, Historical Case Protocol, Industrial Taxonomy v0.1

## 1. Purpose

The historical case dataset is the empirical foundation for Industrial Radar. It should allow researchers to reconstruct how industries formed, identify mechanisms and precursor signals, and test whether those signals could have supported forecasts before the outcome was obvious.

The dataset must support two distinct tasks:

1. **Historical explanation:** describe what happened, how it happened, and where economic value accumulated.
2. **Retrospective forecasting experiments:** recreate what an analyst could reasonably have known at a specified historical cutoff date, then assess forecasts against later outcomes.

A case study is not a forecast, and a retrospective narrative is not a valid backtest unless information is separated by time.

## 2. Unit of analysis

The primary unit is an **industry emergence case**: a bounded episode in which a candidate industry, market, or specialised production system either formed, failed to form, stalled, transformed, or was displaced.

A case must specify:
- the candidate industry or economic activity;
- geography or market boundary;
- start and end boundaries, which may be uncertain;
- the outcome being studied;
- the rationale for inclusion;
- the degree of confidence in the case boundary.

Do not treat an entire technology domain as one case when distinct applications followed different trajectories. Conversely, do not split a coherent industry into arbitrary company-level cases.

### Related entities

A case may link to:
- technologies and capabilities;
- applications and customer segments;
- organisations and business units;
- products and services;
- value-chain positions;
- policies, standards, and institutions;
- evidence signals and sources;
- mechanisms and hypotheses;
- forecasts and resolutions.

These should be separate entities connected to the case, not repeated as unstructured prose.

## 3. Case outcomes

Use a controlled outcome vocabulary. The outcome is an assessment of the case over a declared observation horizon, not a permanent judgement about the technology.

| Outcome code | Meaning |
|---|---|
| formed | A sustained and economically meaningful industry or specialised market formed |
| partial_formation | Some industry components formed, but the candidate system remained fragmented or limited |
| stalled | Development occurred but did not reach sustained commercial formation within the observation horizon |
| failed | The candidate industry did not form, and the main pathway was abandoned or rendered non-viable |
| displaced | A competing technology, business model, or institutional arrangement displaced the candidate |
| transformed | The original candidate developed into a materially different industry or market |
| unresolved | Available evidence does not support a defensible classification |

Record outcome confidence, resolution date, evidence, and the observation horizon. A stalled case may later form; do not overwrite the earlier assessment. Add a new dated assessment.

## 4. Core data entities

The first implementation should be relational. The following entities are conceptual specifications; final SQL types and constraints will be defined in the database schema.

### A. historical_cases

One record per bounded case.

Required fields:
- case_id: stable unique identifier;
- canonical_name: concise case name;
- summary: neutral description;
- candidate_industry: economic activity being examined;
- geography_id: defined market boundary;
- start_date_earliest and start_date_latest: plausible emergence interval;
- end_date: end of observation window, if applicable;
- outcome_code: controlled outcome;
- outcome_confidence: documented confidence;
- outcome_as_of: date the outcome assessment was made;
- inclusion_rationale: why the case belongs in the dataset;
- boundary_rationale: why this unit and geography were selected;
- taxonomy_version: classification version used;
- case_status: draft, under_review, accepted, or retired;
- created_at and updated_at.

Do not force false precision into start dates. Store date intervals when the exact point of emergence is disputed or unknowable.

### B. case_events

A dated event or milestone relevant to the case.

Fields:
- event_id;
- case_id;
- event_date_earliest and event_date_latest;
- event_type;
- description;
- affected_object_id, if known;
- significance_assessment;
- evidence_status: reported, corroborated, or independently_verified;
- source references;
- recorded_at.

Examples include a technical breakthrough, first operational deployment, first paying customer, major procurement, regulatory change, infrastructure milestone, production scale-up, bankruptcy, or abandonment.

An event date and the date the information became publicly knowable are different. Preserve both when reconstructing historical information sets.

### C. evidence_signals

A structured observation extracted from one or more sources.

Fields:
- signal_id;
- observed_event_date or date interval;
- public_availability_date: when a researcher could first have known the information;
- signal_type;
- concise_claim: what the evidence says;
- subject_object_id;
- geography_id;
- direction: supportive, contradictory, neutral, or ambiguous relative to a named hypothesis;
- directness: direct observation, reported claim, or analyst inference;
- confidence;
- limitations;
- created_at.

Do not store a source's promotional language as a verified fact. Distinguish the source's claim from the analyst's interpretation.

### D. sources

One record per source document or dataset.

Fields:
- source_id;
- title;
- publisher_or_author;
- canonical_url or persistent identifier;
- source_type;
- publication_date;
- retrieval_date;
- public_availability_date, if different;
- language;
- licence_or_access_terms;
- source_reliability_assessment;
- independence_group, where multiple sources repeat the same original claim;
- archived_location or content_hash, where permitted;
- notes.

Respect copyright, database terms, robots policies, API terms, and reuse restrictions. A source being publicly accessible does not automatically make it permissible to scrape, redistribute, or use for model training.

### E. signal_sources

Join table connecting evidence signals to sources.

Fields:
- signal_id;
- source_id;
- support_type: supports, contradicts, contextualises, or repeats;
- relevant_excerpt_or_location;
- analyst_note.

One signal may have multiple sources, and one source may support multiple signals.

### F. taxonomy assignments

Use the taxonomy specification's many-to-many model. Cases, events, signals, organisations, and other research objects can receive multiple concept assignments. Store the taxonomy version, rationale, confidence, and validity dates for every assignment.

### G. organisations and value-chain observations

Organisation records should be separate from cases. A company may participate in several cases and several value-chain layers.

For each organisation observation, capture:
- organisation_id and canonical name;
- organisation type;
- headquarters and operating geographies;
- relevant business unit or activity;
- products and services;
- value-chain positions;
- first observed and last observed dates;
- status (active, acquired, closed, unknown);
- source references.

For value capture, prefer measurable observations where available:
- revenue by segment;
- gross margin or operating margin;
- market share;
- capacity and utilisation;
- pricing power;
- licensing or royalty income;
- contract value;
- capital intensity;
- switching costs and customer retention.

Record the period, geography, currency, accounting basis, and source for every metric. Do not infer value capture from valuation or funding alone.

### H. mechanisms

A proposed causal explanation for how an industry formed, stalled, or was displaced.

Fields:
- mechanism_id;
- concise_statement;
- causal_chain;
- scope_conditions;
- supporting_case_ids;
- counterexample_case_ids;
- evidence references;
- confidence;
- status: proposed, under_review, supported, weakened, or rejected;
- version and review history.

Mechanisms are analytical claims, not raw observations. Keep them distinct from signals and events.

## 5. Temporal integrity and historical information sets

This is the most important requirement for forecasting research.

For every observation, distinguish at least:

1. **Event time:** when the underlying event occurred.
2. **Publication time:** when a source published the information.
3. **Public availability time:** when the information became reasonably accessible to the relevant analyst.
4. **Collection time:** when Industrial Radar retrieved or recorded it.

Historical backtests must use only information that was publicly available by the forecast cutoff. A source published later may explain an earlier event, but it cannot be used as evidence available to the historical forecaster unless an earlier public source documented it.

Every backtest should define:
- forecast cutoff date;
- permitted source and evidence set;
- target event and resolution criteria;
- forecast horizon;
- outcome observation window;
- rules for handling revised or corrected data.

Maintain separate fields for historical truth as currently understood and the information set available at the time. This prevents hindsight leakage.

## 6. Case dossier structure

Each accepted case should have a human-readable dossier with these sections:

1. **Case definition:** boundaries, geography, observation period, and inclusion rationale.
2. **Preconditions:** scientific, technical, economic, institutional, and infrastructural context.
3. **Timeline:** dated events with source provenance and public availability dates.
4. **Technical trajectory:** capability, performance, reliability, and cost evolution.
5. **Demand formation:** customer problems, willingness to pay, procurement, and adoption.
6. **Complementary assets:** infrastructure, supply chains, standards, skills, and institutions.
7. **Business-model evolution:** how products and services were commercialised.
8. **Value-chain structure:** layers, bottlenecks, complements, and substitutes.
9. **Value capture:** which actors captured value, through which mechanisms, and with what evidence.
10. **Failure modes and counterevidence:** delays, bankruptcies, abandoned approaches, constraints, and competing explanations.
11. **Mechanism analysis:** causal explanation and scope conditions.
12. **Forecasting exercise:** one or more dated historical cutoffs and questions that could have been forecast at each cutoff.
13. **Outcome assessment:** current resolution, confidence, and unresolved questions.
14. **References and data limitations.**

## 7. Sampling and dataset composition

The first dataset is a pilot, not a representative sample of all industrial history.

The initial pilot cases proposed in the protocol are:
- commercial aviation;
- semiconductors;
- personal computing;
- commercial internet;
- solar photovoltaics.

Add cases that failed, stalled, or were displaced. Otherwise, the dataset will overrepresent successful industries and encourage survivorship bias.

Before expanding the sample:
- define inclusion and exclusion rules;
- specify the sampling frame and time period;
- record why each case was selected;
- identify missing geographies and sectors;
- distinguish illustrative cases from a sample intended for statistical inference.

Do not claim general forecasting performance from a small convenience sample.

## 8. Quality assurance

Each case should pass review for:

- clear unit of analysis and boundaries;
- adequate primary and independent sources;
- event dates distinguished from public availability dates;
- explicit evidence for outcome classification;
- coverage of failures and counterevidence;
- value-chain and value-capture evidence;
- separation of facts, reported claims, and analyst interpretations;
- consistent taxonomy assignments;
- reproducible references and calculations.

Where feasible, two researchers should independently classify a subset of cases and compare disagreements. Record disagreements rather than hiding them through premature consensus.

## 9. Initial acceptance criteria

A case can enter the accepted pilot dataset when:

1. its unit of analysis and geography are explicit;
2. the observation horizon and outcome code are justified;
3. a dated timeline is supported by traceable sources;
4. event time and public availability time are distinguished for backtest-relevant evidence;
5. both supporting and disconfirming evidence are represented;
6. the value chain is described, even if value-capture data are incomplete;
7. at least one plausible causal mechanism and one alternative explanation are documented;
8. known data gaps are listed.

A case may be accepted with incomplete quantitative data, but missing data must be visible and must constrain the claims made from it.

## 10. Initial build sequence

1. Freeze the pilot case selection criteria.
2. Create case records for the initial pilot cases.
3. Build source registries and event timelines.
4. Extract evidence signals with public availability dates.
5. Map technologies, applications, organisations, and value-chain positions using the taxonomy.
6. Write and review case dossiers.
7. Define historical forecast questions and cutoff dates.
8. Run a small temporal-integrity audit before any model-based backtest.

The dataset should be useful before automation. Begin with a small number of carefully sourced cases rather than a large collection of shallow summaries.

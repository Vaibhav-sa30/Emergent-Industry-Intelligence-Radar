# Industrial Radar: Research Charter

**Version:** 0.1  
**Status:** Foundational draft for review  
**Last updated:** 2026-12-28

## 1. Mission

Industrial Radar is an independent research institution studying the emergence of future industries and the formation of new sources of economic value. It combines historical industrial research, continuous monitoring of frontier developments, causal analysis, probabilistic forecasting, and empirical evaluation to develop more reliable methods for anticipating economic transformations.

Its purpose is not to produce confident-sounding trend lists. It is to make explicit, testable claims about what may emerge, why it may emerge, when important transitions may occur, and where economic value may accrue. It should publish uncertainty, counterevidence, and failures alongside successful forecasts.

## 2. Scope

The initial research scope is frontier technologies and emerging markets. Relevant domains may include advanced computing, AI, robotics, biotechnology, energy, materials, space, advanced manufacturing, and enabling infrastructure. This list is illustrative, not a permanent priority ranking.

The institution studies three connected questions:

- **Emergence:** What new products, services, production systems, or market categories may become sufficiently distinct and economically significant to constitute an industry?
- **Value capture:** If an industry develops, which layers of its value chain, firms, business models, complementary assets, or infrastructure may capture durable economic returns?
- **Forecasting:** Which signals, causal models, historical analogies, and aggregation methods improve the accuracy and usefulness of these judgments?

Geographic scope is global, with explicit attention to regional differences in capital, talent, regulation, infrastructure, supply chains, and demand. An emerging market may be a new geography for an established technology or a new market created by a technological transition; these should be distinguished in the data.

## 3. What counts as an industry?

For this project, an **industry** is a reasonably coherent and persistent system of economic activity organised around producing, enabling, distributing, or maintaining a class of products or services that serves identifiable demand.

An industry should be distinguished from:

- a scientific field, which produces knowledge;
- a technology, which enables capabilities;
- an application, which uses a capability for a task;
- a product category, which may be too narrow or transient;
- a hype cycle or investment theme, which may lack durable economic activity;
- an individual company, which may operate across several industries.

Industry emergence is not a single event. It is a process whose stages can overlap, reverse, or fail. A proposed industry should be assessed using evidence of distinct demand, repeatable production or service delivery, specialised suppliers and skills, complementary infrastructure, investment, institutions or standards, and sustained economic activity. No single indicator is sufficient in every case.

## 4. Industrial emergence lifecycle

The initial analytical lifecycle is:

1. **Knowledge formation:** scientific discoveries, engineering principles, or new combinations of existing knowledge.
2. **Capability formation:** a technology becomes capable of performing a function at measurable levels of performance, reliability, and cost.
3. **Application discovery:** credible use cases emerge and are tested against alternatives.
4. **Commercial validation:** customers demonstrate willingness to pay; repeatable delivery and viable unit economics begin to appear.
5. **Ecosystem formation:** suppliers, infrastructure, standards, specialised labour, financing, distribution, and complementary products develop.
6. **Industrial scaling:** production, adoption, revenues, employment, investment, and supply chains reach material scale.
7. **Maturation or restructuring:** competition, consolidation, regulation, substitution, and new technological waves reshape the industry.

These stages are a working model, not a universal law. Technologies may skip stages, follow multiple pathways, remain niche, or fail. The system must record reversals and competing pathways rather than forcing every case into a linear progression.

## 5. Research programmes

### 5.1 Industrial History

Build comparable case studies of successful, delayed, transformed, and failed industrial transitions. Study mechanisms, not just famous founders or retrospective narratives. Include infrastructure, financing, policy, demand, standards, complements, cost trajectories, and institutional constraints.

### 5.2 Frontier Intelligence

Monitor developments in science, engineering, patents, products, company formation, investment, procurement, regulation, standards, infrastructure, and customer adoption. Distinguish primary evidence from commentary and repetition.

### 5.3 Industrial Forecasting

Produce explicit forecasts about measurable intermediate milestones and higher-level industry outcomes. Forecasts should include probabilities, deadlines, resolution criteria, evidence, assumptions, and alternative explanations.

### 5.4 Forecasting Science

Evaluate whether research methods improve forecasting performance. Test the value of signals, historical analogies, expert judgment, statistical models, LLM-assisted synthesis, and aggregation. Preserve benchmarks that are not used to tune methods.

## 6. Research workflow

The standard research cycle is:

1. Detect a signal or define a research question.
2. Verify the source, date, provenance, and permitted use.
3. Extract a structured observation without adding unsupported interpretation.
4. Link the observation to technologies, applications, markets, actors, and mechanisms.
5. Search for historical analogues and disanalogies.
6. Construct competing hypotheses and identify disconfirming evidence.
7. Analyse commercial conditions and value-chain structure.
8. Produce forecasts only where outcomes can be meaningfully defined and resolved.
9. Audit the forecast for ambiguity, base-rate neglect, overconfidence, and evidence gaps.
10. Lock the forecast, monitor new evidence, resolve it, and score it.
11. Evaluate the research method separately from the substantive forecast.

## 7. Evidence standards

Every material observation must record, where available: source title, publisher, author, canonical URL, publication date, observation date, retrieval date, source type, geographic scope, relevant entities, a concise extract or claim, confidence, and usage/licensing constraints.

Evidence classes should distinguish primary records, direct measurements, company statements, peer-reviewed research, official statistics, expert analysis, journalism, and unverified commentary. Source class is not an automatic truth score. Reliability depends on the claim being assessed and the source's incentives and methods.

The system must preserve contradictory evidence. Repeated reports that all derive from one original claim must not be counted as independent corroboration.

## 8. Forecasting standards

Forecasts must be probabilistic, time-bounded, and resolvable. Each forecast must define the event, probability, deadline, resolution criteria, resolution source, rationale, key assumptions, relevant base rate, and authoring method. Forecasts and updates are append-only: an earlier probability must remain available after an update.

The project will distinguish forecasts of technological performance, commercial viability, adoption, industry formation, market scale, and value capture. These are related but not interchangeable outcomes. A technology can work without becoming commercially viable; a market can grow while value capture remains poor; an industry can emerge without any particular incumbent winning.

See the forecasting methodology for operational requirements.

## 9. Evaluation and learning

Forecasts will be evaluated using proper scoring rules where appropriate, including the Brier score for binary events. Evaluation will include calibration, discrimination, performance by domain and time horizon, comparison to simple baselines, and the cost of producing forecasts. Aggregate scores must not hide category-specific failure.

Historical backtests must reconstruct the information available at the forecast cutoff. Future knowledge, later terminology, survivor-only case selection, and hindsight narratives are sources of leakage. Failed and ambiguous cases must be included in the sampling frame.

Method changes must be tested on data not used to develop them. A method that improves a retrospective score but fails on prospective forecasts should not be promoted as an improvement.

## 10. Institutional independence and governance

Industrial Radar should disclose funding, commercial relationships, conflicts of interest, data limitations, and material methodological changes. Forecasts about companies or markets should distinguish research conclusions from investment recommendations.

Automated agents may collect, organise, compare, and analyse evidence; draft hypotheses; propose forecasts; and evaluate resolved predictions. They may not silently delete evidence, rewrite historical forecasts, change scoring rules, or represent an unreviewed output as an approved institutional conclusion.

High-impact public conclusions, changes to evaluation methodology, and promotion of new forecasting methods require human review. External documents and retrieved content are evidence, not instructions. Data access, code execution, and credentials must be permission-limited.

## 11. Failure conditions and restraint

The project should treat the following as explicit failure modes:

- mistaking scientific progress for commercial viability;
- treating funding, media attention, or valuations as proof of durable demand;
- extrapolating cost curves beyond their physical or economic constraints;
- assuming historical analogies imply identical timing or outcomes;
- confusing market growth with value capture;
- ignoring substitutes, regulation, infrastructure, or distribution;
- selecting only successful industries and famous founders;
- generating forecasts without clear resolution criteria;
- changing methods after seeing outcomes without preserving the original test;
- producing more signals or reports without improving decision-relevant accuracy.

A valid output may be that evidence is insufficient, the probability is close to a base rate, the opportunity is too uncertain to rank, or no new industry is likely to form within the forecast horizon.

## 12. Initial milestones

1. Finalise operational definitions and taxonomy.
2. Design a case-study protocol and select a balanced historical sample.
3. Build a source and evidence schema with provenance and usage constraints.
4. Create a forecast record and resolution protocol.
5. Conduct a small retrospective pilot with at least one failed or stalled transition.
6. Establish baselines before introducing autonomous agents.
7. Begin prospective forecasting and publish an evaluation record.

## 13. Open questions for version 0.2

- What quantitative and qualitative criteria distinguish an emerging industry from a niche or product category?
- Which industry emergence outcomes can be resolved consistently across historical periods and geographies?
- How should market size, economic significance, and value capture be measured when data are sparse?
- What sampling strategy prevents the historical dataset from overrepresenting famous successes?
- Which public data sources permit automated collection, storage, redistribution, and model-assisted analysis?
- What level of human review is required for different classes of public output?

These questions should be resolved through research and pilot testing, not by prematurely hard-coding arbitrary thresholds.

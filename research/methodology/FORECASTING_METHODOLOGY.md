# Forecasting Methodology: Minimum Standard

**Version:** 0.1  
**Status:** Draft protocol

## 1. Purpose

This document defines the minimum record and evaluation requirements for forecasts produced by Industrial Radar. It is deliberately model-agnostic. A forecast may be produced by a statistical model, structured expert judgment, an LLM-assisted process, or an ensemble, but its method and evidence must be recorded.

## 2. Forecast levels

Keep distinct forecast classes:

- **Technology:** a capability reaches a specified performance, reliability, or cost threshold.
- **Application:** a use case demonstrates performance against a stated alternative.
- **Commercial viability:** customers pay for repeatable delivery under defined economic conditions.
- **Adoption:** a product or service reaches a specified penetration or usage threshold in a defined market.
- **Industry formation:** a distinct and persistent system of specialised economic activity meets predeclared criteria.
- **Market scale:** revenue, output, employment, investment, or another specified measure crosses a threshold.
- **Value capture:** a specified value-chain layer or actor captures a defined share or level of economic returns.

Do not infer one class directly from another. For example, a technology milestone is evidence relevant to commercial viability, not proof of it.

## 3. Required forecast fields

Every forecast record must contain:

| Field | Requirement |
|---|---|
| Forecast ID | Stable unique identifier |
| Question | One unambiguous, outcome-focused question |
| Forecast class | One of the classes above |
| Probability | Number from 0 to 1, with timestamp |
| Target date | Date by which the event is assessed |
| Resolution criteria | Explicit conditions for YES, NO, or unresolved |
| Resolution source | Preferred authoritative source or source hierarchy |
| Geographic scope | Country, region, or global |
| Relevant market | Defined population, sector, or use case |
| Rationale | Concise reasoning and causal mechanism |
| Base rate | Relevant reference class and estimate, or reason unavailable |
| Supporting evidence | Linked evidence IDs |
| Counterevidence | Linked evidence IDs and strongest objections |
| Assumptions | Conditions on which the forecast depends |
| Method | Human, statistical, model-assisted, or ensemble; include versions |
| Author/reviewer | Responsible person or system and review status |
| Created at | Immutable creation timestamp |

If a question cannot be resolved reliably, rewrite it before forecasting or explicitly mark it exploratory and exclude it from scored performance.

## 4. Question design

A good question is specific, binary where possible, independently resolvable, and relevant. Avoid vague formulations such as "Will robotics take off?" Prefer a defined event, geography, metric, threshold, and deadline.

Do not pack several dependent claims into one question. Decompose a causal chain into intermediate forecasts when each step can be resolved independently. For example:

1. Will a specified system reach a defined reliability threshold in a defined test?
2. Will at least a specified number of paying customers deploy it in the target market?
3. Will deployments cross a stated scale threshold by a deadline?
4. Will the resulting activity meet the project's industry-formation criteria?

## 5. Probability and updates

Probabilities represent current belief given available evidence, not confidence in the prose. Use the full 0–1 range when justified. Avoid defaulting to 50% when the evidence is simply weak; consider base rates and the possibility that the question is poorly specified.

Every update must append a new record with timestamp, previous probability, new probability, evidence added or removed from consideration, and explanation. Never overwrite the original forecast. Material updates should explain what changed and why.

## 6. Scoring

For a binary outcome, use the Brier score:

BS = (1/N) × Σ(pᵢ − oᵢ)²

where pᵢ is the forecast probability and oᵢ is 1 for YES and 0 for NO. Lower is better; 0 is perfect. Report sample size and uncertainty. Do not compare scores across materially different question sets without qualification.

Also report:

- calibration: among events assigned similar probabilities, how often did they occur?
- discrimination: did the forecaster assign higher probabilities to events that occurred?
- performance by forecast class, domain, and horizon;
- comparison with base-rate and simple-model baselines;
- resolution rate and proportion of questions judged ambiguous;
- forecast volume and research cost, to expose incentives to generate many low-value questions.

For continuous outcomes, choose an appropriate proper scoring rule and define it before evaluation. Do not retrofit a score after observing results.

## 7. Baselines and comparison

At minimum, compare forecasts against a base-rate baseline. Where feasible, add a simple trend or statistical baseline and an independent human or model forecast. LLM-generated probabilities must not be treated as inherently calibrated. Evaluate them prospectively.

## 8. Historical backtesting

For every historical test, specify a forecast cutoff date and reconstruct only information that was publicly available by that date. Preserve archived sources or snapshots where possible. Exclude later interpretations, outcome labels, and hindsight-derived descriptions from the forecasting input.

Use time-based holdouts. Keep a final untouched test set. Record case-selection criteria before examining outcomes. Include failures, delays, substitutions, and technologies that never became industries. Document missing historical evidence and do not treat missing records as evidence of absence.

## 9. Industry-level forecasts

Industry emergence often cannot be represented by one clean binary event. Decompose it into observable indicators and define an explicit composite resolution protocol before forecasting. Candidate dimensions include distinct demand, repeatable production, specialised suppliers, dedicated infrastructure, standards or institutions, sustained revenue or output, and persistence over time.

Do not choose universal numerical thresholds until pilot cases demonstrate that they are meaningful across sectors and periods. Report the component indicators separately so a composite score cannot conceal disagreement.

## 10. Publication and audit

A published forecast should include its question, probability, target date, resolution criteria, rationale, strongest counterargument, evidence references, and update history. Clearly label exploratory judgments, unresolved questions, and forecasts that have not been independently reviewed.

Forecasts, resolutions, and scoring rules are versioned. Corrections should be appended with an explanation; historical records remain available.

# Industrial Taxonomy v0.1

**Status:** Initial working taxonomy  
**Version:** 0.1.0  
**Purpose:** Provide a stable, extensible classification system for research on frontier technologies, emerging markets, industry formation, and economic value capture.

## 1. Design principles

Industrial Radar studies how technological capabilities become economically significant systems of production, exchange, and service delivery. Its taxonomy must represent that process without assuming that every technology becomes an industry.

1. **Separate concepts that answer different questions.** A technology is not an application; an application is not a market; a market is not necessarily an industry.
2. **Use multiple axes.** A single hierarchical tree cannot represent convergence, shared infrastructure, or firms operating across value chains.
3. **Permit many-to-many relationships.** One capability may support many applications, and one application may depend on several capabilities.
4. **Keep classification separate from assessment.** Category membership does not imply maturity, importance, commercial viability, or probability of success.
5. **Preserve historical meaning.** Categories are versioned. A taxonomy change must not silently rewrite old observations or forecasts.
6. **Allow negative findings.** A signal can be classified without being treated as evidence that a new industry will form.
7. **Make geography and time explicit.** Industry formation and value capture can differ across jurisdictions and periods.
8. **Avoid premature granularity.** Create a category when it improves retrieval, analysis, or forecasting, not merely because a new company uses a new label.

## 2. What counts as an industry?

For this project, an **industry** is a sustained and economically meaningful system of specialised production or service provision, supported by identifiable demand, firms or organisations, complementary inputs and infrastructure, and repeatable transactions.

An emerging industry is a candidate system in which these elements are forming but have not yet stabilised.

A technology, scientific field, product, company, market narrative, or temporary investment theme is not automatically an industry. Evidence of industry formation should include several of the following:

- recurring customer demand and identifiable buyers;
- specialised suppliers, producers, or service providers;
- a recognisable value chain and complementary assets;
- repeatable commercial transactions or procurement;
- dedicated infrastructure, standards, skills, or institutions;
- distinct cost structures, business models, or competitive dynamics;
- sustained economic activity beyond isolated demonstrations or speculative funding.

This is an operational definition for research. It should be tested and refined against historical cases.

## 3. Taxonomy axes

Each research object may have one or more labels on each applicable axis. Axes are independent; do not force an object into one exclusive category.

### A. Technology and knowledge domain

What body of science, engineering, or technical infrastructure is involved?

Initial top-level domains:

- Artificial intelligence and computational systems
- Robotics, automation, and autonomous systems
- Semiconductors and advanced computing hardware
- Biotechnology and synthetic biology
- Pharmaceuticals and advanced therapeutics
- Energy generation, storage, and conversion
- Climate, environmental, and adaptation technologies
- Advanced materials and chemical processes
- Advanced manufacturing and industrial equipment
- Space systems and services
- Sensors, photonics, and measurement
- Telecommunications, networks, and connectivity
- Quantum technologies
- Cybersecurity and digital trust infrastructure
- Financial, payment, and market infrastructure
- Other / unclassified

These are navigation categories, not claims that each domain is or will become a distinct industry. A project can span several domains.

### B. Capability

What can the technology or system do?

Capabilities should be phrased as functions rather than product names. Examples:

- generate, classify, predict, or transform information;
- reason, plan, or make decisions under constraints;
- perceive, locate, or measure physical phenomena;
- manipulate objects or environments;
- manufacture or synthesise materials;
- store, convert, transmit, or manage energy;
- edit, design, or deliver biological systems;
- move people, goods, or information;
- verify identity, provenance, integrity, or compliance;
- coordinate transactions, resources, or distributed processes.

Capability labels should be specific enough to support comparison across different technologies. Record the underlying technical mechanism separately where known.

### C. Application and use case

What task or problem is the capability applied to?

Examples:

- industrial inspection and quality control;
- warehouse picking and logistics;
- drug discovery and development;
- grid balancing and long-duration storage;
- precision agriculture;
- construction and infrastructure maintenance;
- scientific research automation;
- enterprise knowledge work;
- carbon measurement and removal;
- satellite-based earth observation.

Applications should describe the task and operating context. Avoid adopting vendor marketing language as a category without independent justification.

### D. Customer and demand segment

Who experiences the problem, purchases the solution, or controls adoption?

Initial segments:

- consumers and households;
- small and medium businesses;
- large enterprises;
- industrial manufacturers;
- utilities and energy providers;
- healthcare providers and patients;
- governments and public agencies;
- defence and security organisations;
- research and educational institutions;
- infrastructure operators;
- financial institutions;
- other specialised buyers.

Where useful, add industry vertical, buyer type, budget owner, end user, and procurement route as separate attributes.

### E. Market and industry category

What economic activity or market is taking shape?

This axis should be conservative. Use provisional labels for candidate markets until evidence supports a more stable industry category.

For each candidate industry, record:
- a concise name;
- scope and inclusion criteria;
- exclusions and adjacent categories;
- products or services exchanged;
- typical buyers and suppliers;
- principal substitutes;
- evidence that makes it economically distinct;
- date first observed and taxonomy version.

Do not infer industry status from a category label alone.

### F. Value-chain position

Where does an organisation or activity sit in the production and delivery system?

Initial positions:

1. Raw materials and primary inputs
2. Scientific research and intellectual property
3. Design tools and engineering software
4. Capital equipment and production tools
5. Components and subassemblies
6. Compute, data, energy, and physical infrastructure
7. Core technology or process providers
8. Platforms and orchestration layers
9. Systems integration and deployment
10. Product manufacturers and service operators
11. Distribution, sales, and customer access
12. Maintenance, monitoring, and lifecycle services
13. Financing, insurance, and risk transfer
14. Standards, testing, certification, and regulatory services
15. Recycling, recovery, and end-of-life services

An organisation can occupy multiple positions. Track the activity or business unit when a company-level label would be misleading. Value-chain position is essential for analysing who captures economic value.

### G. Geography and institutional context

Record geography at the level relevant to the claim:

- global;
- region or economic bloc;
- country;
- state or province;
- local market or industrial cluster.

Also capture relevant institutional conditions separately: regulation, subsidies, public procurement, trade restrictions, standards, infrastructure access, and local content rules. Do not use geography as a proxy for these mechanisms.

### H. Evidence and signal type

Classify what kind of observation has been collected. Multiple labels are allowed.

- scientific publication or research result;
- patent, licence, or intellectual property;
- technical demonstration or benchmark;
- cost, performance, or reliability improvement;
- prototype, pilot, or production milestone;
- startup formation or company activity;
- funding, investment, or financing;
- customer trial, purchase, or adoption;
- procurement contract or public programme;
- supply-chain capacity or constraint;
- infrastructure buildout;
- workforce, skills, or educational pipeline;
- regulation, standards, or legal decision;
- market price, revenue, or financial disclosure;
- partnership, acquisition, or strategic alliance;
- social acceptance or behavioural change;
- failure, cancellation, shutdown, or negative result.

A signal type describes the evidence source or event. It does not encode reliability or importance; those are separate fields.

## 4. Lifecycle and maturity: separate assessment fields

Maturity is not a taxonomy axis. It is a time-varying assessment of a particular technology, application, or candidate industry in a defined geography.

Use the following provisional stages:

| Stage | Operational interpretation |
|---|---|
| Research | Scientific or engineering work; no demonstrated practical system |
| Proof of concept | Core principle demonstrated under limited conditions |
| Prototype | Integrated system exists, with important limitations |
| Pilot | Tested in a relevant operational environment |
| Early commercial | Initial paying customers or repeatable procurement |
| Scaling | Capacity, revenue, customers, or deployment expanding materially |
| Established | Sustained market with recognised suppliers and recurring demand |
| Consolidating | Growth slows; competition, standardisation, or consolidation dominates |
| Declining / displaced | Activity contracts or is displaced by substitutes |

Do not assume every candidate progresses linearly. Technologies can stall, regress, be displaced, or remain commercially viable in niches.

For every maturity assessment, record:
- the object being assessed (technology, application, or industry);
- geography;
- assessment date;
- evidence and source references;
- assessor and confidence;
- reasons for disagreement, if multiple assessments exist.

Keep **maturity**, **commercial viability**, **adoption**, **industry formation**, and **market size** as distinct variables.

## 5. Confidence and evidence quality

Confidence belongs to an observation or assessment, not to a taxonomy category.

Record at least:
- source reliability;
- source independence;
- directness of evidence;
- recency;
- reproducibility or corroboration;
- potential conflicts of interest;
- confidence in extraction and interpretation.

A press release, a patent filing, a peer-reviewed result, and a disclosed customer contract are different evidence types. None should automatically be treated as decisive. Preserve the original source and distinguish reported claims from independently verified facts.

## 6. Relationships between objects

The taxonomy should be implemented as a graph of typed relationships, even if the first database uses relational tables.

Useful relationship types include:

- enables;
- depends on;
- is applied to;
- substitutes for;
- complements;
- supplies;
- purchases;
- integrates;
- competes with;
- is regulated by;
- is financed by;
- is derived from;
- converges with;
- constrains;
- captures value from.

Relationships should have provenance and, where appropriate, validity dates and confidence. Avoid storing causal claims as unqualified facts. For example, “lower battery costs enable grid storage adoption” is a hypothesis about a mechanism and should link to evidence and counterevidence.

## 7. Illustrative classifications

These examples demonstrate how the axes work. They are not forecasts or endorsements of industry emergence.

### Example 1: Industrial robotics

- **Technology domains:** robotics and automation; sensors and measurement; AI and computational systems.
- **Capabilities:** perception, manipulation, navigation, planning.
- **Applications:** machine tending, inspection, warehouse picking.
- **Customers:** manufacturers, logistics operators.
- **Market categories:** industrial robots; robotic integration services; warehouse automation.
- **Value chain:** components, equipment, software, integration, operations, maintenance.
- **Evidence:** benchmark results, pilot deployments, customer contracts, production capacity.
- **Maturity:** assessed separately for each application and geography.

### Example 2: Long-duration energy storage

- **Technology domains:** energy storage; advanced materials; power electronics.
- **Capabilities:** store and discharge energy over extended periods.
- **Applications:** renewable integration, grid reliability, industrial backup.
- **Customers:** utilities, grid operators, large energy users.
- **Market categories:** candidate long-duration storage market; potentially several distinct technology-specific markets.
- **Value chain:** materials, cells or storage media, power conversion, project development, integration, operation, recycling.
- **Evidence:** duration and efficiency tests, installed projects, procurement, cost data, grid rules.

### Example 3: AI-enabled drug discovery

- **Technology domains:** AI and computational systems; biotechnology; pharmaceuticals.
- **Capabilities:** molecular prediction, candidate generation, simulation, optimisation.
- **Applications:** target discovery, molecule design, trial optimisation.
- **Customers:** biotechnology firms, pharmaceutical companies, research institutions.
- **Market categories:** software and services, outsourced discovery, platform-enabled biotechnology. Whether these form a distinct industry is an empirical question.
- **Value chain:** data and compute, software, laboratory services, preclinical development, clinical development, licensing and therapeutics.
- **Evidence:** validated experimental results, development milestones, licensing agreements, clinical outcomes, repeat customers.

## 8. Data model implications

The first implementation should use a relational schema with explicit many-to-many join tables. A graph database is not required at this stage.

Suggested conceptual entities:

- taxonomy_versions
- taxonomy_concepts (axis, code, label, definition, parent, status, valid dates)
- research_objects (technology, capability, application, market, organisation, industry candidate)
- object_concept_assignments (object, concept, valid dates, confidence, rationale)
- object_relationships (source object, relationship type, target object, dates, confidence, evidence)
- geographies
- maturity_assessments
- evidence_signals
- signal_taxonomy_assignments
- sources

Keep source records and evidence signals distinct. One source can support several signals; one signal can be corroborated by several sources.

Every assignment and relationship should be traceable to a source or an explicit analyst judgement. Store the taxonomy version used at the time of classification.

## 9. Governance and versioning

- Use stable concept codes; labels may change without changing identity.
- Mark concepts as active, deprecated, merged, or split. Never silently delete them.
- Record the version used by every historical case, signal, and forecast.
- When a concept is split or merged, preserve mappings from old concepts to new ones.
- Require a short rationale and examples for new top-level categories.
- Review the taxonomy periodically, and also when repeated classification failures show that it is inadequate.
- Do not create a new industry category solely because a company describes itself that way.
- Keep an unclassified route so data collection does not force false precision.

## 10. Initial implementation decisions

For v0.1:

1. Implement axes and concepts as data, not hard-coded application logic.
2. Support multiple assignments per object and per axis.
3. Make maturity assessments dated and geography-specific.
4. Store evidence and source provenance independently.
5. Use controlled relationship types, with an extensible registry.
6. Preserve taxonomy versions and historical assignments.
7. Start with a small controlled vocabulary and expand only when research needs justify it.

## 11. Questions for validation

Before freezing v1.0, test the taxonomy against:
- historical industries that formed gradually;
- technologies that achieved technical success but did not create a large market;
- markets that emerged through regulation or procurement;
- industries built around infrastructure and standards rather than a single breakthrough;
- failed and displaced technologies;
- firms that capture value in several layers of one value chain;
- the same technology deployed at different maturity levels across countries.

A taxonomy is useful only if it improves retrieval, comparison, explanation, and forecasting. Its quality should be evaluated by how consistently independent researchers can classify the same cases and how well the resulting structure supports longitudinal analysis.

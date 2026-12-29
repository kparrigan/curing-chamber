# DIY Charcuterie Curing Chamber — Milestone Roadmap

**Monitoring subsystem:** J.A.R.V.I.S. (Just Another Refrigerator Validation and Instrumentation System)  
**Status:** Planning, procurement and software development — alternative roadmap for review  
**Last updated:** 2026-12-28

## 1. Purpose

Deliver an independently controlled indoor curing chamber for 10–20 lb batches, with remote environmental monitoring, historical telemetry and alerts through J.A.R.V.I.S.

This roadmap is organized around **measurable project outcomes and readiness gates**, rather than individual installation and implementation tasks. It is an alternative to the existing [phase-based roadmap](roadmap.md), not a replacement until adopted.

The [requirements](requirements.md) establish what must be achieved; the [architecture](architecture.md) describes how the system is organized. Detailed implementation tasks can be tracked in GitHub Issues and grouped into milestones. Verification procedures and evidence belong in the [validation documentation](../validation/).

## 2. Workstreams and Dependencies

Two workstreams advance in parallel: physical chamber construction and J.A.R.V.I.S. software. Their work converges during instrumentation and integrated commissioning.

```mermaid
flowchart TB
    Start["Project planning"]
    subgraph Physical["Physical chamber"]
        direction TB
        M1["M1 · Cabinet accepted"]
        M4["M4 · Baseline characterized"]
        M5["M5 · Physical chamber integrated"]
        M1 --> M4 --> M5
    end
    subgraph Monitoring["J.A.R.V.I.S."]
        direction TB
        M2["M2 · Software MVP demonstrated"]
        Path["Initial telemetry path available"]
        M3["M3 · Instrumentation commissioned"]
        Path --> M2
        Path --> M3
    end
    Start --> M0["M0 · Procurement ready"]
    Start --> Path
    M0 --> M1
    M1 -->|Cabinet installation| M3
    M3 --> M4
    M5 --> M6["M6 · Integrated validation passed"]
    M2 --> M6
    M6 --> M7["M7 · Pilot batch started"]
    M7 --> M8["M8 · Pilot batch evaluated"]
    M8 --> Future["Operational improvements"]
```

Sensor bench development can start before delivery. The diagram shows the dependency for completing instrumentation commissioning, not when the work must begin.

## 3. Milestones

### M0 — Procurement Ready

**Objective:** Select an appropriate cabinet and establish the project baseline.

**Dependencies:** None; proceeds alongside software development.

**Deliverables:**

- Initial requirements, architecture and BOM.
- Confirmed installation footprint and cabinet selection.
- Manufacturer clarification of intended-use suitability, automatic restart, external switching and warranty considerations.
- Initial environmental performance targets and procurement plan.

**Exit gate:** Cabinet suitability, fit, compatibility concerns and procurement arrangements are adequately established. The Whynter CBM-815WS remains the preferred candidate; the Yeego YG-SC-240 remains an alternative until a selection is confirmed. If suitability cannot be established, choose an appropriate alternative.

### M1 — Cabinet Accepted

**Objective:** Establish that the delivered, unmodified refrigerator is fit for the intended project before the return opportunity expires.

**Dependencies:** M0 and delivery.

**Deliverables:**

- Documented inspection and refrigerator acceptance results, including sealing, noise, factory performance and restart behavior.
- Recorded keep/return decision.

**Exit gate:** No significant defects or unresolved compatibility concerns; fit, performance and restart behavior are acceptable. No permanent modifications made.

### M2 — J.A.R.V.I.S. Software MVP Demonstrated

**Objective:** Demonstrate independent remote monitoring before relying on the physical chamber.

**Dependencies:** Requirements baseline and initial telemetry path; no physical hardware dependency.

**Deliverables:**

- Telemetry simulator and end-to-end Azure ingestion, persistence and data access.
- Native Android monitoring, historical views and diagnostics.
- Deterministic alerting, configuration, event history and remote notifications.
- Initial cloud cost and retention assessment, retaining raw telemetry for commissioning and subsequent analytics.

**Exit gate:** Software MVP acceptance criteria are satisfied using representative simulated data, including abnormal and missing readings, alert behavior and authenticated access.

### M3 — Instrumentation Commissioned

**Objective:** Establish a trustworthy independent source of environmental telemetry.

**Dependencies:** Cabinet accepted for final installation; initial cloud telemetry path available. Bench work can begin earlier, and remaining software MVP work can continue concurrently.

**Deliverables:**

- Independent internal temperature/RH measurements at upper, middle and lower positions, plus external ambient reference.
- Operational edge acquisition and end-to-end real telemetry.
- Documented sensor reference checks, communication recovery and measurement freshness.

**Exit gate:** Sensor agreement and installation are acceptable, actual readings reach the monitoring system, and missing or delayed telemetry is correctly represented. Acquisition and buffering behavior meet the applicable requirements.

### M4 — Baseline Environment Characterized

**Objective:** Understand the stock cabinet before making environmental-control changes.

**Dependencies:** M1 and M3.

**Deliverables:**

- Baseline dataset describing temperature, humidity, spatial variation, cycling, recovery and ambient conditions.
- Documented limitations and evidence-based recommendations for supplemental temperature, airflow and humidity control.

**Exit gate:** Data are sufficient to determine what additional control equipment and adjustments are necessary. Findings guide the final component selection.

### M5 — Physical Chamber Integrated

**Objective:** Assemble a maintainable environmental-control and hanging system.

**Dependencies:** M4; mechanical planning may begin earlier.

**Deliverables:**

- Independent temperature and humidity regulation, with supplemental heating, dehumidification and airflow only as needed.
- Removable hanging supports, sensor and equipment mounts, and accessible cable and moisture management.
- Demonstrated environmental performance across the intended operating envelope under representative simulated loads.
- Initial operating, cleaning and maintenance instructions.

**Exit gate:** The integrated hardware satisfies preliminary environmental, electrical and mechanical checks, including verified load capacity and unobstructed airflow. Local control works without J.A.R.V.I.S. The final configuration is ready for formal validation.

### M6 — Integrated Validation Passed

**Objective:** Demonstrate operational readiness of the complete system before introducing meat.

**Dependencies:** M2 and M5, including verified real instrumentation from M3.

**Deliverables:**

- At least seven days of representative, meat-free operation in the final configuration, with predefined acceptance limits.
- Environmental performance and controlled failure/recovery verification.
- Requirement-to-test traceability and documented findings.
- Final operating and fault-response procedures, cloud usage review and explicit go/no-go decision.

**Exit gate:** Applicable mandatory requirements are verified, independent control and remote alerts work under tested conditions, and there are no unresolved safety or operational readiness issues. Repeat or extend validation where findings or configuration changes warrant it.

Environmental commissioning verifies system performance; it does not establish microbiological safety or validate a food preparation process.

### M7 — First Production Batch Started

**Objective:** Begin a modest pilot batch using the commissioned system and an independently validated, product-specific process.

**Dependencies:** M6 go decision and confirmation of all process-specific controls, measurements and safety requirements.

**Deliverables:**

- Selected validated process and batch record.
- Initial measurements and independently verified environmental settings.
- Monitoring and deviation-response plan.

**Exit gate:** All process prerequisites are satisfied and the initial batch is underway. The planned maximum 10–20 lb capacity is not the starting batch size.

### M8 — Pilot Batch Evaluated

**Objective:** Complete the pilot and establish lessons for subsequent operations.

**Dependencies:** M7; elapsed time depends on the selected validated process.

**Deliverables:**

- Complete production record with required process measurements, environmental history and documented deviations.
- Evaluation against the validated process's acceptance criteria.
- Prioritized improvements for later batches.

**Exit gate:** The process-specific outcome and corrective actions are documented. A successful environmental run or absence of alerts is not a substitute for meeting all applicable product safety criteria.

## 4. Indicative Schedule

| Period | Physical chamber | J.A.R.V.I.S. |
| --- | --- | --- |
| Before delivery | M0: procurement readiness | M2: simulator, Azure and Android development; M3 bench work if hardware is available |
| Week 1 | M1: acceptance; M3 and M4: instrumentation and baseline mapping | Real sensor integration, monitoring and verification |
| Week 2 | M5: environmental-control installation and mechanical design | Complete M2 and refine alerting, settings and diagnostics |
| Week 3 | Complete M5; begin M6 once the final configuration is stable | Integrated monitoring and failure/recovery tests |
| Week 4 | Complete M6 if evidence supports sign-off; potentially start M7 | Close validation findings and document operational baseline |
| Process-dependent | M8: evaluate pilot batch | Operational analysis and lessons learned |

The initial planning estimate is **3–4 weeks from refrigerator delivery to the start of the pilot batch**, assuming procurement, development and integration proceed in parallel. It excludes the duration of the curing process. Equipment delivery, replacement, iteration and additional validation may extend the schedule; readiness gates take precedence over dates.

## 5. Later Enhancements

Prioritize after operational experience; these are not gates for the initial MVP or pilot batch.

| Area | Potential enhancements |
| --- | --- |
| Reliability | Backup monitoring power, independent secondary alarm, energy and equipment-state monitoring |
| Production | Recipe profiles, batch records, automated weight tracking and historical comparisons |
| Analytics | Environmental anomaly detection, forecasting, predictive maintenance and sensor-drift analysis |
| Experience | Android refinements, camera, reporting and telemetry export |

Machine learning alerts supplement deterministic monitoring and never replace, override or suppress user-defined alerts. ML has no control authority in the planned system.

## 6. Project Tracking

Use GitHub milestones for the outcomes above and Issues for the individual tasks required to achieve them. Link verification evidence to requirement IDs and record decisions and lessons in the appropriate documentation.

| Document | Role |
| --- | --- |
| [System Requirements](requirements.md) | Required capabilities and acceptance criteria |
| [System Architecture](architecture.md) | System structure, boundaries and design direction |
| [Engineering Decisions](decisions/) | Decision rationale |
| [Bill of Materials](../hardware/bill-of-materials.csv) | Procurement details |
| [Testing and Validation](../validation/) | Test procedures, results and requirements traceability |
| [Build Diary](build-log/README.md) | Progress and lessons learned |
| [Operations](../operations/) | Operating and maintenance procedures |
| [Batches](../batches/) | Process-specific production records |

### Crosswalk to the existing phase-based roadmap

| Existing phase | Alternative milestone |
| --- | --- |
| 0 — Requirements, procurement and software development | M0, M2 |
| 1 — Refrigerator acceptance | M1 |
| 2 — Raspberry Pi monitoring | M2, M3 |
| 3 — Baseline mapping | M4 |
| 4–7 — Temperature, airflow, humidity and mechanical construction | M5 |
| 8 — Integrated validation | M6 |
| 9 — First production batch | M7, M8 |
| 10 — Optimization | Later enhancements |


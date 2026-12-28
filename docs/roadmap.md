# DIY Charcuterie Curing Chamber – Project Roadmap

**Monitoring subsystem:** J.A.R.V.I.S. (Just Another Refrigerator Validation and Instrumentation System)  
**Status:** Planning, procurement and software development  
**Last updated:** 2026-12-28

## Project Objectives

- Build a temperature- and humidity-controlled curing chamber.
- Accommodate 10–20 lb batches of trail bologna, fermented sausages and whole-muscle charcuterie.
- Target refrigerator capacity: approximately 8 cu. ft.
- Target refrigerator height: under 60 inches; verify width, depth, door swing and ventilation clearance at the intended indoor installation location.
- Maintain the environmental conditions required by the selected validated process, including the ability to reach approximately 70°F when required.
- Provide independent environmental monitoring, historical telemetry, near-real-time Android monitoring and remote alerts.
- Minimize permanent refrigerator modifications.
- Prioritize reliability, repairability, food safety, quiet operation and low ongoing cloud costs.

The [System Requirements](requirements.md) document defines the requirements and acceptance criteria. The roadmap describes their planned implementation sequence. Detailed design choices belong in [System Architecture](architecture.md) and [Engineering Decisions](decisions/); procurement details belong in the [Bill of Materials](../hardware/bill-of-materials.csv).

## Current Refrigerator Candidates

| Candidate | Nominal capacity | Status |
| --- | --- | --- |
| Whynter CBM-815WS | 8.1 cu. ft. | Preferred; purchase contingent on fit and manufacturer clarification |
| Yeego YG-SC-240 | Approximately 8.37 cu. ft. | Alternate; specifications and suitability to be verified |

The Whynter documentation identifies the cabinet as a beverage refrigerator and advises against storing perishables. Obtain clarification about suitability for the intended application, sustained humidity, external power switching, automatic restart and warranty implications before committing to this model. Independent monitoring cannot establish a cabinet's suitability for food use.

## Phase 0 – Requirements, Procurement and Software Development

**Estimated duration:** Parallel with hardware selection and delivery; initial software work may take several days or longer.

### Requirements and procurement

- [ ] Consolidate and review project requirements.
- [ ] Measure the planned installation footprint, including door swing, clearance around existing pot and pan storage, and manufacturer-required ventilation.
- [ ] Obtain manufacturer clarification on refrigerator suitability, automatic restart, settings retention and compatibility with external switching.
- [ ] Confirm return policy, seller, delivery arrangements, and model-specific documentation.
- [ ] Establish initial environmental performance targets and test criteria based on intended validated recipes.
- [ ] Build the bill of materials; purchase independent bench hardware while deferring cabinet-dependent components until fit, performance and compatibility are understood.
- [ ] Establish the repository, project documentation, build diary and engineering decision records.

### J.A.R.V.I.S. software MVP — parallel workstream

Development can begin before the refrigerator or Raspberry Pi arrives.

- [ ] Establish the source structure for edge, cloud, Android and simulation code.
- [ ] Define telemetry schema, sensor identity, measurements, units, UTC timestamps and quality flags.
- [ ] Implement a telemetry simulator that produces normal data, missing readings, delayed/replayed measurements and abnormal conditions.
- [ ] Establish Azure HTTP ingestion using C#/.NET; validate and persist telemetry using the selected storage service.
- [ ] Implement authenticated APIs for latest readings, historical data, configuration and health.
- [ ] Build the native Android application using the existing UI mockups as the initial design: Overview, History, Alerts and More, with sensor and diagnostic detail views.
- [ ] Implement manual threshold rules, configurable persistence, telemetry freshness and remote notifications.
- [ ] Test acknowledgement and resolution as separate states.
- [ ] Define cloud budget and retention policy; measure actual usage before setting a long-term retention limit.

**Initial operating targets:** 15-second local sampling, 30-second batched HTTPS uploads, configurable intervals, and approximately 15-second Android refresh while the relevant screen is visible. Support 15-second uploads for future testing if cost and execution measurements permit. Retain raw telemetry initially to support later engineering analysis and machine learning. Monitoring thresholds must be distinct from physical control setpoints.

**Completion criteria:**

- [ ] Preferred refrigerator is suitable for the intended application, fits the installation location, and is acceptable for procurement; otherwise select a better-supported alternative.
- [ ] Initial documentation and BOM are established.
- [ ] Simulated telemetry can be ingested and displayed in Android. The remaining MVP functionality may continue in parallel with physical phases, but must be operational before integrated validation is complete.

## Phase 1 – Refrigerator Acceptance Testing

**Estimated duration:** 2–3 days after delivery, allowing for any manufacturer-required settling period and other start-up instructions.

- [ ] Inspect the refrigerator for shipping damage, model accuracy, cabinet condition and missing parts.
- [ ] Inspect the door gasket and verify proper sealing.
- [ ] Verify compressor and internal fan operation.
- [ ] Evaluate operating noise and vibration in the installation environment.
- [ ] Verify the factory temperature range and characterize factory display error against an independent reference.
- [ ] Verify comparable readings are repeatable; an offset is acceptable only if characterized and actual conditions are independently verified.
- [ ] Verify automatic power restoration behavior under manufacturer-approved conditions, observing required restart delays.
- [ ] Verify temperature setpoint retention.
- [ ] Retain packaging until acceptance testing and any return decision are complete.
- [ ] Document findings and retain measurements for the return or keep decision.

**Completion criteria:**

- [ ] Refrigerator operates reliably with no significant defects.
- [ ] Noise, fit, temperature performance and restart behavior are acceptable.
- [ ] Manufacturer compatibility concerns are resolved.
- [ ] No permanent modifications have been made.
- [ ] A documented keep/return decision has been made.

## Phase 2 – Raspberry Pi Monitoring System

**Estimated duration:** 1–2 days for initial sensor assembly and bench acquisition; software integration and commissioning may take additional days. Begin bench work in Phase 0 if hardware is available.

### Hardware

- [ ] Raspberry Pi 4 Model B, 2 GB RAM (current candidate), appropriate USB-C power supply, case and high-endurance microSD.
- [ ] Four combined temperature/RH sensors (current candidate: SHT45 with PTFE): top, middle, bottom, and external ambient.
- [ ] I2C multiplexer and connectorized wiring; validate cable length, signal integrity and sensor positioning before final installation.
- [ ] Vented sensor protection, mounts and cable routing appropriate for the environment.
- [ ] Keep Raspberry Pi, multiplexer and unsuitable electrical components outside the chamber.
- [ ] Optional plug-in power meter for validation, if appropriately rated for the appliance.

### Edge software and integration

- [ ] Implement Python sensor acquisition on a configurable 15-second local interval.
- [ ] Identify all measurements by sensor, placement and timestamp.
- [ ] Implement persistent local buffering (provisionally SQLite), retry and recovery after temporary network or cloud failures.
- [ ] Upload all collected telemetry in 30-second batches by default, retaining original measurement timestamps.
- [ ] Report gateway heartbeat, missing sensor data, acquisition failures and pending buffered records.
- [ ] Configure automatic startup after device reboot.
- [ ] Connect real telemetry to the Azure backend and Android application developed in Phase 0.
- [ ] Verify historical charts, latest readings, chamber uniformity, room reference readings, alert rules and offline/stale states.
- [ ] Verify remote notifications without requiring the Android app to remain open.
- [ ] Record raw telemetry and known operating events to create a useful engineering dataset.

**Design principle:** J.A.R.V.I.S. monitors the chamber independently. Dedicated temperature and humidity controllers must remain operational if the Pi crashes, loses power or loses network connectivity. No remote appliance control in the MVP.

**Completion criteria:**

- [ ] Four sensor readings are verified against suitable independent references.
- [ ] Historical data collection, persistent buffering and cloud ingestion are operational.
- [ ] Android dashboard is operational with meaningful measurement timestamps.
- [ ] Remote alerts are successfully tested, including sensor failures and stale data.
- [ ] Communication loss, recovery and replay are verified without fabricated data or misleading healthy states.

## Phase 3 – Baseline Environmental Mapping

**Estimated duration:** 3–5 days.

The goal is to understand the unmodified refrigerator before adding environmental-control components.

- [ ] Characterize the stock refrigerator across its applicable operating range.
- [ ] Measure vertical temperature and humidity gradients.
- [ ] Record minimum, maximum, mean and variation in temperature and RH.
- [ ] Measure temperature fluctuations during compressor cycling.
- [ ] Observe compressor operating frequency and duration where directly measurable; do not present an inference based on temperature alone as measured compressor state.
- [ ] Evaluate natural humidity levels and observe condensation and drainage behavior.
- [ ] Evaluate stock internal fan operation.
- [ ] Measure recovery time following representative door openings.
- [ ] Compare interior conditions with ambient room conditions.
- [ ] Characterize sensor agreement, timestamp alignment and measurement uncertainty.
- [ ] Record baseline data, charts and test conditions in the validation documentation.
- [ ] Determine which additional environmental controls are actually required.

**Completion criteria:**

- [ ] Baseline environmental data collected.
- [ ] Temperature and RH uniformity characterized.
- [ ] Cooling and airflow limitations identified.
- [ ] Additional control requirements established.
- [ ] Findings reviewed before purchasing or implementing optional components.

## Phase 4 – External Temperature Control

**Estimated duration:** 1–2 days, excluding procurement and extended testing.

- [ ] Confirm an appropriately rated external temperature controller, such as the Inkbird ITC-308, is compatible with the selected refrigerator.
- [ ] Verify appliance electrical ratings, startup current compatibility, manufacturer-approved switching behavior and required compressor restart delay.
- [ ] Configure compressor restart protection according to equipment specifications.
- [ ] Position and verify the independent temperature-control probe.
- [ ] Configure heating and cooling differentials appropriate for the verified process requirements.
- [ ] Determine whether supplemental heating is required.
- [ ] Select suitable, appropriately rated heating equipment with independent overtemperature protection if necessary; do not use improvised heating devices.
- [ ] Test actual measured temperature stability throughout the intended operating envelope.
- [ ] Verify ability to maintain approximately 70°F when required by a selected validated process, within the approved system operating envelope.

**Completion criteria:**

- [ ] Reliable external temperature regulation.
- [ ] Compressor protected against short cycling.
- [ ] Heating and cooling operate appropriately without unnecessary competition.
- [ ] Temperature controller operates independently of J.A.R.V.I.S.
- [ ] Electrical and thermal compatibility documented.

## Phase 5 – Air Circulation

**Estimated duration:** 1–2 days, with further iteration alongside humidity control and mechanical installation as needed.

- [ ] Evaluate baseline data to determine whether existing circulation is sufficient.
- [ ] Select independently powered, appropriately rated low-voltage circulation fans only if needed.
- [ ] Experiment with fan placement and speed.
- [ ] Measure temperature and RH uniformity before and after adjustments.
- [ ] Evaluate circulation around proposed meat hanging locations using representative simulated loads.
- [ ] Avoid excessive direct airflow over product positions.
- [ ] Evaluate noise, vibration and potential condensation exposure.

**Completion criteria:**

- [ ] Gentle, reasonably uniform air circulation.
- [ ] Acceptable temperature and humidity gradients.
- [ ] No significant stagnant zones or unacceptable direct airflow identified.
- [ ] No excessive fan noise, vibration or unsuitable electrical exposure.

If stock airflow satisfies the acceptance criteria, supplemental fans are not required.

## Phase 6 – Humidity Control

**Estimated duration:** 3–5 days, excluding equipment delivery or substantial redesign.

- [ ] Select an independent humidity controller, such as the Inkbird IHC-200.
- [ ] Determine humidification and active dehumidification requirements based on baseline testing.
- [ ] Select a suitable humidifier; verify low-output adjustment, restart after power interruption, reservoir protection, cleaning and intended-use compatibility.
- [ ] Select a dehumidifier only if needed; verify moisture removal at actual chamber temperatures, reservoir behavior, restart and suitability. Warm-room capacity ratings alone are insufficient.
- [ ] Position the independent humidity controller probe.
- [ ] Configure humidification and dehumidification differentials.
- [ ] Evaluate condensation, drainage, reservoir capacity and maintenance.
- [ ] Test humidity recovery following representative door openings.
- [ ] Evaluate interaction among temperature, humidity and airflow controls.
- [ ] Arrange components to protect electrical connections and avoid direct mist on product, probes or unsuitable electronics.

**Completion criteria:**

- [ ] Stable recipe-specific humidity conditions within the defined operating envelope.
- [ ] Acceptable humidity uniformity.
- [ ] No excessive condensation, uncontrolled water accumulation or electrical exposure.
- [ ] Humidity controller operates independently of J.A.R.V.I.S.
- [ ] Reservoir maintenance and cleaning procedures documented.

## Phase 7 – Mechanical Construction

**Estimated duration:** 1–2 days; design may begin earlier once cabinet dimensions and equipment footprints are known.

- [ ] Design removable stainless steel hanging rods or rack system.
- [ ] Verify cabinet support points and mechanical load capacity; do not assume stock shelf supports are suitable for suspended loads.
- [ ] Select food-contact suitable sausage hooks and supports.
- [ ] Install removable drip tray.
- [ ] Design and install protected, vented sensor mounts.
- [ ] Mount supplemental fans if required.
- [ ] Organize humidification and dehumidification equipment.
- [ ] Organize electrical components and cables with suitable routing and strain relief.
- [ ] Preserve cabinet ventilation, internal airflow paths, door seal and access for cleaning and maintenance.
- [ ] Verify hanging capacity and mechanical stability with representative simulated loads for intended batch sizes.

### Design principles

- Favor reversible modifications.
- Avoid drilling into refrigerator walls or modifying the sealed refrigeration system.
- Use corrosion-resistant, cleanable and suitable food-contact materials where applicable.
- Keep electrical connections protected from moisture and unsuitable equipment outside the cabinet.
- Maximize usable hanging space without obstructing airflow.
- Seek qualified assistance for tasks beyond the builder's competence.

**Completion criteria:**

- [ ] Mechanically stable hanging system with verified load capacity.
- [ ] Accessible environmental-control components and organized cabling.
- [ ] Easy cleaning and maintenance.
- [ ] Adequate space for intended batch sizes without obstructing airflow.
- [ ] No unresolved electrical or mechanical safety concerns.

## Phase 8 – Integrated System Validation

**Estimated duration:** At least 7 days of representative operation after the final configuration is assembled; extend or repeat testing if changes or failures invalidate the results.

Operate the complete chamber without meat using representative simulated loads. Define quantitative acceptance limits and test durations from the requirements and intended validated processes before testing. A week of operation is a proposed minimum observation period, not proof of long-term reliability.

### Environmental testing

- [ ] Temperature stability and vertical temperature gradients.
- [ ] Humidity stability and distribution.
- [ ] Air circulation and recovery after door openings.
- [ ] Compressor duty cycle where directly measurable.
- [ ] Condensation and drainage.
- [ ] Performance with representative simulated batch loads.
- [ ] Performance at multiple intended operating conditions.
- [ ] Repeatability of independent sensor readings and control-probe behavior.

### Controlled failure testing

Perform tests without meat, with safe procedures consistent with equipment instructions. Simulate hazardous failure conditions rather than deliberately creating unsafe electrical or thermal conditions.

- [ ] Power interruption and restoration.
- [ ] Internet connectivity loss and recovery.
- [ ] Raspberry Pi shutdown and automatic startup.
- [ ] Cloud ingestion interruption and subsequent telemetry replay.
- [ ] Monitoring sensor failure and partial sensor coverage.
- [ ] Controller sensor failure response, verified safely according to manufacturer instructions or through simulation.
- [ ] Empty humidifier reservoir and full dehumidifier reservoir where applicable.
- [ ] Out-of-range temperature or humidity alert behavior using safe test conditions or simulated telemetry.
- [ ] Remote alert delivery while the Android application is closed.
- [ ] Monitoring heartbeat and stale-data detection.
- [ ] Alert acknowledgement, deduplication and resolution; stale readings must not clear an active condition.
- [ ] Android loading, error, stale, partial and offline states.
- [ ] Review actual Azure usage and billing against the expected workload.

**Completion criteria:**

- [ ] At least one week of reliable representative integrated operation.
- [ ] Environmental conditions meet predefined requirements for intended validated processes.
- [ ] Failure modes, recovery procedures and alert limitations are documented.
- [ ] Independent controllers remain operational without J.A.R.V.I.S.
- [ ] Alerts and notifications operate correctly under tested conditions.
- [ ] Software MVP acceptance criteria are satisfied, or any deferred nonessential features are documented.
- [ ] No unresolved electrical, mechanical or environmental safety concerns.
- [ ] Test results recorded in [Testing and Validation](../validation/) and linked to the applicable requirements.
- [ ] Explicit go/no-go decision before introducing meat.

Environmental commissioning demonstrates chamber behavior. It does not validate the microbiological safety of a curing process.

## Phase 9 – First Production Batch

**Entry gate:** Phase 8 complete, equipment suitability established, process-specific requirements understood, and operating and fault-response procedures available.

- [ ] Select a validated charcuterie process appropriate to the product and available equipment.
- [ ] Begin with a modest test batch rather than the maximum chamber capacity.
- [ ] Verify all process-specific curing and food-safety requirements, including any necessary measurements beyond temperature and relative humidity.
- [ ] Record initial product weights and other required starting measurements.
- [ ] Establish and independently verify the process-specific environmental settings.
- [ ] Monitor and document environmental conditions throughout production.
- [ ] Track weight loss and other measurements required by the validated process.
- [ ] Document deviations and corrective actions in the batch record.
- [ ] Follow the validated process's acceptance and safety criteria when evaluating the finished product.
- [ ] Record lessons learned before increasing production capacity.

**Environmental stability alone does not establish microbiological safety.** Neither a green dashboard nor the absence of alerts establishes product safety. Do not proceed with or use a batch when required process safety criteria are uncertain or unmet.

## Phase 10 – Optimization and Future Enhancements

Prioritize enhancements based on operational experience and requirements. No item in this phase is required to declare the initial MVP complete.

### Instrumentation and reliability

- Backup power for the Raspberry Pi and networking equipment; assess runtime using measured load.
- Independent secondary temperature alarm.
- Direct appliance power/energy monitoring and compressor duty-cycle analytics.
- Door-open sensor and chamber camera.
- Improved sensor diagnostics and calibration tracking.
- More economical long-term storage, aggregation and data export.

### Production tracking

- Recipe-specific environmental monitoring profiles.
- Batch management software.
- Weight-loss tracking dashboard.
- Load-cell-based automated weight monitoring.
- Historical batch comparisons and automated environmental reports.
- Android application refinements based on practical usage.

### Machine learning and advanced analytics

- Collect representative, time-aligned historical telemetry and document known events, changes in configuration and operating conditions.
- Explore time-series baselines and anomaly detection for unusual temperature/RH patterns and spatial gradients.
- Investigate predictive maintenance and sensor-drift detection.
- Explore forecasting of potential environmental excursions where sufficient representative data exists.
- Evaluate models on held-out data or shadow alerts before enabling operational notifications.
- Provide meaningful alert context and evaluate false positives, missed events and model drift.

**Mandatory design constraint:** ML-based alerts shall supplement, not replace, override, modify or suppress user-defined deterministic alerts. ML does not control the chamber and cannot establish food safety. ML monitoring can be enabled or disabled independently of deterministic monitoring.

## Estimated Timeline

| Period | Physical workstream | J.A.R.V.I.S. workstream |
| --- | --- | --- |
| Before refrigerator delivery | Phase 0: fit and manufacturer checks, procurement planning, independent bench purchases | Simulator, Azure ingestion/storage, Android scaffold and UI, initial alert logic |
| Week 1 | Phase 1 acceptance, Phase 2 instrumentation, Phase 3 baseline mapping | Connect real sensors, verify buffering, charts and telemetry freshness |
| Week 2 | Phase 4 temperature, Phase 5 airflow and Phase 6 humidity control; begin mechanical design | Implement/refine alerts, notifications, settings and system diagnostics |
| Week 3 | Complete environmental adjustments, Phase 7 mechanical construction, begin Phase 8 validation once stable | Finalize MVP, verify failure handling and review actual Azure billing |
| Week 4 | Complete minimum seven-day integrated validation and go/no-go review; begin Phase 9 only if ready | Resolve validation findings and document the baseline |
| After commissioning | Phase 9 production and ongoing maintenance; Phase 10 as useful | Operational telemetry, future insights and optional ML development |

**Initial planning estimate:** 3–4 weeks from refrigerator delivery to first production batch is an optimistic target if procurement, development and integration proceed in parallel. Mechanical work, equipment replacement, extended validation, or software issues may extend that schedule. Do not compress validation to meet a date. The schedule starts only after an appropriate appliance is selected; it is not an automatic authorization to start production.

## Project Tracking and Documentation

- Update the [Build Diary](build-log/README.md) with progress, observations, photos, decisions and test outcomes.
- Record material changes to architecture and component selection in [Engineering Decisions](decisions/).
- Update procurement status and actual costs in the [Bill of Materials](../hardware/bill-of-materials.csv).
- Track requirement verification, test data and unresolved issues in [Testing and Validation](../validation/).
- Keep personal-use operating procedures and fault-response instructions in [Operations](../operations/).
- Save production records and process-specific measurements in [Batches](../batches/).

Mark each phase complete only when its stated completion criteria are satisfied or a documented, justified nonessential deferral is approved. Requirements and safety-related acceptance gates take precedence over schedule.

# DIY Charcuterie Curing Chamber – Project Build Plan

**Last updated:** 2026-12-28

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

## Phase 5 – Air Circulation

**Estimated duration:** 1–2 days, with further iteration alongside humidity control and mechanical installation as needed.

- [ ] Evaluate baseline data to determine whether existing circulation is sufficient.
- [ ] Select independently powered, appropriately rated low-voltage circulation fans only if needed.
- [ ] Experiment with fan placement and speed.
- [ ] Measure temperature and RH uniformity before and after adjustments.
- [ ] Evaluate circulation around proposed meat hanging locations using representative simulated loads.
- [ ] Avoid excessive direct airflow over product positions.
- [ ] Evaluate noise, vibration and potential condensation exposure.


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

## Phase 8 – Integrated System Validation

**Estimated duration:** At least 7 days of representative operation after the final configuration is assembled; extend or repeat testing if changes or failures invalidate the results.

- [ ] Operate the complete chamber without meat using representative simulated loads. Define quantitative acceptance limits and test durations from the requirements and intended validated processes before testing. A week of operation is a proposed minimum observation period, not proof of long-term reliability.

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

## Phase 10 – Optimization and Future Enhancements

Prioritize enhancements based on operational experience and requirements. No item in this phase is required to declare the initial MVP complete.
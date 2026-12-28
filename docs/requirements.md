# System Requirements

**Project:** DIY Meat Curing Chamber  
**Monitoring subsystem:** J.A.R.V.I.S. (Just Another Refrigerator Validation and Instrumentation System)  
**Status:** Draft — initial requirements baseline  
**Last updated:** 2026-12-28

## 1. Purpose

Build a reliable, independently controlled environmental chamber for small-scale, home charcuterie production, initially focused on trail bologna, salami, summer sausage and whole-muscle preparations such as capicola.

The chamber must maintain the environmental conditions required by the selected, validated curing or fermentation process. J.A.R.V.I.S. will provide independent instrumentation, historical telemetry, remote monitoring, and notifications of abnormal conditions.

The project is also a practical engineering exercise in environmental control, instrumentation, embedded computing, cloud services, and mobile application development.

## 2. Scope and design principles

The system comprises two distinct subsystems:

- **Physical curing chamber:** refrigeration, heating if required, humidity management, air circulation and independent local environmental controllers.
- **J.A.R.V.I.S.:** sensors, edge data acquisition, cloud telemetry ingestion and storage, alerting, and an Android application.

The chamber must operate normally without J.A.R.V.I.S., internet access, Azure availability, or an Android device. J.A.R.V.I.S. is initially an observation and notification system, not a control system.

### Priorities

- **Must:** Required for the corresponding MVP or operational readiness milestone.
- **Should:** Desirable; may be deferred without preventing the MVP.
- **Could:** Candidate for a subsequent release.

Requirements describe desired capabilities, not claims about the performance of any selected equipment. Numerical engineering targets marked proposed or TBD require confirmation before acceptance. Detailed implementation choices belong in [System Architecture](architecture.md), [Engineering Decisions](decisions/), and the [Bill of Materials](../hardware/bill-of-materials.csv).

## 3. Physical chamber requirements

| ID | Priority | Requirement |
| --- | --- | --- |
| CH-01 | Must | Accommodate typical batches of 10–20 lb of meat, including hanging products, without crowding or obstructing circulation. Validate usable interior dimensions and hanging clearances; nominal refrigeration volume alone is insufficient. |
| CH-02 | Must | Fit the designated indoor installation area without interfering with existing pot and pan storage. Verify width, depth, height, door swing, electrical clearance and manufacturer ventilation requirements before procurement. |
| CH-03 | Should | Prefer a shorter, wider cabinet with approximately 8 cu ft of nominal internal volume. Target height below 60 in; consider up to 65 in only if the selected location permits. |
| CH-04 | Must | Provide adjustable temperature control sufficient to support the planned curing and fermentation processes, including processes requiring approximately 70°F. Specific lower and upper operating limits and environmental test conditions are TBD. |
| CH-05 | Must | Provide adjustable humidity management, including humidification and dehumidification as necessary to achieve the selected process conditions. Required RH envelope is TBD. |
| CH-06 | Must | Maintain reasonably stable temperature and relative humidity throughout the occupied chamber, with acceptable spatial variation and recovery after routine door openings. Quantitative limits are TBD and must be demonstrated during commissioning. |
| CH-07 | Must | Provide appropriate, gentle and reasonably uniform airflow around hanging products, without direct excessive airflow onto individual products. |
| CH-08 | Must | Provide secure, cleanable, corrosion-resistant supports for the intended loaded batch weight and suitable access for loading, inspection and cleaning. |
| CH-09 | Must | Use equipment, materials, and mounting practices appropriate for the intended indoor and potentially high-humidity operating environment. Avoid modifications that compromise electrical, refrigeration or structural integrity. |
| CH-10 | Should | Operate at an acceptable residential noise level, assessed at the actual installation location. No fixed dB limit has been established. |
| CH-11 | Should | Allow access to sensors, controllers and removable components for calibration, cleaning, maintenance and replacement without major disassembly. |

## 4. Environmental control and resilience

| ID | Priority | Requirement |
| --- | --- | --- |
| CT-01 | Must | Independently control temperature and relative humidity using local controllers, regardless of J.A.R.V.I.S., cloud, or network availability. |
| CT-02 | Must | Permit local adjustment of controller setpoints and control parameters for the selected validated process. |
| CT-03 | Must | Use suitable compressor protection and minimum restart delay consistent with equipment and controller specifications. |
| CT-04 | Must | Use a refrigerator that resumes appropriate operation following power restoration and repeated controller-managed power interruption, with settings retained or restored as required. Verify this behavior before committing to the final refrigerator design. |
| CT-05 | Must | Verify that any controller-switched appliances are compatible with their controller's electrical ratings, switching behavior, and intended duty cycle. |
| CT-06 | Must | Prevent or manage foreseeable condensation, water leakage, and exposure of electrical components to moisture. |
| CT-07 | Must | Ensure interruption of the monitoring system cannot command, disable or otherwise interfere with physical environmental control. |
| CT-08 | Should | Minimize irreversible modifications to the refrigeration appliance. Prefer external, appropriately rated plug-in controllers where compatible. |
| CT-09 | Should | Provide a documented recovery procedure following power interruption, controller reset, or equipment failure, including independent verification of conditions. |
| CT-10 | Should | Provide battery-backed monitoring and outage reporting. Full refrigeration backup is not an MVP requirement. |

**Control accuracy:** Factory display accuracy is not itself a procurement criterion if a consistent offset can be characterized and the actual controlled conditions are independently verified. Stability, repeatability, uniformity, and actual measured conditions matter more than agreement with the refrigerator's displayed temperature.

## 5. J.A.R.V.I.S. functional requirements

### 5.1 Instrumentation and edge acquisition

| ID | Priority | Requirement |
| --- | --- | --- |
| ED-01 | Must | Measure temperature and relative humidity independently of the environmental controllers. |
| ED-02 | Must | Provide measurements at representative upper, middle and lower chamber locations, plus an external ambient reference. The baseline is four combined temperature/RH sensors. |
| ED-03 | Must | Identify every measurement by chamber, sensor, placement and measurement timestamp. Preserve sensor identity across restarts and configuration changes. |
| ED-04 | Must | Collect readings at a configurable local sampling interval. Initial engineering target: 15 seconds. |
| ED-05 | Must | Transmit collected telemetry to the cloud at a configurable reporting interval. Default interval: 30 seconds. Support reporting intervals as short as 15 seconds. Batch available measurements to minimize network requests and cloud transaction costs. |
| ED-06 | Must | Buffer unsent readings persistently through temporary network or cloud interruptions, and retry transmission on recovery. Retention and storage capacity are TBD. |
| ED-07 | Must | Resume acquisition and transmission automatically after an expected process or device restart, without manual intervention. |
| ED-08 | Must | Detect missing, invalid or unavailable sensor data and report it explicitly; do not substitute zero, fabricated values or stale readings as fresh measurements. |
| ED-09 | Must | Preserve original measurement times when replaying buffered telemetry. Track cloud ingestion time separately. |
| ED-10 | Must | Report a periodic gateway heartbeat, including sufficient information to distinguish missing sensor data from missing gateway communication. |
| ED-11 | Should | Expedite reporting of significant abnormal events where supported, rather than relying exclusively on the ordinary five-minute upload cadence. |
| ED-12 | Should | Support documented calibration offsets, sensor replacement and basic diagnostics such as available sensor count and pending telemetry count. |

### 5.2 Cloud telemetry and data access

| ID | Priority | Requirement |
| --- | --- | --- |
| CL-01 | Must | Accept authenticated telemetry from the authorized edge gateway over encrypted transport. |
| CL-02 | Must | Validate incoming telemetry and persist accepted measurements with their sensor identifiers, units, timestamps and quality indicators. |
| CL-03 | Must | Handle retransmissions without creating duplicate logical readings; support delayed and out-of-order telemetry. |
| CL-04 | Must | Expose authenticated access to latest readings, historical time series, sensor metadata, system health, alert events and monitoring configuration. |
| CL-05 | Must | Support querying historical readings by time range and sensor, including multi-sensor comparisons. Preserve gaps where data is absent. |
| CL-06 | Must | Compute or expose the information necessary to calculate chamber averages, min/max values, and spatial variation. Exclude ambient measurements from chamber aggregates. |
| CL-07 | Must | Evaluate expected sample and heartbeat freshness independently of the Android app. Replayed historical data must not masquerade as current conditions. |
| CL-08 | Should | Support efficient aggregation of historical data over longer query windows without losing meaningful extrema or fabricating missing measurements. |
| CL-09 | Should | Support an explicit telemetry retention policy and export of historical data in a machine-readable format. |
| CL-10 | Should | Provide operational logging and diagnostics for failed ingestion, rejected data and application errors. |

### 5.3 Alerts and notifications

| ID | Priority | Requirement |
| --- | --- | --- |
| AL-01 | Must | Support user-configurable high and low temperature and relative humidity monitoring thresholds. Monitoring thresholds are separate from controller setpoints. |
| AL-02 | Must | Evaluate configured thresholds for individual chamber sensors; a normal average must not hide an out-of-range sensor. |
| AL-03 | Must | Support configurable persistence periods to avoid nuisance alerts from transient excursions. |
| AL-04 | Must | Identify missing or stale sensor data and missed gateway heartbeats; never interpret unavailable telemetry as evidence of normal operation. |
| AL-05 | Must | Create and retain alert events with relevant sensor, severity, triggering condition, observed value and timestamps. |
| AL-06 | Must | Deliver actionable notifications of abnormal conditions without requiring the Android application to remain open. Cloud-side evaluation is the baseline. |
| AL-07 | Must | Represent active, acknowledged and resolved alert states separately. Acknowledgement must not clear the underlying condition; unavailable data must not imply resolution. |
| AL-08 | Should | Deduplicate ongoing alerts and limit repeated notifications while retaining meaningful event history. |
| AL-09 | Should | Support configurable notification preferences and notification when an abnormal condition clears. |
| AL-10 | Could | Alert on excessive chamber spatial variation, abnormal rate of change, or equipment performance degradation. |
| AL-11 | Could | Support machine learning-based anomaly detection and predictive alerts using historical telemetry, in addition to manually configured threshold-based alerts. |
| AL-12 | Could | Provide contextual information explaining the conditions contributing to a machine learning-based alert, including relevant sensor readings, historical patterns and confidence scores where applicable. |
| AL-13 | Could | Support independent configuration, enabling and disabling of machine learning-based alerts without affecting conventional threshold-based monitoring. |
| AL-14 | Must | Machine learning-based alerting, if implemented, shall supplement and operate independently of user-defined deterministic alerting. Machine learning models shall not override, suppress, modify, or invalidate user-defined alert rules. |

Initial stale-data warning threshold: **15 minutes (proposed)**. Temperature/RH thresholds, persistence windows, and any response deadlines must be configured for the actual process and validated during commissioning. Delivery timing depends on the sampling cadence, upload timing, cloud processing, connectivity and notification service; instantaneous delivery is not guaranteed.

### 5.4 Android application

| ID | Priority | Requirement |
| --- | --- | --- |
| UI-01 | Must | Provide a native Android application suitable for routine remote monitoring on the owner's phone (initial target: Pixel 9 Pro). |
| UI-02 | Must | Display current chamber temperature and relative humidity, configured monitoring ranges, individual sensor readings, and ambient reference readings. |
| UI-03 | Must | Display chamber spatial variation as maximum minus minimum temperature and RH among valid comparable chamber sensors. Show incomplete coverage rather than implying uniformity when a sensor is missing. |
| UI-04 | Must | Display measurement age, gateway health, and explicit stale, unavailable, partial and offline states. Cached readings must be identified as last known values. |
| UI-05 | Must | Provide historical temperature and RH charts with selectable time ranges and sensor comparisons. Display actual data gaps. |
| UI-06 | Must | Provide individual sensor detail views and relevant sensor metadata. |
| UI-07 | Must | Provide active and historical alert views, incident details, and acknowledgement. |
| UI-08 | Must | Allow viewing and editing supported monitoring thresholds, persistence and freshness settings, with validation and confirmation of successful save. No remote appliance control. |
| UI-09 | Must | Provide basic gateway and telemetry pipeline diagnostics, including last heartbeat and available sensors. Indicate unknown equipment status rather than inferring appliance power or compressor operation. |
| UI-10 | Should | Support Fahrenheit and Celsius display preferences, readable charts, accessible text and controls, and Android dark theme. |
| UI-11 | Should | Provide a quick refresh mechanism and refresh relevant data upon launch or resumption. |
| UI-12 | Could | Provide telemetry export and richer trend analysis from the application. |

The existing Android mockups establish the initial screen direction: Overview, History, Alerts, and More, with nested sensor, diagnostics, rule configuration and alert-detail views. They are design references rather than pixel-level acceptance requirements.

## 6. Non-functional requirements

| ID | Priority | Requirement |
| --- | --- | --- |
| NF-01 | Must | Maintain local chamber control during monitoring, cloud, network or mobile application failures. |
| NF-02 | Must | Protect credentials, telemetry access and monitoring configuration from unauthorized access. No secrets, access tokens or private configuration in source control. |
| NF-03 | Must | Use documented, consistent measurement units and UTC timestamps for storage and interchange. Convert to local time and preferred display units at the UI boundary. |
| NF-04 | Must | Make sensor failures, missing data and loss of communication visible and diagnosable. Avoid false healthy status caused by incomplete or stale telemetry. |
| NF-05 | Must | Keep the system maintainable by one person, with reproducible setup, deployment and commissioning instructions. Prefer the simplest architecture meeting the requirements. |
| NF-06 | Must | Document installation, configuration, calibration, normal operation, fault recovery and validation procedures. |
| NF-07 | Should | Keep cloud operating costs low and predictable at the expected single-chamber telemetry volume. A specific monthly cost ceiling is TBD. |
| NF-08 | Should | Allow software development and testing using simulated telemetry without the physical chamber or sensors being present. |
| NF-09 | Should | Provide automated tests for important telemetry, alert, data-quality and state-transition behavior, with repeatable deployment and configuration. |
| NF-10 | Should | Avoid unnecessary platform dependencies, infrastructure and services; additional components must solve an identified requirement. |

## 7. Engineering constraints and current decisions

These choices provide the planning baseline. They are not immutable user-facing requirements; changes should be recorded in [Engineering Decisions](decisions/).

| Area | Current direction |
| --- | --- |
| Refrigerator | Whynter CBM-815WS (preferred; dimensions, behavior and suitability not yet confirmed). Yeego YG-SC-240 is an alternate candidate. |
| Installation | Indoors, adjacent to existing storage; exact available footprint TBD. |
| Local control | Independent Inkbird-style temperature and humidity controllers; exact models and electrical compatibility to be validated. |
| Edge hardware | Raspberry Pi with combined temperature/RH instrumentation; SHT45-class sensors are the current design candidate. |
| Edge software | Python; persistent local buffering, provisionally SQLite. |
| Cloud | Azure; HTTP/HTTPS telemetry ingestion rather than mandatory IoT Hub. C#/.NET and Azure Functions are the current direction, with Azure Table Storage as the provisional telemetry store. |
| Mobile | Native Android; Kotlin and Jetpack Compose are the current implementation direction. |
| Scale | One chamber, one edge gateway, one primary operator; no distributed microservice architecture or multi-tenant platform needed for the MVP. |
| Repository | Single project repository including hardware, operations, validation, documentation and J.A.R.V.I.S. software. No open-source license selected at present. |

## 8. MVP completion and operational readiness

The **software MVP** may be developed and demonstrated before the physical chamber is procured. Operational readiness is a separate milestone.

### Software MVP acceptance

- [ ] Simulated telemetry can flow through the ingestion and persistence path and appear correctly in Android.
- [ ] Latest readings, historical trends, spatial variation and sensor status agree with test data.
- [ ] Missing, invalid, duplicated, delayed and out-of-order readings are handled without misleading the operator.
- [ ] Threshold, persistence and stale-data alert behavior is demonstrated, including acknowledgement and resolution.
- [ ] Notifications are tested with the app closed under normal connectivity.
- [ ] Authenticated access, configuration, and basic monitoring diagnostics are demonstrated.

### Physical chamber commissioning acceptance

- [ ] Final dimensions, installation clearances, hanging capacity, appliance ratings and controller compatibility are verified.
- [ ] Refrigerator auto-restart, settings retention and compatible compressor protection are confirmed.
- [ ] Sensor placement and agreement with appropriate reference measurements are characterized and documented.
- [ ] Temperature and RH performance, spatial uniformity, and recovery are measured over representative operating conditions, including loaded conditions where appropriate.
- [ ] Power interruption and restoration, network loss, gateway restart and a missing sensor are tested under controlled conditions.
- [ ] Independent local control continues when J.A.R.V.I.S. is unavailable.
- [ ] Acceptance limits and test durations are established before validation; results and outstanding defects are recorded in [Testing and Validation](../validation/).
- [ ] Appropriate operating and cleaning procedures, process-specific monitoring requirements, and fault-response procedures are documented before use.

Commissioning verifies environmental-control and monitoring behavior. It does not establish that a particular food preparation process is microbiologically safe.

## 9. Deferred capabilities

Not required for the initial MVP:

- Closed-loop appliance control from J.A.R.V.I.S. or the mobile application.
- Multi-chamber and multi-user management.
- Batch tracking, recipe profiles, product weight-loss tracking, and process-specific reminders.
- Door sensors, direct appliance power or compressor-state monitoring, energy metering and advanced equipment analytics.
- Comprehensive backup power for the refrigerator or other environmental-control equipment.
- Web dashboard, iOS application, or commercial product infrastructure.

These are candidates for future development, not commitments.

## 10. Open requirements and procurement questions

| Item | Status / decision needed |
| --- | --- |
| Installation footprint | Measure available width, depth, ventilation clearance and door clearance at home. |
| Refrigerator behavior | Await manufacturer confirmation of auto-restart, settings retention and compatibility with external power switching; verify empirically before acceptance. |
| Cabinet capability | Confirm suitable operating range, interior usable volume, airflow, noise and serviceability. |
| Environmental envelope | Establish required temperature and RH ranges for the specific validated processes intended for use. |
| Performance limits | Define measurable temperature/RH stability, spatial variation, recovery time, sensor accuracy and validation duration before commissioning. |
| Outage strategy | Decide whether to include UPS support for the edge gateway and how long buffering must accommodate loss of connectivity. |
| Retention and cost | Define cloud data retention and cost ceiling after measuring the actual telemetry workload. |
| Alert settings | Confirm monitoring bounds, persistence periods, freshness limits and notification delivery targets. |

## 11. Safety and limitations

This is an experimental home environmental chamber and monitoring system, not a certified food-safety system. Temperature and humidity measurements alone do not establish the safety of a curing process or finished product.

Use independently validated, process-specific procedures and applicable safety requirements. Relevant controls may include ingredient/cure formulation, sanitation, time, temperature, pH, water activity, and other process-specific measurements beyond the scope of J.A.R.V.I.S. A normal dashboard or resolved alert is not evidence of microbiological safety.

Electrical and refrigeration work must follow equipment ratings, manufacturer instructions and applicable safety requirements. Obtain qualified assistance for work beyond the builder's competence.

## Related documentation

- [Project Roadmap](roadmap.md)
- [System Architecture](architecture.md)
- [Build Diary](build-log/README.md)
- [Engineering Decisions](decisions/)
- [Bill of Materials](../hardware/bill-of-materials.csv)
- [Testing and Validation](../validation/)

# System Architecture

**Project:** DIY Charcuterie Curing Chamber  
**Monitoring subsystem:** J.A.R.V.I.S. — Just Another Refrigerator Validation and Instrumentation System  
**Status:** Proposed architecture  
**Last updated:** 2026-12-28

## 1. Overview

The project is an indoor, temperature- and humidity-controlled chamber designed to accommodate approximately 10–20 lb batches of charcuterie. In addition to maintaining the conditions required by validated curing processes, the chamber provides independent environmental monitoring, historical data and remote alerts.

The system comprises two principal subsystems:

- **Environmental control:** The physical chamber and dedicated local controllers maintain temperature, humidity and airflow.
- **J.A.R.V.I.S.:** An independent instrumentation and monitoring system collects measurements, stores historical data, detects abnormal conditions and provides remote visibility through an Android application.

The defining architectural decision is the separation of environmental control from monitoring. The physical chamber does not depend on the Raspberry Pi, cloud connectivity or Android application to regulate its environment.

This document describes the intended system rather than an as-built design. Component selection and performance remain subject to procurement and commissioning.

## 2. System Context

```mermaid
flowchart TB
    Owner["Operator"]

    subgraph Physical["Environmental control"]
        direction TB
        Controllers["Local temperature and humidity controllers"]
        Chamber["Curing chamber"]
        Controllers -->|"Regulate"| Chamber
        Chamber -->|"Dedicated probe feedback"| Controllers
    end

    subgraph Jarvis["J.A.R.V.I.S. monitoring"]
        direction TB
        Sensors["Independent temperature and humidity sensors"]
        Edge["Raspberry Pi"]
        Azure["Azure monitoring services"]
        Mobile["Android application"]
        Sensors --> Edge --> Azure
        Azure <-->|"Monitoring and alert settings"| Mobile
    end

    Chamber -.->|"Environmental observations"| Sensors
    Owner -->|"Local setpoints"| Controllers
    Owner <-->|"Remote monitoring"| Mobile
```

The operator sets physical environmental targets on the local controllers. Monitoring thresholds are configured separately within J.A.R.V.I.S. No remote appliance control is included in the initial architecture.

## 3. Physical Chamber

The chamber consists of a refrigeration cabinet, independent temperature and humidity regulation, appropriate air circulation, and a removable mechanical system for hanging products.

The current preferred cabinet is the Whynter CBM-815WS, with the Yeego YG-SC-240 as an alternative. Selection depends on fit, intended-use suitability, environmental performance and compatibility with external controllers.

### Environmental control

```mermaid
flowchart TB
    TProbe["Dedicated temperature probe"] --> TCtrl["Temperature controller"]
    HProbe["Dedicated humidity probe"] --> HCtrl["Humidity controller"]

    TCtrl --> Ref["Refrigeration"]
    TCtrl --> Heater["Heating, if required"]
    HCtrl --> Hum["Humidification"]
    HCtrl --> Dehum["Dehumidification, if required"]

    Ref --> E["Chamber environment"]
    Heater --> E
    Hum --> E
    Dehum --> E
    Air["Air circulation"] --> E

    E -.-> TProbe
    E -.-> HProbe
```

Temperature and humidity are controlled through separate local feedback loops. Heating, dehumidification and supplemental circulation are added only as necessary based on baseline measurements and validation.

The mechanical design favors reversible installation, suitable corrosion-resistant and cleanable materials, secure hanging supports, unobstructed airflow and accessibility for cleaning and maintenance. Environmental-control equipment must be appropriate for the intended installation and operate within verified electrical and environmental constraints.

### Instrumentation layout

```mermaid
flowchart LR
    subgraph Cabinet["Inside the chamber"]
        direction TB
        Top["Top sensor"]
        Middle["Middle sensor"]
        Bottom["Bottom sensor"]
    end

    subgraph Exterior["Outside the chamber"]
        direction TB
        Ambient["Ambient sensor"]
        Interface["Sensor interface"]
        Pi["Raspberry Pi"]
        Ambient --> Interface
        Interface --> Pi
    end

    Top --> Interface
    Middle --> Interface
    Bottom --> Interface
```

Each of the four monitoring sensors measures both temperature and relative humidity. The three internal sensors provide visibility into vertical environmental gradients and chamber uniformity. The external sensor provides an ambient reference and is excluded from chamber averages.

The current instrumentation direction is SHT45-class sensors and a Raspberry Pi. Monitoring sensors are independent of the controller probes. The Raspberry Pi and electronics unsuitable for humid conditions remain outside the chamber.

## 4. J.A.R.V.I.S. Architecture

J.A.R.V.I.S. comprises three principal layers: edge instrumentation, Azure cloud services and a native Android application.

```mermaid
flowchart TB
    subgraph Edge["Edge — Raspberry Pi"]
        direction LR
        Collect["Sensor acquisition"] --> Buffer[("Local telemetry buffer")]
        Buffer --> Upload["Telemetry transmission"]
    end

    Upload -->|"Authenticated HTTPS batches"| Ingest

    subgraph Cloud["Microsoft Azure"]
        direction TB
        Ingest["Telemetry ingestion"] --> Store[("Historical telemetry and monitoring state")]
        Store --> Alerts["Alert evaluation"]
        Store <-->|"Readings and settings"| API["Monitoring API"]
    end

    subgraph Mobile["Android application"]
        direction TB
        Dashboard["Live overview"]
        History["Historical trends"]
        Events["Alerts and diagnostics"]
    end

    API <--> Dashboard
    API <--> History
    API <--> Events
    Alerts -->|"Push notifications"| Events
```

The diagram shows logical responsibilities, not individual deployment units.

| Layer | Responsibility | Technology direction |
| --- | --- | --- |
| Edge | Acquire independent sensor observations, maintain a persistent local buffer and transmit telemetry | Raspberry Pi, Python |
| Cloud | Accept and retain telemetry, provide historical and current data, evaluate alerts and report monitoring-system health | Microsoft Azure, C#/.NET Azure Functions; Azure Table Storage provisionally |
| Mobile | Monitor environmental conditions remotely, inspect historical trends and configure monitoring alerts | Native Android, Kotlin and Jetpack Compose |

The initial system targets one chamber, one edge gateway and one cloud application. HTTPS is the planned communication mechanism; a dedicated IoT platform or distributed messaging architecture is not necessary at this scale.

### Information flow

Observations are collected locally at a configurable interval and uploaded in batches. Current design targets are 15-second sampling and 30-second uploads, with near-real-time refresh in the Android dashboard. Historical data is retained to support environmental characterization, troubleshooting and future analysis.

Sensor observations retain their measurement times and quality status. Loss of connectivity does not immediately interrupt local data acquisition; buffered observations can be transmitted when communication resumes. Older or unavailable observations are identified as such rather than presented as current conditions.

## 5. Alerting and System Health

Alert evaluation takes place in the cloud independently of the mobile application. The initial alerting capability is based on user-defined rules covering environmental thresholds, persistence of abnormal conditions and loss of telemetry.

```mermaid
flowchart LR
    Current["Current sensor readings and gateway health"] --> Rules["Deterministic alert evaluation"]
    Config["User-defined monitoring rules"] --> Rules
    Future["Future ML-based analysis"] -.->|"Independent alert source"| Events
    Current -.-> Future
    History[("Historical data")] -.-> Future

    Rules -->|"Rule-based events"| Events[("Alert history")]
    Events --> Notify["Remote notifications"]
    Events --> App["Android alert view"]
```

Environmental alerts consider individual chamber sensors, so an acceptable mean does not conceal an abnormal sensor. Connectivity and data-quality alerts distinguish a missing measurement from a measured abnormal condition.

Events remain active until the underlying condition clears; acknowledgement only records that the operator has seen an alert. Remote notifications provide an additional means of awareness, not a guarantee of immediate delivery.

Future machine learning may provide anomaly detection, sensor-drift analysis, environmental forecasting and predictive maintenance. It must **supplement, never override, suppress or replace user-defined deterministic alerts**. ML analysis is outside the initial MVP and has no environmental-control authority.

## 6. Reliability and Operational Boundaries

The architecture is designed to preserve local environmental control when monitoring components fail.

| Failure | Expected behavior |
| --- | --- |
| Individual monitoring sensor | Identify incomplete or unavailable data; continue monitoring available sensors. |
| Raspberry Pi or network connection | Local controllers continue operating independently. The cloud detects missing or stale telemetry when available. |
| Cloud services | Local control and edge acquisition remain independent. Buffered telemetry can be recovered after connectivity is restored. |
| Android application or phone | The chamber and cloud monitoring continue independently; notifications may not reach the operator immediately. |
| Physical appliance or local controller | Independent monitoring may detect environmental deviations; it cannot correct or guarantee identification of the underlying fault. |
| Site power failure | Physical control and monitoring may stop. Backup power is a separate, optional resilience capability. |

Access to cloud telemetry and monitoring configuration is authenticated. The edge gateway uses an outbound encrypted connection to Azure; no inbound access to the Raspberry Pi is required for normal operation.

A healthy monitoring dashboard indicates that observed conditions satisfy currently configured monitoring checks. It does not certify appliance operation, validate a particular curing process or establish microbiological safety.

## 7. Architectural Decisions and Future Evolution

The architecture favors independent components, simple integration, low operating cost, maintainability and accessibility for future collaborators.

| Area | Current architectural direction |
| --- | --- |
| Physical control | Independent local temperature and humidity controllers |
| Instrumentation | Four combined temperature/RH sensors, separate from controller probes |
| Edge acquisition | Raspberry Pi with persistent local buffering |
| Communication | Configurable batched HTTPS telemetry |
| Cloud | Azure-hosted ingestion, storage, query and alerting capabilities |
| User interface | Native Android remote monitoring |
| Future analytics | Historical telemetry supports optional ML and advanced engineering analysis |
| Optional resilience | Power monitoring and backup power based on demonstrated need |

Further evolution may include recipe-specific monitoring profiles, production batch records, weight-loss tracking, richer analysis of equipment behavior and additional instrumentation. These capabilities are deferred until the core chamber and monitoring system have been commissioned.

Detailed component decisions, API contracts, storage schemas, security mechanisms, deployment configuration, wiring details and verification procedures are maintained in the appropriate subordinate engineering documentation as the design matures.

## 8. Diagrams

### Conceptual Chamber Layout

![Chamber interior layout](diagrams/chamber-interior-layout.svg)

### Physical Control and Monitoring Interfaces

![Control and monitoring layout](diagrams/chamber-control-monitoring-layout.svg)

### Humidifier Location for Improved Humidity Circulation
![Proposed humidifier location](diagrams/chamber-interior-humidifier.svg)

## Related Documentation

- [System Requirements](requirements.md)
- [Project Roadmap](roadmap.md)
- [Project Build Plan](docs/build-plan.md)
- [Engineering Decisions](decisions/)
- [Bill of Materials](../hardware/bill-of-materials.csv)
- [Build Diary](build-log/README.md)
- [Testing and Validation](../validation/)
- [Operations](../operations/)
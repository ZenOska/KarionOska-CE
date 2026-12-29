<div align="center">

# KarionOska-CE

**KARION Community Edition — Kinetic Automotive Reasoning & Intelligent Operations Network**

*The open-source intelligent control system for automated vehicles.*

![License](https://img.shields.io/badge/license-AGPL--3.0-green)
![Edition](https://img.shields.io/badge/edition-Community%20Edition-0a7ea4)
![Organization](https://img.shields.io/badge/organization-OSKA-black)
![Status](https://img.shields.io/badge/status-active%20development-blue)
![Domain](https://img.shields.io/badge/domain-automated%20vehicles-informational)

</div>

---

## About

**KarionOska-CE** is the **open-source Community Edition** of **KARION** (*Kinetic Automotive Reasoning & Intelligent Operations Network*), built under the **OSKA** initiative.

It is designed as an open foundation that developers, researchers, and enthusiasts can freely **explore, modify, experiment with, and build on** — while ensuring that derivatives and improvements stay open source under strong copyleft (**AGPL-3.0**).

> **Karion: the intelligent control system for automated vehicles.**

---

## What KARION Stands For

| Letter | Term | Meaning |
| :--- | :--- | :--- |
| **K** | **Kinetic** | Movement, motion dynamics, and real-time physical control |
| **A** | **Automotive** | Purpose-built architecture engineered for vehicles |
| **R** | **Reasoning** | Context-aware, intelligent decision-making under uncertainty |
| **I · O · N** | **Intelligent Operations Network** | Coordinates and orchestrates the vehicle's automated systems |

---

## Core Objectives

- **Kinetic Control & Motion Coordination** — Coordinate propulsion, steering, braking, and dynamic vehicle behavior cleanly and deterministically.
- **Automotive-First Design** — Architected around the constraints, reliability needs, and operational realities of automated vehicles.
- **Intelligent Reasoning** — Evaluate environmental context, telemetry, and system state for coherent, real-time decision-making.
- **Unified Operations Network** — Connect automated subsystems through a central orchestration layer instead of isolated silos.
- **Safety & Determinism** — Emphasize predictable behavior, fault isolation, monitoring, and graceful fallbacks.

---

## Conceptual Architecture

```mermaid
flowchart LR
    S["Sensors & Vehicle Telemetry"] --> P["Perception & Context Layer"]
    P --> R["KARION Reasoning Engine"]
    R --> N["Intelligent Operations Network"]
    N --> K["Kinetic Control & Actuation"]
    K --> V["Vehicle Systems"]
    V -. "Real-Time Feedback" .-> S
    M["Safety Monitor & Fail-Safe Supervisor"] --- R
    M --- N
    M --- K
```

1. **Perception & Context Layer** — Aggregates telemetry, sensor streams, and vehicle state into a unified operational picture.
2. **KARION Reasoning Engine** — Performs intelligent decision-making, conflict resolution, and behavioral planning.
3. **Intelligent Operations Network** — Routes directives, synchronizes subsystems, and manages operational priorities.
4. **Kinetic Control & Actuation** — Translates decisions into smooth, coordinated physical vehicle motion.
5. **Safety Monitor & Fail-Safe Supervisor** — Continuously validates constraints, detects anomalies, and enforces safe fallbacks.

---

## Open Source & Licensing (Dual-License Model)

### Community Edition (`KarionOska-CE`) — **AGPL-3.0**

This repository is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. In plain terms:

- **You can** view, run, modify, experiment with, and share this software freely.
- **If you modify it and distribute it** — or run a modified version over a network/cloud as a service — **you must keep your changes open source under AGPL-3.0.**
- **You cannot** take this codebase closed-source to sell or hide your modifications.

See the full license text in [LICENSE](./LICENSE).

### Commercial / Proprietary Edition (`KARION`)

**OSKA (`ZenOska`)** also maintains a separate **proprietary commercial edition** of KARION for organizations requiring closed-source deployment, custom integrations, or commercial licensing without AGPL-3.0 copyleft obligations.

- **Commercial licensing inquiries:** inkeskdozing@gmail.com

---

## Project Status

KarionOska-CE is currently in **early architecture and development** under **OSKA (`ZenOska`)**.

- [x] Project identity and Community Edition definition
- [x] Strong copyleft licensing (`AGPL-3.0`) and dual-licensing clarity
- [x] Contributor guidelines
- [ ] Core architecture specification
- [ ] Base reasoning and orchestration engine
- [ ] Subsystem interface definitions
- [ ] Simulation and test harness

---

## Contributing

Contributions, experiments, bug reports, and ideas are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

---

## Contact

- **Organization:** [OSKA (`ZenOska`)](https://github.com/ZenOska)
- **Email:** inkeskdozing@gmail.com

> **Safety Notice:** KarionOska-CE is research/experimental software and is **not** certified or approved for public-road vehicle operation.

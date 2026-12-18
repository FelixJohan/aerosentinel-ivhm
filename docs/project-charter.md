
# AEROSENTINEL — PROJECT CHARTER

**Document ID:** AS-DOC-001  
**Revision:** 0.2  
**Status:** Working Draft  
**Project:** Aerospace-Oriented Integrated Vehicle Health Management & Prognostics Demonstrator  
**Project Owner:** Felix Johan  
**Established:** 18 December 2026

---

## 1. Project Purpose

AEROSENTINEL is an independent research and development initiative focused on designing an embedded Integrated Vehicle Health Management (IVHM) demonstrator.

The project investigates how vehicle subsystem data can be acquired, communicated, monitored and analysed to identify abnormal operating conditions, support fault diagnosis and explore predictive maintenance.

The engineering context is aerospace-oriented, with an emphasis on embedded systems, real-time data acquisition, subsystem communication and intelligent diagnostics.

The demonstrator will operate in controlled laboratory environments and is not intended for flight-critical or certified operational deployment.

## 2. Problem Statement

Complex vehicles consist of interconnected subsystems whose performance can deteriorate due to component degradation, abnormal operating conditions, sensor failures and communication faults.

Traditional monitoring approaches may identify an existing fault without providing sufficient information about its origin, progression or potential consequences.

AEROSENTINEL aims to investigate an integrated approach involving:

- Real-time subsystem monitoring.
- Sensor-data acquisition and validation.
- Fault detection and isolation.
- Intelligent fault diagnosis.
- Condition monitoring.
- Predictive maintenance and Remaining Useful Life (RUL) estimation.

## 3. Project Objectives

1. Understand the ARMv7E-M architecture and Cortex-M7 processor.
2. Develop a register-level embedded firmware foundation using STM32H723ZG.
3. Establish a modular subsystem-monitoring architecture.
4. Investigate CAN/FDCAN-based subsystem communication.
5. Implement controlled fault-detection experiments.
6. Investigate diagnostic algorithms and condition-monitoring techniques.
7. Explore predictive maintenance and RUL estimation.
8. Develop host-side tools for data analysis and visualisation.
9. Establish systematic verification and validation procedures.

## 4. Initial Technical Baseline

| Component | Technology |
|---|---|
| Primary controller | STM32H723ZG |
| Processor | ARM Cortex-M7 |
| Architecture | ARMv7E-M |
| Firmware | Embedded C / Bare-metal C |
| Communication | CAN / FDCAN |
| Data analytics | Python |
| Modelling | MATLAB / Simulink |
| RTOS | To be evaluated |

## 5. Project Scope

### Included

- Embedded firmware development.
- Sensor-data acquisition.
- Subsystem communication.
- Health monitoring.
- Fault detection and diagnosis.
- Condition monitoring.
- Prognostics research.
- Simulation and controlled fault injection.
- Hardware integration and testing.
- Engineering documentation.

### Excluded

- Flight-qualified equipment.
- Operational aircraft deployment.
- Weapon control or targeting.
- Classified or restricted information.
- Claims of aerospace certification or standards compliance without an appropriate verification programme.

## 6. Development Methodology

The project will follow a staged engineering lifecycle.

| Phase | Description |
|---|---|
| 0 | Project definition and documentation |
| 1 | Processor architecture study |
| 2 | Firmware foundation and startup configuration |
| 3 | Peripheral drivers and sensor acquisition |
| 4 | Communication and subsystem integration |
| 5 | Fault detection and diagnosis |
| 6 | Condition monitoring and prognostics |
| 7 | System verification and validation |

Each phase must produce documented engineering evidence.

## 7. Success Criteria

The demonstrator should eventually demonstrate:

- Reliable acquisition of selected subsystem signals.
- Documented communication interfaces.
- Repeatable abnormal-condition detection.
- Measurable diagnostic performance.
- Traceability between requirements, implementation and tests.
- Reproducible experiments and documented limitations.

Numerical performance targets will be defined in the system requirements before implementation and testing.

## 8. Engineering Principles

- Register-level understanding before abstraction.
- Every major design decision must have technical justification.
- Every implementation must have a verification method.
- Every test must produce recorded evidence.
- Failures and corrective actions must be documented.
- Proposed functionality must not be represented as completed functionality.

## 9. Project Risks

- Excessive scope expansion.
- Incorrect hardware assumptions.
- Firmware complexity.
- Insufficient representative datasets.
- Unrealistic diagnostic expectations.
- Insufficient verification evidence.

These risks will be reviewed throughout development.

## 10. Project Governance

The project owner is responsible for maintaining the charter, engineering documentation, requirements and revision history.

Significant changes to project objectives, scope or architecture must be documented.

Technical decisions will be maintained as separate engineering records.

## 11. Current Project Status

**Current phase:** Phase 0 — Project Definition.

**Available hardware:** NUCLEO-H723ZG.

**Current learning activity:** ARMv7E-M and Cortex-M7 architecture.

**Firmware implementation:** Not yet started.

## 12. Reference Documentation

- ARMv7-M Architecture Reference Manual.
- Cortex-M7 Technical Reference Manual.
- STM32H723 Reference Manual (RM0468).
- STM32H723ZG Datasheet.

---

**Document classification:** Public engineering research documentation.

**Revision history**

| Revision | Description |
|---|---|
| 0.1 | Initial document structure |
| 0.2 | Expanded project definition and engineering scope |

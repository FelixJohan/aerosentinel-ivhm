
# AEROSENTINEL
### Integrated Vehicle Health Management & Prognostics

**An Aerospace-Oriented Embedded Systems Research Demonstrator**

---

## 1. Overview

AEROSENTINEL is an independent research and development
project focused on developing an embedded Integrated
Vehicle Health Management (IVHM) system.

The project investigates real-time subsystem monitoring,
fault detection, fault diagnosis and predictive maintenance
using embedded systems, sensor networks and data analytics.

## 2. Engineering Objectives

- Real-time sensor data acquisition.
- Distributed subsystem monitoring.
- Embedded fault detection and diagnosis.
- CAN/FDCAN-based communication.
- Condition monitoring and prognostics.
- Remaining Useful Life (RUL) research.
- Hardware and software verification.

## 3. System Architecture

| Subsystem | Technology |
|---|---|
| Vehicle Health Controller | STM32H723ZG |
| Processor | ARM Cortex-M7 |
| Firmware | Bare-metal C / Embedded C |
| Communication | CAN / FDCAN |
| Analytics | Python |
| Modelling | MATLAB / Simulink |
| RTOS | To be evaluated |

## 4. Development Philosophy

- Register-level programming before HAL abstraction.
- Document every major architectural decision.
- Validate functionality through repeatable tests.
- Maintain traceability between requirements,
  implementation and verification.
- Record failures and corrective actions.

## 5. Development Status

**Current phase:** Processor Architecture Study

**Current hardware:** STM32H723ZG Nucleo board

**Current focus:** ARMv7E-M and Cortex-M7 fundamentals.

The development status should always reflect reality.

## 6. Repository Structure

- `docs/` - Engineering documentation
- `firmware/` - Embedded firmware
- `hardware/` - Hardware design
- `software/` - Host applications
- `simulation/` - Modelling and simulation
- `tests/` - Verification and validation
- `research/` - Technical research
- `media/` - Project evidence

## 7. Project Scope

Independent, non-weaponised aerospace engineering
research demonstrator. All testing and validation
will be conducted using controlled test environments.

## 8. Author

Felix Johan

---

*Engineering the ability to detect, understand and
anticipate system degradation.*

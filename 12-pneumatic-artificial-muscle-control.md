# Control of Pneumatic Artificial Muscle System

**Keywords:** soft robotics, vertical pneumatic artificial muscle system, Simulink, Festo proportional pressure valve, Panasonic laser displacement sensor, air compressor, trajectory tracking, real-time control

---

## 1. Overview

This case builds an experimental platform for pneumatic artificial muscle (PAM) control and completes system modeling and trajectory tracking control algorithm design in a Simulink environment. Dynamic response characteristics are analyzed through simulation and experiment, providing support for engineering implementation and teaching of PAM control algorithms.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-12-1.jpg)

**Signal flow summary:**

- Control signal: PC → proportional pressure valve.
- Pneumatic path: air compressor → proportional pressure valve → pneumatic artificial muscle system.
- Feedback path: pneumatic artificial muscle (displacement output) → laser displacement sensor → PC.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-12-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Proportional Pressure Valve | Festo VPPE-3-1-1/8 2-010-E1 |
| Laser Displacement Sensor | Panasonic HG-C1200 |
| Air Compressor | Eluan ES18L |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: soft actuator and PAM trajectory control thesis experiments
- Soft robotics: pneumatic muscle dynamic modeling and control
- HIL simulation: pressure-controlled system closed-loop validation
- Control course labs: non-linear actuator control with laser displacement feedback

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

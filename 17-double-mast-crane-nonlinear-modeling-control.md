# Nonlinear Modeling and Control of Double-Mast Crane

**Keywords:** crane, nonlinear underactuated system, input shaping control, anti-sway control, feedforward control, Simulink, SYNTRON 60CB20C, NEMICON encoder, real-time control

---

## 1. Overview

This case presents the construction and implementation of a double-mast crane experimental platform with crane motion control, attitude measurement, and real-time feedback. The system architecture is modular with universal hardware interfaces, easy to reproduce and extend — suitable for experimental validation, engineering practice, and teaching demonstration of complex crane systems.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-17-1.jpg)

**Signal flow summary:**

- **Control signal:** Controller → motor driver → motor → crane.
- **Feedback signal:** Encoder (swing angle / pitch angle) → controller.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-17-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Servo Motor | SYNTRON 60CB20C-500000 |
| Encoder | NEMICON 18M-1000-2MD-A25-15-00E |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: underactuated crane anti-sway control thesis experiments
- Industrial automation: crane motion control and payload swing suppression
- HIL simulation: input shaping and feedforward control validation
- Control course labs: nonlinear underactuated system modeling and control

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

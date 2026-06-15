# Robust Finite-Time Control of Robotic Arm Under Base Vibration

**Keywords:** robotic arm, vibration excitation, stabilization control, load variation, implicit Lyapunov function, Simulink, Maxon EC45, Panasonic HG-C1400, Broadcom HEDL-5540, real-time control

---

## 1. Overview

This case targets a two-link robotic arm subject to base vibration and load variation. A robust finite-time controller is designed and tested on a two-link arm experimental setup. The system achieves fast positioning to target positions with strong disturbance rejection capability, serving as a reference for control implementation and experimental setup.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-16-1.jpg)

**Signal flow summary:**

**Vibration control closed loop:**
- PC → DC motor (crank-slider mechanism) → vibrating base → laser displacement sensor → PC.
- PC issues vibration command → motor drives crank-slider → base generates vibration → displacement sensor measures → PC acquires data.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-16-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| DC Brushless Motor | Maxon EC45 |
| Laser Displacement Sensor | Panasonic HG-C1400 |
| Optical Encoder | Broadcom HEDL-5540 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: vibration-resistant robot arm control thesis experiments
- Robotics: finite-time stabilization under external disturbance
- HIL simulation: robust controller validation with real motor and encoder hardware
- Control course labs: implicit Lyapunov function control with base disturbance injection

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

# Two-DOF XY Linear Motor Platform Construction

**Keywords:** Parker R10-3A, AMC B060A400AC, three-phase brushless linear motor, motion control, Simulink, Omron EE-SPY415, ADXL210E, LIDA 477 magnetic scale, real-time control

---

## 1. Overview

This project presents a two-degree-of-freedom XY motion platform where both X and Y axes are driven by linear motors. Magnetic scales provide precise displacement measurement, limit switches ensure motion safety, and accelerometers on each axis collect dynamic information. The system is controlled via Simulink on a host PC combined with a DAQ device for closed-loop control and data acquisition, supporting motion control experiments, algorithm validation, and dynamic analysis.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-10-1.jpg)

**Signal flow summary:**

1. Simulink controller generates motion control commands → motor drivers.
2. Drivers actuate X-axis and Y-axis linear motors to execute motion.
3. Magnetic scales measure X/Y axis displacement.
4. Accelerometers measure X/Y axis acceleration.
5. Limit switches monitor X/Y axis extreme positions.
6. All sensor data and limit switch states feed back to the Simulink controller.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-10-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Three-Phase Brushless Linear Motor | Parker R10-3A |
| Motor Driver | AMC B30A40AC / B060A400AC |
| Dual-Axis Accelerometer | ADXL210E |
| Travel Limit Switch | Omron EE-SPY415 |
| Magnetic Scale (Linear Encoder) | LIDA 477 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: multi-axis linear motor motion control thesis experiments
- Precision automation: XY stage construction and contouring control
- HIL simulation: closed-loop motion control with dual-axis feedback
- Control course labs: visualizable and reproducible 2-DOF motion control platform

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

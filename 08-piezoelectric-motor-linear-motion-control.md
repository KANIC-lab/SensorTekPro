# Linear Motion Control of Piezoelectric Ceramic Motor

**Keywords:** ultrasonic motor, linear motion platform, drive control, velocity control, Simulink-LabVIEW co-simulation, SIKO MSK200, NI USB-6366, ATA-4051, real-time control

---

## 1. Overview

This case tests the open-loop velocity characteristics of a piezoelectric two-degree-of-freedom linear platform, analyzing how velocity varies with voltage and frequency. A velocity closed-loop system is constructed to study low-speed step response and sinusoidal tracking, providing a reference for precision motion control.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-8-1.jpg)

**Signal flow summary:**

1. **Controller** outputs signal from Simulink to LabVIEW software.
2. **LabVIEW** receives the control signal (frequency and phase) and drives the NI USB-6366 DAQ.
3. **High-voltage power amplifier** drives the piezoelectric ceramic motor to produce motion.
4. **Magnetic scale (SIKO MSK200)** measures the displacement of the piezoelectric motor.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-8-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Magnetic Scale (Linear Encoder) | SIKO MSK200 |
| High-Voltage Power Amplifier | Ante ATA-4051 |
| DAQ / Signal Generator | NI USB-6366 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: ultrasonic motor velocity control thesis experiments
- Precision motion: low-speed tracking and step response characterization
- HIL simulation: Simulink-LabVIEW co-simulation control validation
- Control course labs: closed-loop velocity control with non-electromagnetic actuators

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

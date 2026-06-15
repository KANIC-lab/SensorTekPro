# EMG Signal Reconstruction and Verification for Lower-Limb Exoskeleton

**Keywords:** EMG signal, sliding mode control, compressive sensing, signal reconstruction, Delsys Trigno, MPU6050, FSR402, Festo MAS, HIL simulation, real-time control

---

## 1. Overview

This case documents a hardware-in-the-loop simulation platform built around EMG sensors for real-time compressive sampling and reconstruction of electromyographic signals. Combined with fuzzy algorithms and intelligent classification methods, the system validates reconstructed signal effectiveness across different motion modes.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-2-1.jpg)

**Signal flow summary:**

- EMG acquisition module captures muscle activity signals from the lower-limb exoskeleton subject.
- Gyroscope sensor (MPU6050) acquires joint angle data from the exoskeleton.
- Accelerometer sensor (MPU6050) acquires tilt angle signals from the exoskeleton joints.
- Pressure sensor (FSR402) acquires plantar pressure distribution maps from the exoskeleton foot.
- Sliding mode control signals drive the pneumatic actuators (Festo MAS series) of the exoskeleton.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-2-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| EMG Acquisition System | Delsys Trigno |
| IMU (Gyroscope + Accelerometer) | MPU6050 |
| Resistive Pressure Sensor | FSR402 / RFP602 |
| Pneumatic Actuator | Festo MAS series |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: exoskeleton control and rehabilitation robotics thesis experiments
- HIL simulation: EMG-driven control algorithm validation on real hardware
- Wearable robotics: motion intent recognition and real-time actuation testing
- Control course labs: sliding mode control implementation with biological signals

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

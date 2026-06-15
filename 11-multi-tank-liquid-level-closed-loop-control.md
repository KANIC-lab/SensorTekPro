# Multi-Tank Liquid Level Closed-Loop Control

**Keywords:** HIL simulation, PWM, liquid level sensor, liquid level control, closed-loop control, multi-tank system, disturbance injection, Simulink, VMA421 pump, H-bridge driver, Milone Technologies PN-12110215TC-12

---

## 1. Overview

This project implements a four-tank liquid level control experimental system based on hardware-in-the-loop simulation, integrating liquid level measurement, PWM pump drive, and disturbance injection. The platform is suitable for control algorithm teaching and experimental validation.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-11-1.jpg)

**Signal flow summary:**

1. Tank liquid level changes → acts on liquid level sensor.
2. Liquid level sensor → outputs analog voltage signal.
3. Analog voltage signal → sent to controller.
4. Controller → outputs PWM signal.
5. PWM signal → dual H-bridge driver → pump → generates disturbance.
6. PWM signal → dual H-bridge driver → pump → adjusts water flow rate.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-11-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Brushless DC Submersible Pump | Velleman VMA421 |
| Motor Driver | L298N Dual H-Bridge Module |
| Resistive Liquid Level Sensor | Milone Technologies PN-12110215TC-12 |
| Emergency Stop Switch | E-Stop |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: liquid level control and multi-variable system thesis experiments
- Process control: coupled tank system for MIMO control algorithm testing
- HIL simulation: closed-loop liquid level control with real pump hardware
- Control course labs: disturbance injection and rejection experiment

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

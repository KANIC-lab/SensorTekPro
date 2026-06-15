# Heave Compensation Performance Optimization with Fuzzy PI Control

**Keywords:** heave compensation · fuzzy PI control · HIL simulation · Quanser Hexapod · real-time control · Panasonic servo · laser displacement sensor · dSPACE · Speedgoat · NI

---

## 1. Overview

This case documents a heave compensation experimental platform built for evaluating adaptive control strategies under simulated sea-state conditions.

A fuzzy PI controller was designed to address the limited adaptability of conventional PI control in complex wave environments. Fuzzy rules enable online self-tuning of PI parameters, achieving adaptive optimization without manual re-parameterization.

Results across multiple wave periods and amplitudes show that the fuzzy PI controller outperforms conventional PI in compensation accuracy, adaptability, and system stability.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-1-1.jpg)

**Signal flow summary:**

- The 6-DOF vibration platform simulates ocean wave motion, driving a ball-screw mechanism in the vertical axis.
- A non-contact laser displacement sensor (Panasonic HG-C1400) continuously measures vertical displacement of the screw.
- Sensor signals feed into the DAQ system and are processed in real time by the controller under QUARC / Simulink.
- The controller outputs direction and velocity commands to the servo driver, closing the compensation loop.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-1-2.jpg)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| 6-DOF Vibration Platform | Quanser Hexapod |
| Servo Driver | Panasonic MBDHT2510E |
| Servo Motor | Panasonic MHMD042G1U |
| Laser Displacement Sensor | Panasonic HG-C1400 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated on the Quanser platform under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: motion control and vibration compensation thesis experiments
- HIL simulation: heave compensation algorithm validation on real hardware
- Offshore equipment simulation: wave disturbance rejection testing
- Control course labs: adaptive vs. conventional PI comparison

---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

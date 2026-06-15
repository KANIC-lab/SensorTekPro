# Building Automation Intelligent Control System

**Keywords:** building automation, HVAC control, air quality monitoring, PID control, fuzzy control, RS485, Simulink, fan/valve actuator, smart building, multi-channel, real-time control

---

## 1. Overview

This project demonstrates how to directly connect various sensors and actuators from large building automation systems to Simulink, enabling multi-channel, multi-variable monitoring and closed-loop control. It allows engineers to rapidly build experimental or engineering validation platforms supporting real-time control of temperature/humidity, air quality, fans, and valves.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-13-1.jpg)

---

## 3. Hardware Configuration

### Sensor List

| Type | Brand / Model | Measured Parameter |
|------|--------------|-------------------|
| 5-in-1 Air Quality Sensor | Ate series (Ate-5in1) | PM2.5, CO₂, temp/humidity, VOC |
| Duct Temperature & Humidity Sensor | Honeywell H7624 | Temperature, humidity |
| CO₂ Sensor | Senseair S8 / Telaire T6700 | CO₂ ppm |
| Carbon Monoxide Sensor | Figaro CO-B4 | CO ppm |
| Methane / Combustible Gas Sensor | Figaro TGS2600 | CH₄ ppm |

### Actuator List

| Type | Brand / Model | Control Mode |
|------|--------------|-------------|
| Electric Regulating Valve | ETF / FCG series | Opening 0–100% |
| Smart Electric Butterfly Valve | QDF series | Opening 0–100% |
| Electric Ball Valve | BV13 series | Opening 0–100% |
| Damper Actuator | Honeywell ML6161 | Opening 0–100% |
| Hydraulic Balancing Valve | Belimo PBV series | Opening 0–100% |
| Supply/Exhaust Fan VFD Control | ABB / Schneider VFD | Frequency 0–50 Hz |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 4. Applicable Scenarios

- Graduate research: HVAC multi-variable control thesis experiments
- Smart building: real-time multi-channel sensor and actuator integration
- HIL simulation: building automation control algorithm validation
- Control course labs: PID and fuzzy control applied to environmental systems

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

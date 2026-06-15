# Lubricant Circulation Supply Control System

**Keywords:** temperature transmitter, pressure transmitter, level transmitter, pneumatic valve, lubricant circulation, Simulink, multi-channel data, automation control, real-time control

---

## 1. Overview

This case introduces the design, analysis, and implementation of a lubricant circulation supply and control system. The system integrates hardware components for precise control of oil flow regulation, pressure monitoring, and temperature control, improving efficiency and safety.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-14-1.jpg)

**Signal flow summary:**

- **Input acquisition:** Sensors convert physical parameters (e.g., pressure via 4–20 mA) into signals.
- **Controller:** PID algorithm adjusts output — for example, opens bypass valve if temperature exceeds threshold.
- **Output execution:** Digital signals (0/1) for on/off control; analog signals for proportional valves.
- **Feedback loop:** Continuous monitoring ensures stability; triggers alarms on anomalies with response time < 1s and accuracy ±0.5%.

---

## 3. Hardware Configuration

| Component | Model |
|-----------|-------|
| Post-Pump Flow Control Valve | Maxon |
| Switching Valve | Valbia DA series pneumatic ball valve (with solenoid) |
| Oil Flow Meter | GPImeters OM015 |
| Gas Flow Meter | Endress+Hauser Promass F 300 |
| Oil Temperature Transmitter | Rosemount 3144P |
| Oil Pressure Transmitter | Rosemount 3051C |
| Tank Level Transmitter | VEGA VEGAFLEX 81 |
| Return/Supply Pump VFD | Schneider LC1E0610P7 / Delta VFD022E43A |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 4. Applicable Scenarios

- Graduate research: industrial process control thesis experiments
- Industrial automation: lubrication system monitoring and closed-loop control
- HIL simulation: multi-channel process variable control validation
- Control course labs: 4–20 mA signal chain and PID process control

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

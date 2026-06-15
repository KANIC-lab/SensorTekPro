# Precise Linear Motion Control Using Kollmorgen AKM24F Brushless Motor

**Keywords:** Kollmorgen AKM24F, ball-screw platform, three-phase brushless motor, vibration control, Simulink, Omron EE-SPY415, ADXL325, accelerometer, DAQ, real-time control

---

## 1. Overview

This vibration table experimental system uses a host PC (DAQ) to control a power amplifier driving a Kollmorgen AKM24F brushless motor, achieving precise linear displacement of a ball-screw platform. The motor's internal encoder provides real-time displacement feedback, an accelerometer monitors motion state, and limit switches ensure travel safety. Through closed-loop control, the host PC precisely adjusts motor current to achieve high-accuracy displacement and acceleration measurement.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-9-1.jpg)

**Signal flow summary:**

**Host PC (Simulink + DAQ):**
- Generates control signal ±10V (corresponding to ±20A output).
- Receives encoder, accelerometer, and limit switch feedback.

**Power Amplifier:**
- Receives ±10V control signal.
- Outputs corresponding current to Kollmorgen AKM24F motor via DC bus + PWM bridge.

**Motor + Encoder:**
- Motor generates torque proportional to current, drives ball-screw (1 inch pitch).
- Encoder detects rotation angle → converted to linear displacement.

**Ball-Screw Platform:**
- Converts rotation to linear displacement.
- Accelerometer measures platform acceleration.
- Limit switches detect travel end points.

**Closed-Loop Feedback:**
- Host PC receives encoder displacement, acceleration, and limit switch status.
- Adjusts output signal → power amplifier → motor.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-9-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Three-Phase Brushless Motor | Kollmorgen AKM24F |
| Accelerometer Module | ADXL325 |
| Travel Limit Switch | Omron EE-SPY415 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: brushless motor linear motion control thesis experiments
- Vibration testing: precise excitation platform construction and characterization
- HIL simulation: closed-loop motion control with real encoder feedback
- Control course labs: current-controlled servo system with position and acceleration feedback

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

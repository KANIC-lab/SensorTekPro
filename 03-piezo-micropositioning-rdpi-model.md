# Piezoelectric Micro-Positioning System Analysis with Rate-Dependent Hysteresis Modeling

**Keywords:** piezoelectric micro-positioning, hysteresis modeling, RDPI model, rate-dependent, Nano Control, PS1H80-030U, PH301, SAB101, real-time control, Simulink

---

## 1. Overview

This case addresses complex input-output rate-dependent nonlinear hysteresis in piezoelectric micro-positioning platforms. A Rate-Dependent Prandtl–Ishlinskii (RDPI) model with dynamic threshold adjustment is introduced, providing more accurate characterization of rate-dependent hysteresis behavior compared to conventional PI models.

Model parameters were identified using nonlinear least squares, and experimental validation on the piezoelectric micro-positioning platform confirmed that the threshold-adjusted RDPI model effectively characterizes hysteresis input-output characteristics under high-frequency and mixed-frequency voltage inputs.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-3-1.jpg)**Signal flow summary:**

- Controller generates control signal.
- Signal drives the piezoelectric stage via power amplifier, producing displacement.
- Displacement is measured and corrected by a third-party sensor.
- Signal is amplified through a flexure hinge and fed back to the controller.
- Closed-loop control achieves smooth displacement output.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-3-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Piezoelectric Stage | Nano Control PS1H80-030U |
| Piezoelectric Driver | Nano Control PH301 |
| Signal Generator | Nano Control SAB101 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: piezoelectric hysteresis modeling and compensation thesis experiments
- Precision positioning: sub-micron displacement control validation
- HIL simulation: rate-dependent nonlinear system identification
- Control course labs: advanced hysteresis compensation algorithm testing

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

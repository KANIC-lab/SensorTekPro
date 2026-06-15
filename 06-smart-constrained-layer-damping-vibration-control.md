# Active Vibration Control of Smart Constrained Layer Damping (SCLD) Structure

**Keywords:** vibration and noise, smart constrained layer damping, SCLD, ADF model, adaptive control, dynamic neural network identification, B&K 4825, B&K 2716, Polytec PDV-100, real-time control

---

## 1. Overview

This case targets a Smart Constrained Layer Damping (SCLD) structure. A dynamic model is established and piezoelectric materials are used for active control. Considering system nonlinearity, time-variation, and uncertainty, an adaptive controller is designed to improve vibration response performance. Acoustic radiation characteristics are analyzed based on the vibration model, providing new approaches for interior vibration and noise control in enclosed cavities such as automobiles, aircraft, and submarines.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-6-1.jpg)

**Signal flow summary:**

1. **Controller** outputs signal to the external disturbance exciter.
2. **External disturbance exciter** applies the signal to the plate structure, generating disturbance vibration.
3. **Power amplifier** amplifies the control signal and drives the SCLD plate structure.
4. **Laser vibrometer** measures the vibration response of the SCLD plate structure.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-6-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Electromagnetic Shaker | B&K 4825 |
| Power Amplifier | B&K 2716 |
| Non-Contact Laser Vibrometer | Polytec PDV-100 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: active noise and vibration control thesis experiments
- Automotive / aerospace: interior acoustic noise reduction using smart materials
- HIL simulation: adaptive controller validation on real structural systems
- Control course labs: SCLD structure modeling and active damping control

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

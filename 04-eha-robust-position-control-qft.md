# Robust Position Control of Electro-Hydrostatic Actuator (EHA) under Uncertainty

**Keywords:** EHA, electro-hydrostatic actuator, robust control, hydrostatic drive, QFT, Teknic M-4650, Parker F11-005, Parker D1FP, Heidenhain ROD 420, MeasureX MRA25, HIL simulation

---

## 1. Overview

This case addresses parameter uncertainty, leakage, and friction nonlinearity in an EHA system. A QFT-based robust position controller with compensation methods was designed and experimentally validated, demonstrating significant improvement in system tracking performance.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-4-1.jpg)

**Signal flow summary:**

1. **Controller** sends position command to the motor.
2. **Motor** receives command, rotates, and drives the hydraulic pump.
3. **Hydraulic pump** converts motor rotation into hydraulic flow and pressure.
4. **Hydraulic cylinder (actuator)** receives flow and produces displacement, pushing the load.
5. **Encoder on actuator** measures piston displacement, feeds back to controller.
6. **Pressure sensor on actuator** measures cylinder pressure, feeds back force information.
7. **Tank** stores hydraulic fluid and buffers pressure fluctuations.
8. **Tank pressure sensor** monitors fluid pressure to ensure system health and stability.

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-4-2.png)

---

## 4. Hardware Configuration

| Component | Model |
|-----------|-------|
| Servo Motor | Teknic M-4650 |
| Hydraulic Pump / Motor | Parker F11-005 |
| Hydraulic Cylinder | Parker D1FP |
| Encoder | Heidenhain ROD 420 |
| Tank Pressure Sensor | Honeywell PX3 |
| Strain Gauge Pressure Sensor | MeasureX MRA25 |

> Hardware listed reflects the validated configuration used in this experiment. Equivalent substitutions are applicable for similar setups.

### Platform Compatibility Note

This system was validated under QUARC / Simulink. The signal interfaces (analog voltage, encoder, digital I/O) are electrically compatible with real-time control platforms including dSPACE, Speedgoat, and NI systems.

---

## 5. Applicable Scenarios

- Graduate research: EHA robust control and nonlinear compensation thesis experiments
- HIL simulation: hydraulic actuator position tracking validation
- Aerospace / industrial: electro-hydrostatic actuation system testing
- Control course labs: QFT robust controller design and verification

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

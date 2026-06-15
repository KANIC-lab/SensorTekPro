# 3.7 kW Wireless Power Transfer System for Electric Vehicle Charging

**Keywords:** wireless power transfer, WPT, 6-DOF turntable, electric vehicle charging, coil offset characteristics, mutual inductance, transfer efficiency, Simulink, real-time control

---

## 1. Overview

This case studies a 3.7 kW wireless power transfer (WPT) system with focus on how different combinations of transmitting and receiving coil geometries affect offset performance. Output power, mutual inductance coefficient, and transfer efficiency are analyzed as functions of positional offset. Testing shows that circular-square coil combinations exhibit the best offset tolerance, providing a reference for high-efficiency wireless charging hardware design and experimental implementation.

> This document covers system architecture and experimental implementation only, not control algorithm details.

---

## 2. System Architecture

The diagram below is a hand-drawn schematic made during the experiment — kept as-is to reflect actual lab conditions.

![](https://assets.kanic.cn/2026/06/github-15-1.jpg)

**Signal flow summary:**

Grid → High-frequency inverter → Transmitting coil → Resonant coupling → Receiving coil → Controller → Load

---

## 3. Experimental Setup

![](https://assets.kanic.cn/2026/06/github-15-2.jpg)

---

## 4. Applicable Scenarios

- Graduate research: wireless power transfer system design and characterization thesis experiments
- EV charging: coil geometry and offset tolerance analysis
- HIL simulation: resonant WPT control algorithm validation
- Control course labs: power electronics and wireless energy transfer experimentation

---
---

📁 More cases covering motion control, vibration control, hydraulic/pneumatic systems, and 20+ other experiment types available at [KANIC-lab/KANIC](https://github.com/KANIC-lab/KANIC)

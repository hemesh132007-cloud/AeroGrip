# AeroGrip
Smart India Hackathon 2026 (HealthTech) — AeroGrip / Aero Vigile: Dynamic Edge AI palmar sensor system for real-time, grip-adjusted Hand-Arm Vibration Syndrome (HAVS) risk analysis and live monitoring dashboard.
# AeroGrip (Aero Vigile)

**Smart India Hackathon 2026 (HealthTech)** — Dynamic Edge AI palmar sensor system for real-time, grip-adjusted Hand-Arm Vibration Syndrome (HAVS) risk analysis and live monitoring dashboard.

---

## 1. Problem

Industrial and construction workers operating handheld vibrating tools (e.g., grinders, jackhammers, impact wrenches, drills) are at high risk of developing **Hand-Arm Vibration Syndrome (HAVS)**—a debilitating, irreversible occupational condition causing vascular damage (Vibration White Finger), neurological impairment, and musculoskeletal disorders.

Current monitoring methods rely on static tool-rated vibration values or periodic manual spot-checks, which fail to capture:
- **Real-time grip force variations** that significantly amplify vibration transmission into the hand and arm.
- **Individual exposure accumulation** across dynamic work tasks, tool changes, and rest intervals.
- **Immediate actionable alerts** before workers exceed safe daily exposure action values (EAV) and exposure limit values (ELV) per ISO 5349 standards.

---

## 2. Proposed Solution & Edge AI Innovation

**AeroGrip (Aero Vigile)** is a wearable, palmar-mounted smart sensor system paired with an **Edge AI** processing pipeline and a live monitoring dashboard.

- **Palmar Sensor Integration:** Captures tri-axial hand-arm vibration alongside real-time palmar grip pressure directly at the tool-hand interface.
- **Grip-Adjusted Risk Modeling:** Dynamically weights vibration exposure by grip force, providing a physiologically accurate, personalized HAVS risk score rather than a generic tool estimate.
- **On-Device Edge AI:** Runs lightweight inference locally on the wearable/edge node for low-latency anomaly detection, tool/activity classification, and immediate haptic/visual alerts—even in connectivity-constrained industrial environments.

---

## 3. Technical Approach

1. **Sensing Layer:**
   - High-frequency tri-axial MEMS accelerometer for vibration measurement (ISO 5349 frequency-weighted filtering).
   - Palmar force/pressure sensor array (FSR/piezoresistive) to quantify grip intensity.
2. **Edge Processing & AI Layer:**
   - Microcontroller/Edge compute unit performing real-time signal conditioning, FFT/frequency weighting ($W_h$), and grip-force compensation.
   - TinyML / Edge AI model for classifying tool type, detecting high-risk grip-vibration events, and computing cumulative daily $A(8)$ exposure.
3. **Communication & Cloud Sync:**
   - Low-power wireless telemetry (BLE / Wi-Fi) streaming processed risk metrics and alerts to the supervisor/safety dashboard.

---

## 4. Feasibility & Mitigation

- **Ergonomics & Durability:** Designed as a slim, ruggedized palmar module integrated into standard industrial work gloves so it does not impede dexterity or grip safety.
- **Power & Connectivity:** Edge-first computation minimizes wireless transmission overhead and battery drain, while local buffering prevents data loss in underground or remote worksites.
- **Calibration & Noise:** Automated baseline calibration and sensor fusion mitigate motion artifacts and temperature drift.

---

## 5. Impact & Benefits

- **Worker Health Protection:** Prevents irreversible nerve and vascular damage through proactive, real-time rest and task-rotation alerts.
- **Regulatory Compliance:** Automates accurate ISO 5349 / OSHA / HSE exposure logging for occupational health audits.
- **Operational Efficiency:** Enables data-driven tool maintenance (detecting abnormal tool vibration early) and safer workforce scheduling without halting productivity.

---

## 6. Live Vibration Analyzer Dashboard

The **AeroGrip Live Monitoring Dashboard** provides safety officers and workers with:
- **Real-Time Telemetry:** Live tri-axial vibration waveform, grip force index, and instantaneous grip-adjusted risk level.
- **Cumulative Exposure Tracking:** Continuous $A(8)$ daily exposure progress bars against EAV and ELV thresholds.
- **Threshold Alerts & Analytics:** Instant warnings for over-exposure, historical shift logs, and per-worker / per-tool risk breakdowns.

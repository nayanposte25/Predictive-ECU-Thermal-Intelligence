# Predictive-ECU-Thermal-Intelligence
Real-time browser dashboard that predicts ECU thermal hotspots 90s in advance using a multi-variable model, with explainable risk classification, root-cause analysis, and a graceful degradation system that protects safety-critical functions while proactively managing heat. 

## 📌 Problem Statement

Modern vehicle ECUs run increasingly compute-intensive workloads (infotainment, OTA updates, ADAS, connectivity), which generate significant heat. Traditional thermal management is **reactive** — the system only responds after temperature crosses a critical threshold, often resulting in abrupt performance throttling, degraded user experience, or in worst cases, hardware stress and safety risk.

**Predictive ECU Thermal Intelligence** flips this model: it forecasts thermal hotspots up to 90 seconds in advance and takes proactive action — reducing non-critical load, boosting cooling, and clearly communicating with the driver — before the system ever reaches a critical state.

---

## ✨ Key Features

### 🔮 Predictive Thermal Forecasting
Predicts ECU temperature 90 seconds ahead using a multi-variable model based on:
- CPU Load
- Ambient Temperature
- Coolant Flow Rate
- Cooling Fan Speed

```
predicted_temp = current_temp
                + (cpu_load / 100 × 4)
                + (ambient_temp / 40 × 2)
                − (coolant_flow × 3)
                − (fan_speed / 100 × 3)
```

### 🚦 4-Tier Risk Classification
Real-time risk scoring across four levels, each visually color-coded:

| Risk Level | Threshold        | Meaning                          |
|------------|-------------------|-----------------------------------|
| 🟢 Low     | < 70°C            | Normal operation                  |
| 🟡 Medium  | 70°C – 85°C       | Elevated, monitor closely         |
| 🟠 High    | 85°C – 95°C       | Protective action triggered       |
| 🔴 Critical| ≥ 95°C            | Limp mode / reduced power advised |

### 🔍 Explainable Predictions (Root Cause Analysis)
Instead of a black-box alert, the system identifies the **primary risk driver** (e.g., high CPU load, low coolant flow, high ambient temperature) and generates a targeted, human-readable recommendation — for example:

> "Reduce load 15% and increase coolant flow — predicted hotspot in 90s."

A **confidence score** is also calculated based on recent temperature volatility, so users know how reliable each prediction is.

### 🧊 Graceful Degradation Framework
Vehicle subsystems are mapped into 3 priority tiers, so that when thermal risk rises, the system knows exactly what to shut down first — without ever compromising safety:

- **Tier 1 — Always On:** Engine control, braking (ABS/EBD), stability control, power steering, airbags, cooling systems, critical sensors, CAN/Ethernet bus
- **Tier 2 — Reduced if Needed:** Diagnostics, high-rate sensor logging, cruise control, auto start-stop, predictive maintenance analytics
- **Tier 3 — Paused First:** Infotainment animations, voice assistant, OTA downloads, background sync, ambient lighting

### 🗣️ Driver-Facing HMI Notifications
Plain-language, reassuring in-cabin messages that explain *what* is happening and *why*, without alarming the driver — translating internal system states into clear communication instead of raw warning codes.

### 📈 Live Telemetry Visualization
Dual-line real-time chart (Chart.js) plotting **current** vs **predicted** temperature, with line color dynamically shifting based on live risk level.

### 🕹️ Manual "What-If" Simulation Mode
Interactive sliders for ECU temperature, CPU load, ambient temperature, coolant flow, and fan speed — allowing users to test edge cases and validate system behavior on demand, beyond the scripted live simulation.

### 📜 Thermal Event Timeline
Timestamped audit log tracking every state transition (Monitoring → Prediction → Protection → Critical → Recovery → Restored), useful for post-incident analysis.

### 🛑 Limp Mode Alerting
Clear safety-fallback banner when the critical threshold is breached, advising the driver to find a safe place to stop.

---

## 🏗️ Architecture

```
┌─────────────────────────────┐
│   Telemetry Input Layer     │  (Live simulated feed / Manual sliders)
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│  Prediction Engine            │  Multi-variable formula → 90s forecast
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│  Risk Classification Layer    │  4-tier risk + confidence scoring
└──────────────┬───────────────┘
               │
      ┌────────┴─────────┐
      ▼                   ▼
┌───────────┐     ┌─────────────────────┐
│ Root Cause │     │ Graceful Degradation │
│ Analysis   │     │ Controller (3 tiers) │
└─────┬──────┘     └──────────┬───────────┘
      │                        │
      ▼                        ▼
┌───────────────────────────────────────┐
│   Driver HMI Notification Layer        │
│   + Live Chart + Event Timeline        │
└─────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

- **HTML5 / CSS3** — Dashboard UI, dark-mode automotive-style theme
- **Vanilla JavaScript** — Core prediction logic, state management, event handling
- **Chart.js** — Real-time telemetry visualization

No backend or build step required — runs entirely client-side in the browser.

---

## 🚀 Getting Started

### Prerequisites
Any modern web browser (Chrome, Firefox, Edge).

### Run Locally
```bash
git clone https://github.com/<your-username>/predictive-ecu-thermal-intelligence.git
cd predictive-ecu-thermal-intelligence
```

Then simply open `index.html` in your browser — no server setup needed.

### Usage
- **Live Simulation mode** (default): Watch a scripted scenario play out — idle → load ramp-up → thermal risk → cooling response → stabilization.
- **Manual Control mode**: Toggle to manually adjust ECU temperature, CPU load, ambient temperature, coolant flow, and fan speed using sliders, and observe real-time predictions and system responses.
- Click **Restart Simulation** to reset and replay the live scenario.

---

## 📂 Project Structure

```
├── index.html          # Dashboard UI, layout, and core application logic
├── chart_min.js         # Chart.js library (visualization)
└── README.md
```

---

## 🔮 Future Scope

- Replace the hand-tuned prediction formula with a trained ML/regression model on real ECU telemetry data
- Integrate with live vehicle CAN bus data instead of simulated scenarios
- Add historical trend analysis and predictive maintenance scheduling
- Extend degradation framework to be configurable per vehicle platform
- Add unit/integration tests for prediction and risk classification logic

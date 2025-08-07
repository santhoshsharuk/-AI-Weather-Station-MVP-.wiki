# 🌦️ AI Weather Station MVP

Welcome to the official Wiki of the **AI Weather Station MVP** — a beginner-friendly Arduino project that mimics basic AI weather forecasting using environmental sensors.

This project is ideal for students, makers, and developers who want to explore embedded systems, sensor integration, and rule-based forecasting logic.

---

## 🚀 Project Overview

The AI Weather Station MVP collects **temperature**, **humidity**, and **atmospheric pressure** using an **Arduino UNO**, and provides simple forecasts like:

- 🌧️ Rain Possible
- ☀️ Clear Day
- 🌤️ Stable Weather

It uses basic `if-else` rules (simulating AI) to interpret the data and generate forecasts.

---

## 📦 Components Used

| Component          | Description                         |
|-------------------|-------------------------------------|
| Arduino UNO        | Main microcontroller                |
| DHT11 Sensor       | Measures temperature and humidity   |
| BMP180 Sensor      | Measures atmospheric pressure       |
| Breadboard + Wires | Prototyping setup                   |
| USB Cable          | Power and data upload               |

---

## 🔗 Wiki Navigation

- 📘 [Getting Started](./Getting-Started)
- 💡 [Code Logic Explained](./Code-Logic-Explained)
- ⚙️ [Circuit Diagrams](./Circuit-Diagrams)
- 🔮 [Future Enhancements](./Future-Plans)
- ❓ [FAQ](./FAQ)

---

## 🧠 Forecast Logic (Rule-Based AI)

```text
If Humidity is High AND Pressure is Low → "Rain Possible"
If Humidity is Low AND Pressure is High → "Clear Day"
Else → "Stable Weather"

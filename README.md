# ThermaSense
### Intelligent Thermal Management & Predictive Cooling System

<p align="center">
  <strong>An embedded thermal management system combining analog electronics with intelligent software-based monitoring and control.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Engineering%20Prototype-success?style=flat-square">
  <img src="https://img.shields.io/badge/Controller-ESP32-red?style=flat-square">
  <img src="https://img.shields.io/badge/Domain-Embedded%20Systems-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Control-Analog%20%2B%20Digital-orange?style=flat-square">
</p>

---

## Overview

ThermaSense is an intelligent thermal management system designed to monitor temperature variations and control cooling automatically.

The project combines an analog temperature sensing and PWM control circuit with an ESP32-based software layer for monitoring, data analysis and predictive cooling.

Unlike conventional temperature-controlled cooling systems, ThermaSense aims to analyze temperature trends and respond proactively to changing thermal conditions.

## Key Features

- **Temperature Sensing:** Uses an NTC thermistor to detect temperature variations.
- **Analog Control:** LM318 operational amplifier and NE555 timer form the analog sensing and PWM control stages.
- **Automatic Cooling:** Controls a 12V DC fan through a MOSFET-based switching circuit.
- **ESP32 Integration:** Enables digital monitoring and communication.
- **Predictive Cooling:** Analyzes temperature trends to anticipate increasing thermal conditions.
- **Fault Detection:** Designed to identify abnormal operating conditions.
- **Dashboard:** Provides a web-based interface for monitoring temperature and system behaviour.
- **Manual & Automatic Modes:** Supports different cooling control modes.

## System Architecture

```text
       NTC THERMISTOR
              |
              v
      ANALOG SENSING
              |
         LM318 OP-AMP
              |
              v
        NE555 PWM
              |
              v
       MOSFET DRIVER
              |
              v
          12V FAN
              
              |
              v
         ESP32 MODULE
              |
       Temperature Data
              |
              v
     SOFTWARE INTELLIGENCE
              |
       Trend Analysis
       Fault Detection
       Predictive Cooling
              |
              v
       WEB DASHBOARD
```

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Microcontroller and monitoring |
| NTC Thermistor | Temperature sensing |
| LM318 | Analog signal processing |
| NE555 Timer | PWM generation |
| IRFP250N MOSFET | Fan switching |
| 12V DC Fan | Cooling mechanism |
| LM7805 | Voltage regulation |
| IN5408 Diode | Flyback protection |
| Resistors & Capacitors | Circuit configuration |

## Software & Tools

| Technology | Application |
|---|---|
| Embedded C / Arduino IDE | ESP32 firmware |
| ESP32 | Sensor data processing |
| Web Technologies | Monitoring dashboard |
| Temperature Trend Analysis | Predictive cooling logic |
| Data Logging | Recording temperature readings |

## Working Principle

1. The NTC thermistor detects changes in surrounding temperature.
2. The analog sensing circuit processes the temperature-dependent signal.
3. The LM318 and NE555 stages support analog control and PWM generation.
4. The MOSFET controls the 12V cooling fan.
5. The ESP32 receives temperature-related data for digital monitoring.
6. Software logic analyzes temperature trends and supports predictive cooling decisions.
7. The dashboard displays system information and operating conditions.

## Project Objectives

- Develop an effective temperature monitoring system.
- Integrate analog electronics with embedded software.
- Implement automatic fan control based on temperature.
- Explore predictive thermal management techniques.
- Build a real-time monitoring interface.
- Improve cooling response through temperature trend analysis.

## Development Status

The analog sensing and fan-control hardware has been assembled, including the 12V supply and MOSFET connections.

ESP32 integration and software intelligence are part of the system development.

Dashboard integration, predictive analysis and complete system validation are ongoing development goals.

## Future Improvements

- Advanced temperature prediction algorithms.
- Improved fault diagnosis.
- Historical temperature visualization.
- More efficient cooling control strategies.
- Extended system monitoring and analytics.

---

<p align="center">
  <strong>Developed by Vivaan Singh</strong>
  <br>
  Electrical and Computer Science Engineering | VIT Chennai
</p>

# Smart Energy Garden — EMS Dashboard

A browser-based Energy Management System (EMS) dashboard for a smart-building energy simulation.

## Overview

This project demonstrates how solar photovoltaic (PV) generation, battery storage, grid supply, and building loads can be coordinated over a 24-hour period. The dashboard provides a simple way to observe energy conditions and see how the EMS responds to changes in PV generation, battery state of charge, and load demand.

## Features

- 24-hour energy simulation with 6-minute time steps
- Adjustable simulation speed, weather conditions, battery capacity, and PV peak power
- Live indicators for PV power, virtual voltage and current, total load, battery SoC, and grid import
- Energy profile chart for PV generation, load demand, battery SoC, and grid import
- Basic load-priority control, including critical loads, air conditioning, EV charging, and water heating
- Battery charging and discharging with configurable operating limits
- Local MQTT-style telemetry log for demonstration purposes

## How to Run

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select the simulation settings.
4. Click **Start Simulation** to run the 24-hour simulation.
5. Use **Reset** to start again with the selected settings.

No additional installation or external service is required.

## Simulation Notes

This is a front-end simulation for learning and demonstration. The voltage and current values are calculated virtually, and the telemetry log is generated locally. The project does not currently connect to physical sensors, a real MQTT broker, or live building equipment.

## Technologies

- HTML
- CSS
- JavaScript
- HTML Canvas for chart rendering

# Project Report: Design and Implementation of a High-Efficiency Solar PV System with Intelligent MPPT Control for Battery Charging

A solar PV battery charging system that uses a Maximum Power Point Tracking (MPPT) algorithm to extract the maximum available power from the panel as sunlight changes.

## Objective
- Extract maximum power from the solar panel under changing irradiation.
- Charge the battery efficiently and safely.
- Show the benefit of MPPT over direct connection.

## System Overview
Solar PV panel → DC-DC converter → Battery

A controller reads the panel voltage and current, runs the MPPT algorithm and adjusts the converter duty cycle so the panel works at its maximum power point.

## MPPT Control
The controller changes the operating point in small steps and checks whether the panel power increases. It keeps moving in the same direction while power rises and reverses when power falls, so it stays close to the maximum power point.

## Main Components
| Component | Purpose |
|---|---|
| Solar PV panel | Source of power |
| DC-DC converter | Matches panel output to the battery |
| Controller | Runs the MPPT algorithm and generates the switching signal |
| Voltage and current sensors | Feed measurements to the controller |
| Battery | Stores the energy |

## Tools
Simulation software, embedded C programming

## Results
- The MPPT controller keeps the panel near its maximum power point.
- Power extraction and battery charging improve compared to a system without MPPT.

## Images
Add your simulation model, output graphs and hardware photo in the `images` folder.

## Repository Structure
```
solar-mppt-battery-charger/
├── simulation/
├── code/
├── images/
├── docs/
└── README.md
```

## Future Scope
- Battery state-of-charge based charging.
- IoT monitoring of panel and battery data.
- Comparison of different MPPT methods.

## Author
Thirumurugan R
B.E. Electrical and Electronics Engineering, Mahendra College of Engineering, Salem
Email: rthirumurugan19@gmail.com
LinkedIn: https://www.linkedin.com/in/thiru-murugan-b16aa82a3

# # Residential Home Energy Management System Using MATLAB

## Project Overview

A MATLAB-based residential Home Energy Management System (HEMS) designed to coordinate solar photovoltaic (PV) generation, battery energy storage and grid electricity to meet household energy demand while reducing dependence on the electricity grid.

The system uses a rule-based energy management strategy to determine when to utilise solar generation, charge or discharge the battery, and import electricity from the grid.

## Project Objectives

- Model hourly residential electricity demand and solar PV generation.
- Develop a battery energy storage model with SOC constraints.
- Implement an energy management strategy for coordinating PV, battery and grid supply.
- Evaluate system performance over a 24-hour simulation.
- Compare grid electricity consumption with and without battery storage.

## Simulation Parameters

- Simulation duration: 24 hours.
- Battery capacity: 15 kWh.
- Initial battery SOC: 60%.
- Minimum battery SOC: 20%.
- Maximum battery SOC: 90%.
- Charging efficiency: 95%.
- Discharging efficiency: 95%.

## Key Results

| Performance Indicator | Result |
|---|---:|
| Total PV Generation | 30.40 kWh |
| Household Energy Demand | 30.70 kWh |
| Battery Charging Energy | 8.28 kWh |
| Battery Discharging Energy | 13.18 kWh |
| Final Battery SOC | 20% |
| Grid Import with Battery | 3.63 kWh |
| Grid Import without Battery | 16.80 kWh |
| Reduction in Grid Import | 78.39% |

## Tools and Technologies

- MATLAB
- MATLAB Online
- Energy System Modelling
- Battery Energy Storage Simulation
- Renewable Energy Integration

## How to Run

1. Download `HEMS_Simulation.m`.
2. Open MATLAB.
3. Load the script into MATLAB.
4. Run the script to reproduce the 24-hour simulation and performance evaluation.

## Future Improvements

- Incorporating battery charging and discharging power constraints.
- Introducing household load forecasting.
- Implementing optimisation-based energy management.
- Investigating demand-side management strategies.

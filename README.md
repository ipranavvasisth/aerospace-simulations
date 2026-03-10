# Aerospace Engineering Simulations

A collection of engineering simulations built in Python, focused on 
propulsion and aerospace applications.

---

## 1. Brayton Cycle Simulator

### What is the Brayton Cycle?
The Brayton Cycle is the thermodynamic cycle behind every jet engine 
and gas turbine. Air is compressed, fuel is burned at constant 
pressure, the hot gas expands through a turbine producing work, 
and exhaust is rejected. 

### What this simulation does
- Calculates temperature and pressure at all four states of the cycle
- Computes key performance parameters:
  - Thermal Efficiency
  - Net Work Output
  - Heat Added and Rejected
  - Turbine and Compressor Work
  - Back Work Ratio (BWR)
- Plots Thermal Efficiency vs Compression Ratio
- Plots the Temperature-Entropy (T-S) Diagram

### Libraries Used
- NumPy
- Matplotlib

### Key Results (at Compression Ratio = 10, T_inlet = 1400 K)
| Parameter | Value |
|-----------|-------|
| Thermal Efficiency | 48.21% |
| Net Work Output | 397,642 J/kg |
| Back Work Ratio | 41.37% |

### Sample Outputs

<!-- After uploading your plot images to the repo, 
replace the filenames below with your actual image filenames -->

![Efficiency vs Compression Ratio](efficiency_plot.png)
![T-S Diagram](ts_diagram.png)

---

## About
Built as part of my self-directed learning toward aerospace and 
propulsion engineering. Currently Semester 2, Mechanical Engineering, 
Bangalore Institute of Technology.

More simulations coming — rocket nozzle flow, trajectory simulation, 
and CFD basics.

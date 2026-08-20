# SRAMGuard

## 6T SRAM Stability Analysis and Transistor Sizing Optimization

SRAMGuard is a circuit-level study of a 6T SRAM cell focused on analyzing memory stability and improving transistor sizing.

## Objectives

- Analyze baseline 6T SRAM behavior.
- Evaluate Hold SNM.
- Analyze read stability.
- Analyze write ability.
- Study PVT variation.
- Perform Monte Carlo statistical analysis.
- Sweep transistor sizes.
- Select an improved transistor sizing configuration.
- Compare baseline and optimized results.

## Tools

- Ubuntu Linux
- ngspice
- Python 3
- NumPy
- Matplotlib

## Optimized Sizing

| Device | Baseline | Optimized |
|---|---:|---:|
| Pull-up | 1.00 um | 1.25 um |
| Pull-down | 1.50 um | 1.25 um |
| Access | 0.75 um | 0.50 um |

## Key Results

### Hold Stability

Baseline Hold SNM: **559.34 mV**

Optimized Hold SNM: **581.01 mV**

Improvement: **3.87%**

### Read Stability

Baseline maximum Q disturbance: **1.436370 V**

Optimized maximum Q disturbance: **1.136804 V**

Reduction: **20.86%**

### PVT

9 VDD-temperature corners were evaluated for the optimized VTC-based SNM analysis.

Minimum optimized SNM: **519.43 mV**

Maximum optimized SNM: **637.35 mV**

Average optimized SNM: **578.88 mV**

### Monte Carlo

100 samples were evaluated.

| Metric | Baseline | Optimized |
|---|---:|---:|
| Mean SNM | 556.25 mV | 688.41 mV |
| Standard deviation | 16.62 mV | 16.06 mV |
| Minimum SNM | 510.04 mV | 645.45 mV |
| Maximum SNM | 601.42 mV | 729.97 mV |

Mean SNM improvement: **23.76%**

## Final Interpretation

The selected transistor sizing improves the measured Hold SNM and reduces the maximum read disturbance compared with the baseline configuration.

The optimized configuration is:

**PU = 1.25 um, PD = 1.25 um, AX = 0.50 um**

The PVT and Monte Carlo analyses use the same inverter/VTC-based proxy methodology established in the baseline workflow. The read, write, and transistor-sizing analyses include 6T SRAM simulations.

## Results

Final graphs and numerical results are available in:

`18_final_results/`

including:

- `final_summary.csv`
- `baseline_vs_optimized_snm.png`
- `pvt_baseline_vs_optimized.png`
- `monte_carlo_baseline_vs_optimized.png`
- `RESULTS_SUMMARY.md`

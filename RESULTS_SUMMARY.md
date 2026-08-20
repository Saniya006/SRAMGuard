# SRAMGuard – Final Results

## Optimized 6T SRAM Sizing

| Transistor | Baseline | Optimized |
|---|---:|---:|
| Pull-up (PU) | 1.00 um | 1.25 um |
| Pull-down (PD) | 1.50 um | 1.25 um |
| Access (AX) | 0.75 um | 0.50 um |

## Hold Stability

| Parameter | Baseline | Optimized | Improvement |
|---|---:|---:|---:|
| Hold SNM | 559.34 mV | 581.01 mV | +3.87% |

## Read Stability

| Parameter | Baseline | Optimized | Change |
|---|---:|---:|---:|
| Maximum Q disturbance | 1.436370 V | 1.136804 V | 20.86% lower |

## PVT Analysis

Optimized VTC-based PVT SNM:

- Minimum: 519.43 mV
- Maximum: 637.35 mV
- Average: 578.88 mV
- PVT corners evaluated: 9

## Monte Carlo Analysis

100 samples were evaluated.

| Parameter | Baseline | Optimized |
|---|---:|---:|
| Mean SNM | 556.25 mV | 688.41 mV |
| Standard deviation | 16.62 mV | 16.06 mV |
| Minimum SNM | 510.04 mV | 645.45 mV |
| Maximum SNM | 601.42 mV | 729.97 mV |

Mean Monte Carlo SNM improvement: **23.76%**

## Final Conclusion

The optimized sizing of PU = 1.25 um, PD = 1.25 um and AX = 0.50 um provides improved SRAM stability compared with the baseline configuration.

The measured Hold SNM increases by 3.87%, while the maximum read disturbance decreases by 20.86%. The optimized design also maintains positive SNM across all evaluated PVT corners and shows improved Monte Carlo mean SNM with slightly reduced variation.

The PVT and Monte Carlo results use the same inverter/VTC-based proxy methodology used in the established baseline workflow. Read, write, and transistor-sizing analyses include the 6T SRAM simulations.

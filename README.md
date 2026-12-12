# Thermal & Voiding Analysis of Large-Size FCBGA Packages

Course project, IP5010 Heat Transfer in Electronic Packaging, IIT Hyderabad (Prof. Venkata Subbaiah K)
Team: M. Sai Suhas, Gona Meghana, Dharma Teja, Para Akhil

The project replicates and extends J. Su et al., *"Effect of Thermal Interface Materials on Thermal Performance and Reliability of Large-Size Flip Chips"* (ICEPT 2023, DOI [10.1109/ICEPT59018.2023.10492353](https://doi.org/10.1109/ICEPT59018.2023.10492353)). It has two parts:

1. **Thermal performance:** five parametric sweeps on a full FCBGA model in Ansys Icepak (TIM bond-line thickness, TIM conductivity, chip power, wind speed and TIM coverage).
2. **Voiding:** random TIM voids generated in MATLAB, built in SolidWorks and simulated in Icepak, to see how voids create hot spots.

![FCBGA architecture](figures/01_package_architecture.jpg)

## Model

| Component | Size (mm) | k (W/m·K) |
|---|---|---|
| Substrate | 52.5 × 52.5 × 1.0 | 0.35 |
| Bumps (SAC305) | D 0.1, H 0.08, pitch 0.2 | 64 |
| Die (Si) | 24.4 × 24.4 × 0.7 | 180 |
| TIM1 (die to lid) | 24.4 × 24.4 × 0.05 | 3.5 |
| Lid (Cu) | 52.5 × 52.5 × 0.7 | 400 |
| TIM2 (lid to heatsink) | 52.5 × 52.5 × 0.1 | 5.4 |
| Heatsink (Cu) | 60 × 60 × 30, 20 fins | 400 |

![Icepak model](figures/02_icepak_model.jpg)

## Part 1: parametric sweeps (120 W, 3 m/s unless swept)

| Sweep | Range | Result |
|---|---|---|
| TIM1 BLT | 25 → 200 µm | T<sub>j</sub> +9.8 °C (76.1 → 85.8 °C), roughly linear |
| TIM2 BLT | 25 → 200 µm | T<sub>j</sub> +3.7 °C, about 2.7 times less sensitive than TIM1 |
| TIM conductivity | 1 → 10 W/m·K | −7.9 °C from 1 to 5 W/m·K; only about 1 °C more up to 10 |
| Chip power | 30 → 210 W, six TIM k values | Linear; about 180 W is the maximum at T<sub>j</sub> ≤ 100 °C |
| Wind speed | 1 → 5 m/s | −36 °C from 1 to 2 m/s; plateaus beyond ~3 m/s |
| TIM coverage | 100 → 50 % | Nearly flat above 80 %; +7.4 °C at 50 % |

![BLT sweep](figures/03_blt.jpg)

![TIM conductivity sweep](figures/04_tim_conductivity.jpg)

![Chip power sweep](figures/05_chip_power.jpg)

![Wind speed sweep](figures/06_wind_speed.jpg)

![Coverage sweep](figures/07_coverage.jpg)

### Comparison with the base paper

| Study | Paper | This work |
|---|---|---|
| T<sub>j</sub> rise, TIM1 BLT 25 → 200 µm | ≈ +11 °C | +9.8 °C |
| T<sub>j</sub> rise, TIM2 BLT 25 → 200 µm | ≈ +4.2 °C | +3.7 °C |
| T<sub>j</sub> drop, k 1 → 5 W/m·K | ≈ −7.5 °C | −7.9 °C |
| Diminishing-returns k | ~10 W/m·K | ~10 W/m·K |
| Coverage threshold | < 80 % | < 80 % |
| Max power at T<sub>j</sub> ≤ 100 °C | ≈ 180 W | ≈ 180 W |

Every trend and design threshold matches. The absolute values differ slightly, most likely because of differences in turbulence model, radiation and mesh.

![Comparison with paper](figures/10_vs_paper.jpg)

## Part 2: TIM voids

A simplified die–TIM–lid "sandwich" isolates the main heat path, which allows a fine mesh around the voids.

The voids were made in three steps:

1. A MATLAB script places random, non-overlapping circular voids until it reaches the target porosity (10 %, R<sub>max</sub> = 2 mm). This run gave 13 voids.
2. The voids are exported as a CSV, and a macro draws them into the TIM sketch in SolidWorks.
3. The geometry is imported into Icepak, with the voids filled with air.

![Void generation](figures/08_void_generation.jpg)

**Result:**

- With no voids, the TIM shows a smooth gradient from the inlet edge to the exhaust edge.
- With voids, the pattern changes to concentric hot spots around each void, because heat has to detour around the insulating air pockets.
- Larger voids (R ≥ 1.5 mm) cause the strongest spikes.

![Voids comparison](figures/09_void_comparison.jpg)

*Note:* the absolute temperatures in the sandwich runs are not physical. The model dissipates 120 W from a bare copper lid with no heatsink boundary condition. The next step is to apply an effective heatsink boundary on the lid (h ≈ 1000 W/m²·K). The void results are used only for the change in hot-spot pattern.

## Conclusions

1. TIM conductivity plateaus at about 10 W/m·K. Premium TIMs only pay off once BLT, coverage and the heatsink are optimised.
2. TIM1 BLT matters much more than TIM2 BLT, so keep TIM1 thin (≤ 50 µm).
3. TIM coverage must stay above 80 %, which makes pump-out and dry-out real reliability risks.
4. Airflow is the biggest lever at low wind speeds.
5. Voids concentrate heat into local hot spots.

## Tools

Ansys Icepak (AEDT 2025 R1), MATLAB, SolidWorks

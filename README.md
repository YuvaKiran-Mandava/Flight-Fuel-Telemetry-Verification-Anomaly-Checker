# Flight Fuel Telemetry Verification & Anomaly Checker

An automated Python Verification & Validation (V&V) workflow applied to a 1,000,000-row synthetic aviation dataset (`air_india_fuel_and_emissions_1m.csv`) covering four aircraft models (`Boeing 777-300ER`, `Boeing 787-8`, `Airbus A350-900`, `Airbus A321neo`).

Designed to demonstrate entry-level aerospace V&V practices: input integrity verification, physics-based sanity checks, threshold-based outlier localization, and automated pass/fail assertions.

## Project Scope
1. **Input Integrity Check:** Verifies dataset shape (`1,000,000 × 9`), missing values (`0`), duplicate rows (`0`), and non-negative numeric bounds.
2. **Altitude Sanity Check:** Validates whether wide-body fuel burn per km varies realistically across cruise altitudes (`32,000–40,000 ft`).
3. **Efficiency Outliers (Worst 5%):** Flags flight legs above the 95th percentile fuel burn cutoff (`9.6299 L/km`) and isolates contributing operational factors.
4. **Automated Formula Assertions:** Verifies embedded cost and emissions calculations across all 1,000,000 records using `assert` checks.

## Key V&V Findings

### 1. Altitude Sanity Check
Wide-body mean fuel burn is virtually flat across all five cruise altitudes—showing that **altitude has no modeled aerodynamic effect** in this synthetic dataset:
- `32,000 ft`: **7.5227 L/km** (median `6.7931`)
- `34,000 ft`: **7.5280 L/km** (median `6.7952`)
- `36,000 ft`: **7.5229 L/km** (median `6.7910`)
- `38,000 ft`: **7.5270 L/km** (median `6.7919`)
- `40,000 ft`: **7.5225 L/km** (median `6.7888`)

![Wide-Body Altitude Sanity Check](altitude_sanity_check.png)

### 2. Efficiency Outliers — Worst 5%
- **Pass/Fail Threshold (95th percentile):** `9.6299 L/km` (**50,000** flagged outlier legs)
- **Outliers by Aircraft Model:**
  - `Boeing 777-300ER`: **37,633**
  - `Airbus A350-900`: **6,541**
  - `Boeing 787-8`: **4,949**
  - `Airbus A321neo`: **877**
- **Root-Cause Comparison (Outliers vs. Nominal 95%):**
  - Mean distance: **1,517.56 km** vs. **6,764.35 km** (short-haul climb/takeoff penalty dominates)
  - Mean payload: **34.56 t** vs. **29.75 t**
  - Mean headwind: **19.19 kts** vs. **3.74 kts**
  - Mean cruise altitude: **36,006.80 ft** vs. **35,998.21 ft** (confirms altitude sanity check finding)
  - Mean fuel burn: **10.94 L/km** vs. **6.39 L/km**

![Efficiency Outliers](efficiency_outliers.png)

### 3. Automated Formula & Envelope Assertions
- **PASS — ATF Cost Formula:** `fuel_cost_inr / total_fuel_burn_liters == 98.50 INR/L` across all 1,000,000 rows.
- **PASS — CO₂ Emissions Tolerance:** `(co2_emissions_tons * 1000) / total_fuel_burn_liters` stays within `2.51–2.53 kg/L` (`2.52 kg/L ±0.01`).
- **Additional Envelope Observation:** Every aircraft model—including the narrow-body `Airbus A321neo`—shares the same synthetic range (`500–12,499 km`) and payload (`12.0–48.0 t`) bounds, flagging unrealistic narrow-body flight legs.

## Files in This Repository
- `flight_fuel_vv_validator.ipynb` — Google Colab notebook with all verification steps and charts
- `altitude_sanity_check.png` — Bar chart of wide-body mean fuel burn by cruise altitude
- `efficiency_outliers.png` — Bar chart of worst 5% efficiency outliers by aircraft model
- `README.md` — Project overview, findings, and usage instructions

*(Note: The 1M-row CSV dataset is excluded from this repository due to GitHub's file size limit. Upload `air_india_fuel_and_emissions_1m.csv` to Google Colab before running the notebook.)*

## How to Run
1. Open `flight_fuel_vv_validator.ipynb` in Google Colab.
2. Upload `air_india_fuel_and_emissions_1m.csv` to the Colab session sidebar.
3. Run all cells (`Runtime → Run all`).

## Tools Used
- Python (`pandas`, `matplotlib`)
- Google Colab

# NEST test houses: simulated Dutch detached houses, meter records and NEST's answers

This repository holds the data behind the paper *From meter data to a shared renovation plan* (A. Hurta, SBE27). It contains what went into NEST and what came out of it for 115 simulated Dutch detached houses built before 1992, together with the true wall and roof values that were hidden from NEST during the test.

**NEST itself is not included.** There is no code, model or setting of NEST here. The files show its inputs and its answers, so that the results in the paper can be checked and other methods can be tested on the same houses.

## What is here

| Path | What it is |
|---|---|
| `definitions.csv` | One row per house: `id`, `set` (headline, stress or reference), `period`, `block`, `year`, `class`, `history`. |
| `given/houses.csv` | What a method may read about each house: glazing type (2 old double, 3 HR, 4 HR++), indoor temperature (°C), air leakage (0.35 air changes per hour), geometry and weather file. |
| `given/geometry.json` | The house geometry shared by every house (areas in m², volume in m³, window properties). |
| `given/De_Bilt_observed_20241201_20250209.epw` | The weather file of the simulations (1 December 2024 to 9 February 2025; December is warm-up). |
| `given/records/{id}_{variant}.npz` | Simulated hourly heating meter records. `kwh` has shape [26, 960]: records 0–24 carry meter noise, record 25 is noise-free. `seed` is the noise seed. Variants: `base`; for the 108 headline houses also `tplus1` / `tminus1` (true indoor temperature 1 K above / below the stated one) and `leak167` / `leak059` (true air leakage 1.67 / 0.59 times the stated one). |
| `hidden/truth.json` | The true values: U and Rc of wall and roof, the true scope, stand-in flags and, per variant, the true heat loss of each element over the 40 days (kWh and W/K). Its `fields` entry explains every field. |
| `answers/{arm}/{id}.json` | NEST's answer for every record: for wall and roof the median and 90% range of the heat loss (W/K and kWh over the 40 days), the probability of each scope (`neither`, `wall`, `roof`, `both`), and whether the answer passed NEST's reliability check (`reliable`). Arms: `hourly`, `total` (40-day total only), and the wrong-input arms `tplus1`, `tminus1`, `leak167`, `leak059`. |
| `design_parameters.json` | How the test houses were drawn from the published Dutch stock (shares and Rc ranges per period). |
| `results/right_wrong_per_house.csv` | Right or not per house and method, as scored in the paper. |
| `results/per_house.csv` | Per-house scores (right scope, within 10%, confidently wrong) per arm. |
| `weather/` | The KNMI source file and its attribution. |
| `SHA256SUMS` | Checksums of every file. |

How the scores are defined (right scope, within 10%, confidently wrong, the 95% intervals and the tests) is described in the Methods of the paper.

## Weather data

Hourly observations of KNMI station 260 De Bilt, 1 December 2024 to 9 February 2025. Source: KNMI. KNMI is not involved in this work and does not endorse it.

## Licence

The data in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite the paper when you use them. The KNMI weather data remain subject to KNMI's own terms (see `weather/LICENCE.md`).

> **2026 UNOFFICIAL.** \*2026 figures are UNOFFICIAL. The Arizona Secretary of State (SOS) results site (results.arizona.vote, served by app.enhancedvoting.com) labels the Nov 3, 2026 general election results "Unofficial Results" (data as of Nov 19, 2026, 4:35 PM CST; pulled Nov 19, 2026). All 15 counties report fully. The statewide canvass is scheduled for Nov 23, 2026, so these pages need a re-run after it. 2022 figures are the official SOS canvass of Dec 5, 2022. **P** = Democratic share of ACTIVE registered voters, from the G.E. (general election) row of the SOS State Voter Registration reports (2022 General Election and November 2026). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Arizona fitted equation (statewide, locked)

```
Arizona equation:  ΔG = +3.30 + 1.29 × (Dem registration-share drop, points)
Four decimals:     ΔG = +3.3019 + 1.2892 × (Dem registration-share drop, points)
```

| Item | Rounded | 4 decimals | 95% confidence interval |
|---|---|---|---|
| Constant (intercept) | +3.30 | +3.3019 | 0.38 to 6.22 |
| Multiplier (slope) | 1.29 | 1.2892 | 0.47 to 2.11 |
| Intercept standard error | 1.35 | 1.3510 | |
| Slope standard error | 0.38 | 0.3779 | |
| R² | 0.47 | 0.4724 | |
| Slope p-value | 0.005 | | |
| Residual standard error (points) | 2.03 | | |

Fitted by ordinary least squares across all 15 counties (n = 15): 2022 to 2026\* governor race, **active** registration (SOS State Voter Registration reports, G.E. row), S denominator = total ballots cast, locked gap formula. Registration-share drop = P 2022 − P 2026, in points. 2026 figures are UNOFFICIAL. Computed in Pass A (statsmodels OLS) and re-derived in Pass B (closed-form, pure Python) by verify_wiki.py; both give the same values at every displayed decimal.

**What it means:** across Arizona's counties, each 1-point drop in Democratic registration share goes with about 1.29 points of ΔG, starting from about +3.30 when the share does not fall. The fit explains about 47% of the county-to-county differences in ΔG; with 15 counties the slope is imprecise (standard error 0.38).

**Statewide check.** At the pooled statewide drop of 2.33 points the equation gives ΔG +6.30; the pooled statewide ΔG is +7.64.

**Worked example: Maricopa.** P fell from 30.05 to 28.11, a drop of 1.9411 points. Predicted ΔG = +3.3019 + 1.2892 × 1.9411 = +5.80. Actual ΔG = +7.92\*. Difference from the fitted line (actual − predicted) = +2.11\*. This difference is not the line-11 residual in the template below, which is ΔG minus the registration-share drop (+5.97\* for Maricopa).

## Robustness

| Fit | Constant (SE) | Multiplier (SE) | R² | n |
|---|---|---|---|---|
| Locked: ΔG on drop, unweighted | +3.30 (1.35) | 1.29 (0.38) | 0.47 | 15 |
| Weighted by 2026\* ballots | +6.43 (1.40) | 0.48 (0.60) | 0.05 | 15 |
| Narrowed (Yuma left out) | +3.46 (1.09) | 1.14 (0.31) | 0.53 | 14 |

Weighting by ballots lets Maricopa (+7.92 ΔG on a 1.94-point drop) dominate, and the slope is no longer distinguishable from zero (p = 0.44). Yuma is narrowed out by the rule on the [Floor and Ceiling](Floor-and-Ceiling) page.

## Forward fit, share form: G = m × (P ÷ 100) + b (Arizona-only constants)

This is the share version of the forward surplus equation, defined the same way as on the Nevada and Arkansas Locked Formula pages: **G = m × (P ÷ 100) + b**, fit by ordinary least squares across all 15 Arizona counties, each county weighted equally. **P** (the D in "m × (D/100)") is the Democratic share of active registration, in percent (0 to 100). The surplus **G = S − P**, in percentage points, where S is Democratic governor votes ÷ total ballots cast × 100. It uses Arizona data only. No other state's constant is reused.

| Fit | n | m (SE) | b (SE) | R² | Slope p | Residual SE | Mean abs. residual | Median abs. residual | Within ±1 / ±2 / ±3 pts |
|---|---|---|---|---|---|---|---|---|---|
| 2022, all counties | 15 | +16.8180 (12.70) | +8.3786 (4.10) | 0.1188 | 0.2083 | 5.21 | 4.1936 | 4.37 | 1 / 4 / 5 |
| 2026\*, all counties | 15 | +24.2672 (13.89) | +14.4575 (4.03) | 0.1901 | 0.1043 | 5.41 | 4.5740 | 4.52 | 0 / 2 / 4 |
| 2022, ballot-weighted | 15 | +22.0099 (12.95) | +12.3562 (4.04) | 0.1817 | 0.1131 | | 5.8377 | | |
| 2026\*, ballot-weighted | 15 | +30.4449 (15.18) | +17.9795 (4.40) | 0.2362 | 0.0662 | | 5.4577 | | |

**The locked Arizona share-form constants are the all-county fits: 2022 m = +16.8180, b = +8.3786; 2026\* m = +24.2672, b = +14.4575.** The 2026 constant is built on UNOFFICIAL results and must be re-locked after the Nov 23, 2026 canvass. Mean absolute residual: 4.1936 points (2022) and 4.5740 points (2026\*). Written with P in points instead of a fraction, the same lines are G = +8.38 + 0.168 × P and G = +14.46 + 0.243 × P (Graph 6).

- **Neither slope is significant** (p = 0.21 and 0.10), and the line explains only 12% (2022) and 19% (2026\*) of the county-to-county spread in G. Pooling both years with a year term, the 2026\* line sits 6.08 points higher at P = 0 (p = 0.30); its slope (P in points) differs by 0.074 (p = 0.70).
- **What m means.** G already contains −P, so m = −100 would mean S does not move with P at all, and m = 0 would mean S moves point for point with P. Arizona's 2026\* m of 24.27 means S rises about 1.24 points for each point of Democratic registration share across counties. It is not an "injection multiplier."
- **Ballot weighting** lets Maricopa (59.8% of 2026\* ballots) dominate; the weighted 2026\* slope (+30.44) is still not significant at the 5% level (p = 0.07).

**Worked check: Maricopa, 2026\*.** P = 28.11, so P ÷ 100 = 0.2811. Fitted G = 24.2672 × 0.2811 + 14.4575 = +21.28. Actual G = +28.44\*. Residual (actual − fitted) = +7.16\*.

### Every county against the share-form lines

Largest to smallest population. Residual = actual G − fitted G, in points. These are the vertical distances from each point to its line in Graph 6 (Forward fit), and they equal the fit22/res22/fit26/res26 columns of the county CSV in the repo.

| County | P 2026\* (%) | Actual G 2026\* | Fitted G 2026\* | Residual 2026\* | P 2022 (%) | Actual G 2022 | Fitted G 2022 | Residual 2022 |
|---|---|---|---|---|---|---|---|---|
| Maricopa | 28.11 | +28.44 | +21.28 | +7.16 | 30.05 | +20.53 | +13.43 | +7.09 |
| Pima | 36.25 | +27.74 | +23.25 | +4.49 | 39.07 | +20.75 | +14.95 | +5.80 |
| Pinal | 22.57 | +24.60 | +19.93 | +4.67 | 24.88 | +16.34 | +12.56 | +3.78 |
| Yavapai | 17.61 | +20.17 | +18.73 | +1.44 | 19.47 | +16.02 | +11.65 | +4.37 |
| Mohave | 11.81 | +14.93 | +17.32 | −2.39 | 14.02 | +10.59 | +10.74 | −0.15 |
| Yuma | 26.36 | +25.37 | +20.85 | +4.52 | 30.52 | +12.32 | +13.51 | −1.19 |
| Coconino | 38.24 | +28.68 | +23.74 | +4.94 | 40.26 | +21.73 | +15.15 | +6.58 |
| Cochise | 22.13 | +22.74 | +19.83 | +2.91 | 25.10 | +15.38 | +12.60 | +2.78 |
| Navajo | 31.17 | +16.13 | +22.02 | −5.89 | 34.97 | +9.10 | +14.26 | −5.16 |
| Apache | 49.72 | +16.72 | +26.52 | −9.81 | 53.14 | +12.53 | +17.32 | −4.79 |
| Gila | 21.60 | +14.47 | +19.70 | −5.23 | 24.83 | +8.82 | +12.56 | −3.73 |
| Santa Cruz | 41.49 | +28.70 | +24.53 | +4.17 | 48.04 | +17.52 | +16.46 | +1.06 |
| Graham | 20.07 | +13.22 | +19.33 | −6.11 | 23.31 | +4.74 | +12.30 | −7.56 |
| La Paz | 16.35 | +16.55 | +18.43 | −1.87 | 19.01 | +10.42 | +11.58 | −1.16 |
| Greenlee | 24.85 | +17.48 | +20.49 | −3.01 | 31.10 | +5.89 | +13.61 | −7.72 |
| **Mean absolute residual** | | | | **4.5740** | | | | **4.1936** |

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100. 2022: the canvass "Total Ballots Cast" row; 2026\*: "Ballots Cast" on the SOS results site.
- **P** (Democratic registration share) = Democratic ACTIVE registered voters ÷ all ACTIVE registered voters × 100, from the G.E. row of the SOS State Voter Registration report for each year.
- **G** = S − P
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (P2026 − P2022)
- **Reverse step (residual).** Only where Democratic active registration fell: residual = ΔG − |P2026 − P2022|.
- **Solved backward: implied extra votes** = D2026 − (S2022 ÷ 100) × ballots2026
- **Registration-scaled gap** (the Nebraska wiki's "gap in votes" line, for comparison) = D2026 − D2022 × (DemReg2026 ÷ DemReg2022)

### Why these files

- **Registration report.** The SOS State Voter Registration report for each general election has an "Active" county table with an APR, P.E. and G.E. row. The G.E. row is the registration for the general election itself; its 2022 county totals equal the canvass "Total Eligible Registration" row, and its 2026 totals equal the "Registered Voters" shown on the SOS results site for every county.
- **Write-ins.** Total governor votes include write-ins; they are used only in the over-vote check. S divides by ballots cast.

## Blank template

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic active registered voters (SOS report, G.E. row) | ______ | ______ |
| 5 | All active registered voters (same row) | ______ | ______ |
| 6 | P = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 |  | ______ |
| 9 | Registration-share drop = P 2022 − P 2026 |  | ______ |
| 10 | Did Democratic active registration fall? (line 4: 2026 < 2022) |  | Yes / No |
| 11 | If yes: residual = line 8 − line 9 |  | ______ |
| 12 | Implied extra votes = line 1 (2026) − line 3 (2022) ÷ 100 × line 2 (2026) |  | ______ |
| 13 | Predicted ΔG = +3.3019 + 1.2892 × line 9 |  | ______ |
| 14 | Distance from the Arizona line = line 8 − line 13 |  | ______ |

## Worked example: Yuma (ceiling county)

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 20,063 | 25,161 |
| 2 | Total ballots cast | 46,830 | 48,636 |
| 3 | S | 42.84% | 51.73% |
| 4 | Democratic active registered voters | 32,090 | 29,502 |
| 5 | All active registered voters | 105,133 | 111,922 |
| 6 | P | 30.52% | 26.36% |
| 7 | G | +12.32 | +25.37 |
| 8 | ΔG | | +13.05 |
| 9 | Registration-share drop | | 4.16 |
| 10 | Democratic active registration fell? | | Yes |
| 11 | Residual | | +8.89 |
| 12 | Implied extra votes | | +4,324 |
| 13 | Predicted ΔG | | +8.67 |
| 14 | Distance from the Arizona line | | +4.38 |

## Every county against the locked line

Largest to smallest population.

| County | Registration-share drop (pts) | Actual ΔG | Predicted ΔG | Actual − predicted |
|---|---|---|---|---|
| Maricopa | 1.94 | +7.92 | +5.80 | +2.11 |
| Pima | 2.83 | +7.00 | +6.95 | +0.05 |
| Pinal | 2.31 | +8.26 | +6.28 | +1.98 |
| Yavapai | 1.86 | +4.15 | +5.70 | −1.55 |
| Mohave | 2.21 | +4.34 | +6.15 | −1.81 |
| Yuma | 4.16 | +13.05 | +8.67 | +4.38 |
| Coconino | 2.02 | +6.95 | +5.91 | +1.04 |
| Cochise | 2.97 | +7.36 | +7.13 | +0.23 |
| Navajo | 3.80 | +7.03 | +8.20 | −1.17 |
| Apache | 3.42 | +4.18 | +7.72 | −3.53 |
| Gila | 3.24 | +5.64 | +7.48 | −1.83 |
| Santa Cruz | 6.55 | +11.18 | +11.75 | −0.57 |
| Graham | 3.24 | +8.48 | +7.48 | +1.01 |
| La Paz | 2.66 | +6.13 | +6.73 | −0.59 |
| Greenlee | 6.25 | +11.59 | +11.35 | +0.24 |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Arizona County PDF Information](Arizona-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)

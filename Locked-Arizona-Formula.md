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

## Forward fits: G vs P, Arizona-only constants

G = b + m × P, with P in points.

| Year | Constant b (SE) | Slope m (SE) | R² | n |
|---|---|---|---|---|
| 2022 | +8.38 (4.10) | 0.168 (0.127) | 0.12 | 15 |
| 2026\* | +14.46 (4.03) | 0.243 (0.139) | 0.19 | 15 |

Neither forward slope is significant (p = 0.21 and 0.10). Pooling both years with a year term, the 2026\* line sits 6.08 points higher at P = 0 (p = 0.30) and its slope differs by 0.074 (p = 0.70).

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

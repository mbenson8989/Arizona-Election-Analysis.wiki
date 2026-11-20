> **2026 UNOFFICIAL.** \*2026 figures are UNOFFICIAL. The Arizona Secretary of State (SOS) results site (results.arizona.vote, served by app.enhancedvoting.com) labels the Nov 3, 2026 general election results "Unofficial Results" (data as of Nov 19, 2026, 4:35 PM CST; pulled Nov 19, 2026). All 15 counties report fully. The statewide canvass is scheduled for Nov 23, 2026, so these pages need a re-run after it. 2022 figures are the official SOS canvass of Dec 5, 2022. **P** = Democratic share of ACTIVE registered voters, from the G.E. (general election) row of the SOS State Voter Registration reports (2022 General Election and November 2026). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## How to read floor and ceiling counties

Look for the pattern at both ends. The ceiling counties have the highest ΔG. The floor counties are the most Republican baseline, where there were the fewest Democrats to move.

- **The ceiling**, the single county with the highest ΔG, is **Yuma** at +13.05. Its S rose 8.89 points while its P fell 4.16.
- **The floor by ΔG**, the single county with the lowest ΔG, is **Yavapai** at +4.15. Its S rose 2.29 points while its P fell 1.86.

## Terminology

- **Ceiling counties** are the five largest ΔG: Yuma +13.05, Greenlee +11.59, Santa Cruz +11.18, Graham +8.48, Pinal +8.26. Their ΔS: Yuma +8.89, Greenlee +5.34, Santa Cruz +4.63, Graham +5.24, Pinal +5.95. Their ΔP: Yuma −4.16, Greenlee −6.25, Santa Cruz −6.55, Graham −3.24, Pinal −2.31.
- **Floor counties** are the most Republican baseline: the five lowest 2022 P. Mohave 14.02% (ΔG +4.34), La Paz 19.01% (ΔG +6.13), Yavapai 19.47% (ΔG +4.15), Graham 23.31% (ΔG +8.48), Gila 24.83% (ΔG +5.64). Read by 2022 Democratic share of ballots instead, the five lowest are Mohave, Graham, La Paz, Gila, Yavapai. Read by ΔG instead, the five lowest are Yavapai, Apache, Mohave, Gila, La Paz.
- **Graham** is both a floor and a ceiling county: a low 2022 Democratic registration share (23.31%) and one of the five largest ΔG (+8.48).
- **Non-loss counties** had no drop in Democratic active registration: Pinal (+465).
- **Loss counties** (residual step): the other 14.
- **Narrowed-out counties** distort the locked fit and are flagged below: Yuma.

## Ceiling and floor detail

Largest to smallest population.

| County | Group | Population | P 2022 | P 2026\* | S 2022 | S 2026\* | G 2022 | G 2026\* | ΔG | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Pinal | Ceiling | 539,380 | 24.88% | 22.57% | 41.22% | 47.17% | +16.34 | +24.60 | +8.26 | +9,608 |
| Yavapai | Floor | 252,552 | 19.47% | 17.61% | 35.49% | 37.78% | +16.02 | +20.17 | +4.15 | +2,791 |
| Mohave | Floor | 228,102 | 14.02% | 11.81% | 24.61% | 26.75% | +10.59 | +14.93 | +4.34 | +1,704 |
| Yuma | Ceiling | 224,449 | 30.52% | 26.36% | 42.84% | 51.73% | +12.32 | +25.37 | +13.05 | +4,324 |
| Gila | Floor | 53,801 | 24.83% | 21.60% | 33.65% | 36.06% | +8.82 | +14.47 | +5.64 | +509 |
| Santa Cruz | Ceiling | 50,020 | 48.04% | 41.49% | 65.55% | 70.19% | +17.52 | +28.70 | +11.18 | +659 |
| Graham | Floor and ceiling | 40,157 | 23.31% | 20.07% | 28.05% | 33.29% | +4.74 | +13.22 | +8.48 | +552 |
| La Paz | Floor | 16,711 | 19.01% | 16.35% | 29.42% | 32.90% | +10.42 | +16.55 | +6.13 | +186 |
| Greenlee | Ceiling | 9,312 | 31.10% | 24.85% | 36.99% | 42.34% | +5.89 | +17.48 | +11.59 | +112 |

## Regional constants

Not computed for Arizona. With 15 counties, a regional split leaves groups too small to fit a line, and Maricopa alone cast 59.8% of 2026\* ballots. The narrowed fit below is the robustness check instead.

## Counties narrowed out of the fit

Rule: Cook's distance > 4/n (0.267) or |externally studentized residual| > 2.5, in the locked ΔG-on-drop fit.

| County | Cook's distance | Studentized residual | Registration-share drop | ΔG |
|---|---|---|---|---|
| Yuma | 0.264 | 2.81 | 4.16 | +13.05 |

Without Yuma: ΔG = +3.46 + 1.14 × drop, R² 0.53, n = 14.

## County size

ΔG against log population: slope −0.53 per tenfold population, r = −0.14 (p = 0.63). The largest county (Maricopa, +7.92) sits near the statewide pooled ΔG (+7.64); the ceiling and floor both include small and mid-size counties.

## Over-ballot check

| Check | 2022 | 2026\* |
|---|---|---|
| Counties with more governor votes than ballots | none | none |
| Counties with more ballots than active registered voters | none | none |
| Smallest margin, ballots − governor votes | Greenlee, 41 | Greenlee, 21 |
| Ballots with no governor vote, share range | 1.22% to 1.70% | 0.75% to 1.82% |
| Highest turnout of active registration | Yavapai, 75.20% | Yavapai, 69.40% |
| Statewide turnout of active registration | 62.56% | 59.63% |

## All counties, turnout and blank governor lines

| County | Ballots 2022 | Governor votes 2022 | No governor vote 2022 | Turnout 2022 | Ballots 2026\* | Governor votes 2026\* | No governor vote 2026\* | Turnout 2026\* |
|---|---|---|---|---|---|---|---|---|
| Maricopa | 1,562,758 | 1,543,535 | 19,223 | 64.17% | 1,559,706 | 1,539,513 | 20,193 | 60.22% |
| Pima | 403,556 | 398,553 | 5,003 | 63.07% | 413,270 | 410,185 | 3,085 | 62.82% |
| Pinal | 145,600 | 143,826 | 1,774 | 55.43% | 161,571 | 160,327 | 1,244 | 55.39% |
| Yavapai | 124,871 | 123,191 | 1,680 | 75.20% | 121,818 | 120,679 | 1,139 | 69.40% |
| Mohave | 82,758 | 81,510 | 1,248 | 56.33% | 79,840 | 79,058 | 782 | 54.33% |
| Yuma | 46,830 | 46,111 | 719 | 44.54% | 48,636 | 47,998 | 638 | 43.46% |
| Coconino | 55,475 | 54,727 | 748 | 61.08% | 56,141 | 55,529 | 612 | 63.67% |
| Cochise | 47,284 | 46,666 | 618 | 61.10% | 46,817 | 46,360 | 457 | 56.66% |
| Navajo | 40,974 | 40,411 | 563 | 59.35% | 40,455 | 39,971 | 484 | 55.30% |
| Apache | 27,010 | 26,614 | 396 | 51.96% | 27,341 | 26,843 | 498 | 51.30% |
| Gila | 22,802 | 22,450 | 352 | 67.17% | 21,130 | 20,884 | 246 | 61.70% |
| Santa Cruz | 13,308 | 13,099 | 209 | 45.59% | 14,238 | 14,061 | 177 | 43.21% |
| Graham | 11,006 | 10,847 | 159 | 56.48% | 10,525 | 10,395 | 130 | 51.04% |
| La Paz | 5,594 | 5,499 | 95 | 49.46% | 5,343 | 5,277 | 66 | 47.12% |
| Greenlee | 2,487 | 2,446 | 41 | 53.27% | 2,088 | 2,067 | 21 | 45.28% |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Arizona Formula](Locked-Arizona-Formula) · [Graphs](Graphs) · [Arizona County PDF Information](Arizona-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)

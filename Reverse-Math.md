> **2026 UNOFFICIAL.** \*2026 figures are UNOFFICIAL. The Arizona Secretary of State (SOS) results site (results.arizona.vote, served by app.enhancedvoting.com) labels the Nov 3, 2026 general election results "Unofficial Results" (data as of Nov 19, 2026, 4:35 PM CST; pulled Nov 19, 2026). All 15 counties report fully. The statewide canvass is scheduled for Nov 23, 2026, so these pages need a re-run after it. 2022 figures are the official SOS canvass of Dec 5, 2022. **P** = Democratic share of ACTIVE registered voters, from the G.E. (general election) row of the SOS State Voter Registration reports (2022 General Election and November 2026). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels: one county, then the six largest, then the whole state. It is then solved backward for implied extra votes. Denominator: Democratic governor votes ÷ total ballots cast. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Maricopa County (the largest county)

| Step | Value |
|---|---|
| Democratic share of ballots (S) | 50.57% (2022: 790,352 of 1,562,758) → 56.55% (2026\*: 881,998 of 1,559,706): **+5.97 points** |
| Democratic active-registration share (P) | 30.05% (731,792 of 2,435,397) → 28.11% (727,925 of 2,589,827): **−1.94 points** |
| ΔG = ΔS − ΔP | **+7.92 points** |
| Reverse step: ΔG − registration-share loss | **+5.97** (the residual) |
| Implied extra votes | 881,998 − 50.57% × 1,559,706 = **about +93,190** |
| Registration-scaled gap (Nebraska "gap in votes", for comparison) | 881,998 − 790,352 × (727,925 ÷ 731,792) = about +95,822 |

Maricopa is the largest county (4,689,558 people, 67.9% of the statewide implied extra votes). Its Democratic active registration fell by 3,867 while its active rolls grew by 154,430, so P fell 1.94 points; its S rose 5.97 points.

## Step 2: the six largest counties

Largest to smallest population (U.S. Census Bureau, Vintage 2025 estimates).

| County | Population | P 2022 | P 2026\* | S 2022 | S 2026\* | ΔS (pts) | ΔP (pts) | ΔG (pts) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|
| Maricopa | 4,689,558 | 30.05% | 28.11% | 50.57% | 56.55% | +5.97 | −1.94 | +7.92 | +93,190 |
| Pima | 1,074,685 | 39.07% | 36.25% | 59.82% | 63.99% | +4.17 | −2.83 | +7.00 | +17,231 |
| Pinal | 539,380 | 24.88% | 22.57% | 41.22% | 47.17% | +5.95 | −2.31 | +8.26 | +9,608 |
| Yavapai | 252,552 | 19.47% | 17.61% | 35.49% | 37.78% | +2.29 | −1.86 | +4.15 | +2,791 |
| Mohave | 228,102 | 14.02% | 11.81% | 24.61% | 26.75% | +2.13 | −2.21 | +4.34 | +1,704 |
| Yuma | 224,449 | 30.52% | 26.36% | 42.84% | 51.73% | +8.89 | −4.16 | +13.05 | +4,324 |

ΔG is positive in all six. Together they cast 91.4% of 2026\* ballots. Five of the six lost Democratic active registrants; Pinal gained 465, so Pinal skips the residual step below.

## Step 3: all 15 counties

| Group | Counties | S 2022 | S 2026\* | P 2022 | P 2026\* | ΔS | ΔP | Pooled ΔG | County median ΔG (range) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 49.72% | 55.15% | 30.14% | 27.93% | +5.43 | −2.21 | +7.64 | +7.46 (+4.15 to +13.05) | +128,849 |
| Other nine counties | 9 | 49.29% | 53.39% | 35.67% | 32.30% | +4.10 | −3.38 | +7.47 | +7.03 (+4.18 to +11.59) | +8,358 |
| All Arizona counties | 15 | 49.68% | 55.00% | 30.66% | 28.33% | +5.32 | −2.33 | +7.64 | +7.03 (+4.15 to +13.05) | +137,207 |

- ΔG rose in 15 of 15 counties. The county-level SD of ΔG is 2.69 points; the mean is +7.55.
- **County size.** ΔG against log population: r = −0.14 (p = 0.63), not significant with 15 counties; Spearman rank correlation −0.17 (p = 0.54). ΔS: r = 0.22 (p = 0.42); ΔP: r = 0.57 (p = 0.03): larger counties lost less registration share.
- **Pooled solve-back.** Statewide S rose 5.32 points; applied to 2026\* ballots (2,608,919) that is about +138,683 votes. The county-by-county sum is +137,207, of which the 14 counties that lost Democratic registration account for +127,599.
- **Nebraska-style registration-scaled gap**, summed over all counties: +175,993 (Democratic governor votes 2026\* minus 2022 votes scaled by each county's change in Democratic active registration).

## Residual step: the 14 counties that lost Democratic active registrants

Residual = ΔG − |ΔP|. Pinal is left out because its Democratic active registration rose (65,357 → 65,822). Median residual +4.28.

| County | Population | Dem active reg 2022 | Dem active reg 2026\* | P change | ΔG | Residual = ΔG − \|ΔP\| | Implied extra votes |
|---|---|---|---|---|---|---|---|
| Maricopa | 4,689,558 | 731,792 | 727,925 | −1.94 | +7.92 | +5.97 | +93,190 |
| Pima | 1,074,685 | 250,018 | 238,460 | −2.83 | +7.00 | +4.17 | +17,231 |
| Yavapai | 252,552 | 32,326 | 30,907 | −1.86 | +4.15 | +2.29 | +2,791 |
| Mohave | 228,102 | 20,603 | 17,359 | −2.21 | +4.34 | +2.13 | +1,704 |
| Yuma | 224,449 | 32,090 | 29,502 | −4.16 | +13.05 | +8.89 | +4,324 |
| Coconino | 144,368 | 36,569 | 33,719 | −2.02 | +6.95 | +4.93 | +2,767 |
| Cochise | 126,332 | 19,423 | 18,287 | −2.97 | +7.36 | +4.39 | +2,057 |
| Navajo | 109,946 | 24,144 | 22,804 | −3.80 | +7.03 | +3.24 | +1,309 |
| Apache | 64,445 | 27,625 | 26,498 | −3.42 | +4.18 | +0.76 | +208 |
| Gila | 53,801 | 8,431 | 7,396 | −3.24 | +5.64 | +2.41 | +509 |
| Santa Cruz | 50,020 | 14,022 | 13,671 | −6.55 | +11.18 | +4.63 | +659 |
| Graham | 40,157 | 4,542 | 4,139 | −3.24 | +8.48 | +5.24 | +552 |
| La Paz | 16,711 | 2,150 | 1,854 | −2.66 | +6.13 | +3.48 | +186 |
| Greenlee | 9,312 | 1,452 | 1,146 | −6.25 | +11.59 | +5.34 | +112 |

## All 15 counties: full table

Largest to smallest population. D = Democratic governor votes, B = total ballots, R = Democratic active registered voters, A = all active registered voters.

| County | Population | D 2022 | B 2022 | S 2022 | R 2022 | A 2022 | P 2022 | D 2026\* | B 2026\* | S 2026\* | R 2026\* | A 2026\* | P 2026\* | ΔG | Registration-scaled gap |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Maricopa | 4,689,558 | 790,352 | 1,562,758 | 50.57 | 731,792 | 2,435,397 | 30.05 | 881,998 | 1,559,706 | 56.55 | 727,925 | 2,589,827 | 28.11 | +7.92 | +95,822 |
| Pima | 1,074,685 | 241,398 | 403,556 | 59.82 | 250,018 | 639,885 | 39.07 | 264,440 | 413,270 | 63.99 | 238,460 | 657,885 | 36.25 | +7.00 | +34,202 |
| Pinal | 539,380 | 60,019 | 145,600 | 41.22 | 65,357 | 262,694 | 24.88 | 76,211 | 161,571 | 47.17 | 65,822 | 291,682 | 22.57 | +8.26 | +15,765 |
| Yavapai | 252,552 | 44,316 | 124,871 | 35.49 | 32,326 | 166,052 | 19.47 | 46,024 | 121,818 | 37.78 | 30,907 | 175,542 | 17.61 | +4.15 | +3,653 |
| Mohave | 228,102 | 20,369 | 82,758 | 24.61 | 20,603 | 146,919 | 14.02 | 21,355 | 79,840 | 26.75 | 17,359 | 146,942 | 11.81 | +4.34 | +4,193 |
| Yuma | 224,449 | 20,063 | 46,830 | 42.84 | 32,090 | 105,133 | 30.52 | 25,161 | 48,636 | 51.73 | 29,502 | 111,922 | 26.36 | +13.05 | +6,716 |
| Coconino | 144,368 | 34,389 | 55,475 | 61.99 | 36,569 | 90,829 | 40.26 | 37,569 | 56,141 | 66.92 | 33,719 | 88,175 | 38.24 | +6.95 | +5,860 |
| Cochise | 126,332 | 19,137 | 47,284 | 40.47 | 19,423 | 77,394 | 25.10 | 21,005 | 46,817 | 44.87 | 18,287 | 82,634 | 22.13 | +7.36 | +2,987 |
| Navajo | 109,946 | 18,058 | 40,974 | 44.07 | 24,144 | 69,040 | 34.97 | 19,138 | 40,455 | 47.31 | 22,804 | 73,154 | 31.17 | +7.03 | +2,082 |
| Apache | 64,445 | 17,739 | 27,010 | 65.68 | 27,625 | 51,981 | 53.14 | 18,164 | 27,341 | 66.44 | 26,498 | 53,295 | 49.72 | +4.18 | +1,149 |
| Gila | 53,801 | 7,674 | 22,802 | 33.65 | 8,431 | 33,949 | 24.83 | 7,620 | 21,130 | 36.06 | 7,396 | 34,245 | 21.60 | +5.64 | +888 |
| Santa Cruz | 50,020 | 8,724 | 13,308 | 65.55 | 14,022 | 29,189 | 48.04 | 9,993 | 14,238 | 70.19 | 13,671 | 32,952 | 41.49 | +11.18 | +1,487 |
| Graham | 40,157 | 3,087 | 11,006 | 28.05 | 4,542 | 19,487 | 23.31 | 3,504 | 10,525 | 33.29 | 4,139 | 20,623 | 20.07 | +8.48 | +691 |
| La Paz | 16,711 | 1,646 | 5,594 | 29.42 | 2,150 | 11,311 | 19.01 | 1,758 | 5,343 | 32.90 | 1,854 | 11,338 | 16.35 | +6.13 | +339 |
| Greenlee | 9,312 | 920 | 2,487 | 36.99 | 1,452 | 4,669 | 31.10 | 884 | 2,088 | 42.34 | 1,146 | 4,611 | 24.85 | +11.59 | +158 |

---
**Related:** [Home](Home) · [Locked Arizona Formula](Locked-Arizona-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Arizona County PDF Information](Arizona-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)

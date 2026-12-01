# busy-director
Independent "Busy Directors" on US S&P 1500 Boards (2007-2024)

ACCT 3112: Accounting Data Management and Analytics (Group 11 Final Project)
The University of Hong Kong, HKU Business School

Live Report: https://yathimli.github.io/busy-director/
Research Poster: https://yathimli.github.io/busy-director/Group-11-Poster.html

Research Questions
This project investigates independent "busy directors" (directors who sit on multiple corporate boards) across US S&P 1500 firms from 2007 to 2024. Specifically, we test four hypotheses:
- H1 (Drivers of Board Busyness): Whether larger firms and firms with stronger prior operating performance (ROA) are more likely to have busy independent directors.
- H2 (Monitoring vs. Expertise): How board busyness relates to operating performance (ROA), market valuation (Tobin's Q), and earnings quality (Modified Jones discretionary accruals).
- H3 (Busy Executive Directors): How busyness among sitting executives who serve on external boards behaves over time and differs from outside independent directors.
- H4 (Market Pricing): Whether equity markets price unexpected changes in board busyness.

Data Sources
All data were obtained via Wharton Research Data Services (WRDS) for the 2007-2024 sample period:
- ISS Directors (risk.rmdirectors): Board composition, director classifications, and external board seats.
- Compustat (comp.funda): Annual firm financial statements and accounting variables.
- CRSP (crsp.msf, crsp.msenames, crsp.msi) & CRSP/Compustat Merged (crsp.ccmxpf_lnkhist): Monthly stock returns, market equity, and security-to-firm linking tables.
Note: Raw WRDS, Compustat, and CRSP datasets are licensed and are not uploaded to this repository. This repository contains only our R Markdown code and knitted HTML outputs.

Methodology
The analysis is implemented in R and R Markdown:
- Data Engineering: Multi-database merging across ISS, Compustat, and CRSP using sequential CUSIP and ticker matching with duplicate-key checks and strict temporal alignment.
- Accruals & Modelling: Cross-sectional industry-year Modified Jones accrual regressions, panel regressions, and an out-of-sample expanding-window model (trained on prior years only) to isolate unexpected board busyness.
- Robustness Checks: Resampling bootstrap checks and alternative inference specifications to verify stability across models.

Main Findings

H1: Larger firms have busier boards, but firms with higher past ROA do not (H1a supported, H1b not).
H2: Busier boards have a slightly higher Tobin's Q, with no difference in ROA or accruals (H2a not supported, H2b partly supported).
H3: Results are the same when busy directors are full-time executives (not supported).
H4: Unexpectedly busy boards earn slightly lower returns, significant only at 10% (not supported).
Repository Contents

- Group 11 Report.Rmd: Full R Markdown source for the empirical report.
- index.html: Knitted HTML version of the final report (hosted via GitHub Pages).
- Group 11 Poster.Rmd / Group-11-Poster.html: Source and knitted HTML for the companion research poster.

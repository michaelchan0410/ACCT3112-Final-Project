# Corporate Innovation and Stock Returns

## Project Overview

This project examines whether U.S. companies with more patents earn higher future stock returns and whether the stock market fully values corporate innovation.

We study publicly listed U.S. firms from 2011 to 2019 and investigate whether patent activity predicts stock performance in the following year.

## Research Question

- Do companies with more patents earn higher future stock returns?
- Does the stock market misprice innovation, or are higher returns simply compensation for risk?

## Data Sources

This project combines data from:

- WRDS US Patents Database
- Compustat North America
- CRSP (Center for Research in Security Prices)
- Fama-French Risk Factors

The final sample contains 24,154 firm-year observations from 4,333 U.S. companies between 2011 and 2019. 【2-d39674】

## Methodology

1. Count patents granted to each company in a calendar year.
2. Scale patent counts by total assets to measure innovation intensity.
3. Sort firms into four groups:
   - None (no patents)
   - Low patents
   - Mid patents
   - High patents
4. Measure stock performance from July of year t+1 to June of year t+2.
5. Compare returns across groups using regression analysis while controlling for:
   - Firm size
   - Book-to-market ratio
   - R&D intensity
   - Accruals
   - Profitability
   - Momentum
   - Industry and year effects
6. Perform additional tests using patent citations, risk-adjusted returns, profitability forecasts, and predictive models. 【2-d39674】

## Main Findings

- High-patent firms outperformed firms without patents by approximately 8.1 percentage points per year. 【2-d39674】【3-919ac6】
- After controlling for firm characteristics, the return advantage remained approximately 5.4 percentage points. 【2-d39674】【3-919ac6】
- Risk-adjusted returns remained positive, suggesting that standard risk factors cannot fully explain the effect. 【2-d39674】
- Patent citations did not provide additional explanatory power beyond patent counts. 【2-d39674】
- Evidence that investors systematically misprice innovation is mixed. The effect weakens when the COVID-19 period is excluded and highly innovative firms do not generate higher future profitability. 【2-d39674】

## Repository Contents

- `report.Rmd` – Full R Markdown report
- `report.pdf` – Final report
- `poster.Rmd` – Poster source code
- `poster.pdf` – Final research poster

## Authors

Chan Sze Chun  
Yip Tin Heng Kent  
Zhumabayeva Aisha

ACCT3112 Accounting Data Management and Analytics  
HKU Business School

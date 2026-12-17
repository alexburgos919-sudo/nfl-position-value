# Which NFL Skill Position Is the Most Valuable?

**Tools:** Python (pandas, NumPy, scikit-learn, Matplotlib, Seaborn), nflverse via `nflreadpy`
**Course:** Data Science 311, University of Oregon (Fall 2026)

## Question

NFL teams have a fixed salary cap, so every dollar spent on one player is a dollar not spent on another. This project asks which skill position (QB, RB, WR, TE) gives teams the most production for their money, and tests three common beliefs:

1. **Does pay buy production?** Does paying a player more get you more EPA, and is it different for running backs?
2. **Is the WR edge real?** Wide receivers produce the most EPA per dollar. Is that real, or just a result of cheap rookie contracts?
3. **Do RBs last less?** Do running backs really have shorter careers than other skill players?

**EPA (Expected Points Added)** measures how much a single play helped or hurt a team's chances of scoring. I summed each player's EPA over a season and used that as their production.

## Key findings

| Question | Answer | Evidence |
|---|---|---|
| Does pay buy production? | **Yes, except for RBs** | Extra EPA per 1% of the salary cap (veteran deals): QB +3.2, TE +2.2, WR +1.7, RB +0.3 (CI includes 0, p = 0.32). QB, WR and TE all p < 0.001. |
| Is the WR edge real? | **Only on rookie deals** | WRs beat TEs per dollar overall (p = 0.011), but the gap disappears on veteran contracts (p = 0.61). |
| Do RBs last less? | **Not in this data** | RB careers were 0.06 seasons longer than other positions (p = 0.61). Inconclusive given a rough career measure. |

**Bottom line:**
- **QB is the most valuable position.** Pay reliably buys QB production, and the gap between an elite and an average QB is about 101 EPA per season.
- **Don't pay running backs.** RB salary has no significant link to production.
- **Best bargain: a WR on a rookie deal.**
- A cross-validated model predicting player production cut prediction error by 18% versus a baseline on held-out 2024 and 2025 seasons.

## Figures

**Pay slope by position.** 1,000 bootstrap samples (resampling players) of each position's pay slope on veteran contracts. The dashed line at 0 means pay doesn't matter. QB, WR and TE sit above 0, while RB sits right on it.

![Bootstrap pay slopes by position](figures/pay_slopes_by_position.png)

**WR vs. TE value per dollar.** Permutation test of the WR minus TE difference in median EPA per 1% of cap. The observed gap of about 2.0 is in the tail (p = 0.011), but it disappears on veteran deals (p = 0.61).

![WR vs TE permutation test](figures/wr_te_permutation_test.png)

**Career length.** RBs look the same as QBs and WRs (median 2 seasons on a roster). Difference vs. other positions: p = 0.61.

![Career length by position](figures/career_length_by_position.png)

The full analysis is in [the notebook](notebooks/nfl_position_value.ipynb), in three parts: data cleaning and EDA, prediction, and inference.

## Data

- Source: [nflverse](https://github.com/nflverse), loaded with the `nflreadpy` Python package
- Seasons 2014 to 2025, QB, RB, WR and TE
- Joined three tables: contracts, player stats and rosters
- Final sample: 2,673 player-seasons with 50+ touches and a matching contract
- Pay is measured as a share of that season's salary cap, so contracts from different years are comparable

## Methods

1. **Data wrangling:** cleaned and joined contract, stats and roster data in pandas, and flagged rookie vs. veteran contracts.
2. **Value metrics:** measured position value three ways: salary cap cost, EPA per dollar, and career length.
3. **Modeling:** built and cross-validated linear, Ridge and logistic regression models (k-fold CV with hyperparameter tuning) to predict player production, tested on held-out 2024 and 2025 seasons.
4. **Inference:** bootstrap confidence intervals for each position's pay slope, and permutation tests for the WR vs. TE gap and career length.

## Limitations

- Association, not causation: teams pay players for past production, so pay and EPA are linked in both directions.
- EPA doesn't capture blocking, which undervalues TEs and RBs who block a lot.
- Only seasons with 50+ touches are included, which leaves out backups and short careers.
- Career length is a rough measure based on seasons on a roster within the 2014 to 2025 window.

## Repository

```
notebooks/nfl_position_value.ipynb    Full analysis: cleaning and EDA, prediction, inference
figures/                              Charts from the analysis
report/nfl_position_value_slides.pdf  Final presentation (PDF; .pptx also included)
requirements.txt                      Python packages
```

To reproduce, run `pip install -r requirements.txt` and then run the notebook top to bottom. It downloads the nflverse data itself, so no data files are needed.

---
**Alex Burgos** · Data Science, University of Oregon · [LinkedIn](https://www.linkedin.com/in/alex-burgos-517aa234b) · [More projects](https://github.com/alexburgos919-sudo)

# Analysis Steps — Cookie Cats A/B Testing

## Introduction

Cookie Cats isn’t just any puzzle game, it’s a worldwide hit! As players climb through the levels, they occasionally run into *gates* points where they either wait or make an in-app purchase to continue. These gates are more than obstacles; they’re strategic pauses, designed to boost long-term engagement.

But here’s the million-dollar question:  
**Where should we put these gates so that players stick around longer and have more fun?**

---

## Data Source
This analysis is powered by the **"Mobile Games A/B Testing - Cookie Cats"** dataset from Kaggle.  
It includes: `userid`, `version`, `sum_gamerounds`, `retention_1`, and `retention_7`.  
Data link: [Kaggle Dataset](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

---

## Problem Statement
1. How can we increase in-game purchases *and* keep players playing longer?
2. Does lowering the gate (from level 40 to level 30) make players more likely to stick around?

---

## Objective
The CEO suspects that having the first gate at **level 30** might be too early, causing players to leave.  
The hypothesis: **Moving the gate to level 40 will boost retention and gameplay.**  
Our mission: test that hypothesis with real data.

---

## Pre-Analysis Checklist

1. **Understand the Experiment Setup**  
   - Is this a proper A/B test?  
   - How big are the groups? Is that enough for strong conclusions?  
   - When was the data collected?

2. **Data Quality Checks**  
   - Missing values? Outliers?  
   - Are both test and control groups consistently recorded?

3. **Metric Verification**  
   - Retention measured at 1-day and 7-day marks.  
   - Drop in player numbers at higher levels signals game difficulty.

4. **Initial Exploration**  
   - Compare retention and game rounds before any statistical testing.  
   - Plot player progress for each group.  
   - Look for churn spikes at gate levels.

5. **Confounder Checks**  
   - Are player demographics, devices, and countries balanced across groups?  
   - Were both groups exposed to the same promotions and updates?

---

## Analysis Workflow

1. **Import Packages and Setup Environment**  
2. **Read and Process Data**  
3. **Handle Missing Values & Outliers**  
4. **Define Key Metrics**  
5. **Create Crosstabs** for retention rates and total rounds played.  
   - Gate 30 → 7-day retention: **18.7%**  
   - Gate 40 → 7-day retention: **17.8%**

6. **Run Statistical Tests**  
   - **Shapiro Test for Normality** → p < 0.05 → Not normally distributed.  
   - **Levene’s Test for Equal Variance** → p > 0.5 → Equal variance confirmed.  
   - **Mann–Whitney U Test** (non-parametric) → Significant difference found.

7. **Interpret Results**  
   - Gate 30 group played more rounds and had better retention than Gate 40.  
   - Hypothesis **rejected** — moving the gate didn’t help.

---

## Conclusion
Our data-driven verdict: **Keep the gate at level 30**.  
Players play longer and stick around more compared to when it’s at level 40.

For a deep dive, see the Python notebook and executive summary PDF.

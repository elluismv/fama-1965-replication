# Replicating Fama (1965): The Behavior of Stock Market Prices

An empirical replication of Eugene F. Fama's seminal 1965 study on stock market price behavior using historical financial market data.

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Finance](https://img.shields.io/badge/Domain-Quantitative%20Finance-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## Overview

Eugene F. Fama's 1965 paper *The Behavior of Stock Market Prices* is considered one of the foundational works in modern financial economics.

This project reproduces key empirical analyses presented in the original paper using historical stock price data. The objective is to evaluate whether financial returns exhibit the statistical properties described by Fama and to compare empirical evidence with theoretical assumptions commonly used in finance.

>***KeyWords:*** Excel, statistical analysis, time series & dinancial data analysis
---

## Objectives

- Replicate selected empirical results from Fama (1965).
- Analyze the statistical behavior of financial returns.
- Compare empirical return distributions with the normal distribution.
- Evaluate distributional assumptions using classical statistical tests.
- Discuss the implications for financial modeling and risk analysis.

---

## Assets Analyzed

The study considers historical price data for:

- Tesla
- Cemex
- Peñoles
- SPY

Daily, weekly, and monthly returns were analyzed independently.

---

## Methodology

The analysis includes:

- Return calculation
- Frequency distributions
- Empirical vs. Normal Distribution
- Jarque–Bera Test
- Ljung–Box Test
- Runs Test
- Autocorrelation analysis

---

<p align="center">
  <img src="figures/1.png" width="750">
</p>


## Main Findings

The empirical analysis shows that:

- Daily returns exhibit heavier tails than predicted by the normal distribution.
- Aggregating returns over longer horizons produces distributions closer to normality.
- Statistical tests reject perfect normality in most cases.
- Evidence broadly supports several conclusions originally reported by Fama (1965), while highlighting differences across assets and sampling frequencies.

<p align="center">
  <img src="figures/2.png" width="750">
</p>

### Financial Relevance

Understanding the statistical behavior of asset returns is fundamental for:

- Portfolio management
- Risk measurement
- Derivative pricing
- Financial forecasting
- Quantitative investment strategies

---

## Key Insights

This project illustrates one of the most important ideas in quantitative finance: financial markets rarely behave exactly as assumed by classical models. By comparing empirical return distributions with the normal distribution across different time horizons, the analysis highlights how aggregation affects distributional properties and why validating statistical assumptions is essential before applying financial models.

<p align="center">
  <img src="figures/3.png" width="750">
</p>


---

## Documentation

This repository includes:

- Excel workbook containing the complete analysis
- Historical financial datasets
- Technical report (Spanish)

> **Note:** The report was originally prepared in Spanish as part of a graduate-level course in Financial Engineering.

---

## Reference

Fama, E. F. (1965). *The Behavior of Stock-Market Prices*. Journal of Business, 38(1), 34–105.

---
# 📊 Chinese Baijiu Industry: Financial Performance & Valuation Analysis

**ACC102 Mini Assignment — Track 2: GitHub Data Analysis Project**  
Xi'an Jiaotong-Liverpool University | IBSS | 2024–25 Semester 2

---

## Overview

This project performs a comprehensive financial analysis of five major listed Chinese Baijiu (白酒) companies over the period 2020–2024. Using Python, it computes and visualises key financial ratios, growth metrics, and statistical comparisons to answer the core analytical question:

> **Which listed Chinese Baijiu companies offer the strongest financial performance and relative valuation attractiveness, and what do key financial ratios reveal about sector dynamics?**

**Target Audience:** Junior equity analysts, finance students, and retail investors seeking a data-driven entry point into China's premium spirits sector.

---

## Companies Analysed

| Company | Ticker | Exchange |
|---------|--------|----------|
| Kweichow Moutai (贵州茅台) | 600519 | Shanghai (SSE) |
| Wuliangye Yibin (五粮液) | 000858 | Shenzhen (SZSE) |
| Luzhou Laojiao (泸州老窖) | 000568 | Shenzhen (SZSE) |
| Shanxi Fenjiu (山西汾酒) | 600809 | Shanghai (SSE) |
| Yanghe Brewery (洋河股份) | 002304 | Shenzhen (SZSE) |

---

## Analytical Workflow

```
Data Construction → Cleaning → Feature Engineering → Visualisation → Statistical Testing → Insights
```

The notebook covers:

1. **Data Loading** — Simulated financial data based on publicly reported annual report figures (2020–2024), with full source disclosure
2. **Data Cleaning** — Missing value checks, data type validation, unit standardisation
3. **Feature Engineering** — Computation of Net Profit Margin (NPM), Return on Assets (ROA), Return on Equity (ROE), Asset Turnover, YoY Revenue Growth, and CAGR
4. **Visualisations** — 7 publication-quality charts including trend lines, bar charts, heatmaps, scatter plots with regression
5. **Correlation Analysis** — Pearson correlation matrix across all metrics
6. **Statistical Testing** — One-way ANOVA to test whether NPM differences across companies are statistically significant
7. **Key Findings** — Structured summary of actionable insights

---

## Key Findings

- **Moutai dominates**: CNY 173.8B revenue (2024) with ~49.5% net profit margin — comparable to luxury goods leaders
- **Shanxi Fenjiu**: Fastest CAGR of ~33.7% (2020–2024), driven by premiumisation strategy
- **Sector-wide NPM >30%**: Reflects strong pricing power and regulatory moats across all five companies
- **ROE improving across the board**: All companies show compounding capital efficiency gains
- **ANOVA result**: Margin differences are statistically significant (F = 312.8, p < 0.001)

---

## Repository Structure

```
├── ACC102_Baijiu_Financial_Analysis.ipynb   # Main analysis notebook
├── README.md                                 # This file
├── ACC102_Reflection_Report.md               # 500–800 word reflection
└── figures/
    ├── fig1_revenue_netincome_trend.png
    ├── fig2_profitability_ratios.png
    ├── fig3_heatmap_2024.png
    ├── fig4_revenue_growth.png
    ├── fig5_correlation.png
    ├── fig6_roe_vs_npm.png
    └── fig7_cagr.png
```

---

## Requirements

```
python >= 3.10
pandas >= 2.0
numpy >= 1.24
matplotlib >= 3.7
seaborn >= 0.12
scipy >= 1.10
```

Install all dependencies:
```bash
pip install pandas numpy matplotlib seaborn scipy
```

---

## Running the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/[your-username]/acc102-baijiu-analysis.git
   cd acc102-baijiu-analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy
   ```

3. Launch Jupyter:
   ```bash
   jupyter notebook ACC102_Baijiu_Financial_Analysis.ipynb
   ```

4. Run all cells: **Kernel → Restart & Run All**

> **Note:** No external API keys or data downloads required. All data is self-contained within the notebook.

---

## Data Sources

This notebook uses simulated financial data constructed from publicly available sources:

- Kweichow Moutai, Wuliangye, Luzhou Laojiao, Shanxi Fenjiu, and Yanghe annual reports (2020–2024)
- CSRC (China Securities Regulatory Commission) filings
- Published equity research: Zhejiang Securities, Tianfeng Securities, Huachuang Securities, Goldman Sachs China
- **Data referenced:** April 2025

All data are used for educational purposes only.

---

## AI Use Disclosure

Claude (Anthropic, Sonnet 4, April 2025) was used to assist with structuring the analytical narrative and reviewing code logic. All data construction, code execution, chart generation, and analytical conclusions were authored and verified by the student.

---

*ACC102 — Artificial Intelligence-Driven Data Analytics | IBSS, Xi'an Jiaotong-Liverpool University*

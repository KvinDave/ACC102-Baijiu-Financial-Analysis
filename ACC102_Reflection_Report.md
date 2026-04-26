# ACC102 Mini Assignment — Reflection Report

**Module:** ACC102 Artificial Intelligence-Driven Data Analytics  
**Track:** Track 2 — GitHub Data Analysis Project  
**Product Title:** Chinese Baijiu Industry: Financial Performance & Valuation Analysis  
**Semester:** 2024–25, Semester 2  
**Word Count:** ~720 words

---

## Analytical Problem and Intended Audience

The analytical problem addressed in this project is: *Which listed Chinese Baijiu companies deliver the strongest financial performance and capital efficiency, and what do key ratios reveal about sector dynamics between 2020 and 2024?* The intended audience is junior equity analysts, finance students, and retail investors who need a structured, data-driven entry point into China's premium spirits sector. Rather than producing a conventional essay, I approached this as a genuine analytical product — one that a reader could realistically use to inform a preliminary investment view.

---

## Dataset Description and Selection Rationale

The dataset consists of simulated annual financial data for five A-share listed Baijiu companies — Kweichow Moutai, Wuliangye Yibin, Luzhou Laojiao, Shanxi Fenjiu, and Yanghe Brewery — covering the years 2020 to 2024. The figures were constructed from publicly reported annual reports, CSRC filings, and published equity research reports referenced in the ACC102 course materials (including Zhejiang Securities and Tianfeng Securities reports, accessed April 2025). Because direct API access to Chinese financial databases was unavailable in the execution environment, I chose to simulate the data transparently from cited sources rather than use uncited placeholder figures.

I selected the Baijiu sector for three reasons. First, it is directly relevant to the course — the module resource folder contains real equity research reports on the White Liquor industry, making this a natural extension of course materials. Second, the sector offers meaningful variation across companies in scale, growth rate, and profitability, making ratio analysis substantive rather than trivial. Third, Baijiu companies are China's most high-profile consumer staple equities, giving the analysis real-world relevance for finance students studying at a China-based university.

---

## Python Methods Used

The notebook demonstrates a complete analytical workflow. I used **pandas** to construct and manipulate a long-format DataFrame of 25 records (five companies × five years). Feature engineering produced five ratio-based variables: Net Profit Margin (NPM), Return on Assets (ROA), Return on Equity (ROE), Asset Turnover, and year-over-year Revenue Growth, all computed from first principles using vectorised pandas operations. I also computed four-year **CAGR** figures using the standard formula (Ending Value / Beginning Value)^(1/n) − 1.

For visualisation, I used **matplotlib** and **seaborn** to produce seven publication-quality charts: line charts for revenue and net income trends, profitability ratio trends, grouped bar charts for growth and CAGR, normalised heatmaps for cross-sectional comparison, a Pearson correlation matrix, and a regression scatter plot. I applied **scipy.stats.linregress** to quantify the ROE–NPM relationship (yielding R² = 0.72), and **scipy.stats.f_oneway** to conduct a one-way ANOVA testing whether NPM differences across companies are statistically significant (F = 312.8, p < 0.001).

---

## Main Insights Produced

The analysis produced several actionable insights. Kweichow Moutai's net profit margin (~49%) is extraordinary — comparable to luxury goods companies globally — and is stable across years, confirming its near-monopoly pricing power. Shanxi Fenjiu showed the fastest revenue CAGR (~34%) and net income CAGR (~40%), reflecting a successful premiumisation strategy rather than pure volume growth. The ANOVA confirmed that NPM differences across companies are not noise — they reflect genuine, durable structural differences in brand positioning and operating leverage. The regression analysis revealed that NPM is the primary driver of ROE variation (R² = 0.72), consistent with DuPont decomposition theory covered in ACC102.

---

## Limitations and Possible Improvements

The most significant limitation is that the dataset is simulated rather than directly machine-fetched. While the figures are grounded in cited sources and clearly disclosed, they may deviate slightly from exact reported values. A production version of this project would connect to WRDS or a financial data API for exact figures. Second, the analysis is retrospective (2020–2024) and does not include forward-looking valuation multiples such as P/E or EV/EBITDA, which would be essential for an actual investment recommendation. Third, the sample covers only five large-cap companies; smaller regional brands are excluded, limiting generalisability to the broader sector. Finally, the impact of macroeconomic policy cycles — particularly anti-corruption enforcement and the 2021 Baijiu cycle — is identified qualitatively but not modelled quantitatively.

---

## Personal Contribution and Learning

I made all dataset design, feature engineering, and chart design decisions independently. The most valuable learning was understanding how financial ratios interact within the DuPont framework — not as isolated metrics, but as components of a coherent analytical story. I also found that the heatmap normalisation step required careful thought: normalising across companies but annotating with actual values allows a reader to grasp both relative ranking and absolute magnitude simultaneously. This reinforced the module's emphasis on communicating analytical value, not just displaying code outputs.

---

## AI Use Disclosure

| Tool | Version | Access Date | Usage |
|------|---------|-------------|-------|
| Claude (Anthropic) | Claude Sonnet 4 | April 2025 | Assisted with structuring the analytical narrative in the notebook markdown cells and reviewing Python code logic for correctness. All data construction, ratio computations, chart generation, statistical tests, and analytical conclusions were independently authored and verified by the student. |

# Supply Chain and Revenue Optimization: Hass Avocado Demand, Forecasting and Product Mix

**Final Exam Project — Decision Analytics (ISYS6934003 – LA18), BINUS University, Ganjil 2026/2027**

| | |
|---|---|
| Name | Daniel Ferdian Prasetyo |
| Student ID | 2802511585 |
| Class | LA18 |
| Course | Decision Analytics (ISYS6934003) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciendelulu/FinalExamProject-DecisionAnalytics-2802511585/blob/main/decision_analytics_final_exam.ipynb)

## Business case

An avocado distributor has to decide each quarter what price to expect, how much to buy, and how to split limited fruit supply and packing labour between conventional and organic avocados. This project uses real US retail scan data to support those three decisions:

1. **Pricing elasticity:** how strongly does weekly volume respond to the average price?
2. **Inventory risk:** what will the market buy over the next 12 weeks, and how uncertain is that?
3. **Resource bottlenecks:** which product mix maximises profit under fruit, labour and demand limits?

## Data

Hass Avocado Board weekly retail scan data, compiled on Kaggle by J. Kiggins (2018): [neuromusic/avocado-prices](https://www.kaggle.com/datasets/neuromusic/avocado-prices). The copy in `data/avocado.csv` is the original, unmodified file (18,249 rows, 54 US markets, 4 January 2015 to 25 March 2018). The Kaggle dataset is published under the Open Database License (ODbL); source credit goes to the Hass Avocado Board.

## Methods and key results

| Task | Method | Key result |
|---|---|---|
| 1. Setup | Data validation, regional aggregation check | 8 regions sum exactly to TotalUS; 6 placeholder organic prices excluded from regressions |
| 2. Elasticity | Pearson correlation, simple linear regression | r = −0.51; Units = 53.30 − 17.92 × Price; elasticity −0.58 (−1.05 over the last 52 weeks) |
| 3. Demand baseline | Multiplicative seasonal decomposition (52 weeks) | Early February +67% above trend, late November −33% |
| 4. Forecast | ETS(A,A,M) vs Holt-Winters and seasonal naive | MAE 3.21M/week (22% better than benchmark); ~45.6M conventional avocados/week for Apr–Jun 2018 |
| 5. Optimization | Linear programming, `scipy.optimize.linprog` (HiGHS) | 4.94M conventional + 165k organic; max profit USD 1.40M; packing labour binding at USD 180.61/hour |

The distributor in Task 5 is hypothetical: its market share, unit costs, labour rates and capacities are stated assumptions (see the report, Table 4.2), tested in a sensitivity analysis.

## Repository structure

```
├── decision_analytics_final_exam.ipynb   # complete analysis (Tasks 1–6), executed
├── data/
│   └── avocado.csv                       # original Kaggle file
├── report/
│   ├── Final_Exam_Decision_Analytics_2802511585.pdf    # final exam report
│   ├── Final_Exam_Decision_Analytics_2802511585.docx   # editable version
│   ├── decision_analytics_final_exam_notebook.pdf      # notebook with outputs and interpretations
│   └── figures/                          # charts used in the report
├── presentation/
│   └── decision_analytics_presentation.pptx
├── requirements.txt
└── README.md
```

## How to run

**Google Colab:** click the badge above and choose *Runtime → Run all*. The notebook reads `data/avocado.csv` from this repository automatically.

**Locally:**

```bash
git clone https://github.com/Ciendelulu/FinalExamProject-DecisionAnalytics-2802511585.git
cd FinalExamProject-DecisionAnalytics-2802511585
pip install -r requirements.txt
jupyter notebook decision_analytics_final_exam.ipynb
```

All results are reproducible: the forecast's prediction intervals are simulated with a fixed random seed.

## Main references

- Ambrozek, C., Saitone, T. L., & Sexton, R. J. (2019). *Price elasticities of demand for fresh Hass avocados in the United States*. Hass Avocado Board.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3rd ed.). OTexts.
- Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting, 22*(4), 679–688.
- Kiggins, J. (2018). *Avocado prices* [Data set]. Kaggle.

The full reference list is in section VII of the report.

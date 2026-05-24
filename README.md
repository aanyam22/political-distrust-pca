# Political Distrust PCA — Dimensionality Reduction of American Voter Sentiment

**Course:** MSDS 411 — Unsupervised Learning Methods  
**Author:** Adwoa Nyame  
**Date:** April 2026

---

## Overview

This project examines whether political distrust among American voters represents a single unified sentiment or fractures into distinct dimensions. Working on behalf of a simulated engagement with Common Cause — a nonpartisan advocacy group litigating to protect mail-in ballot access — principal components analysis (PCA) is applied to six survey items from the Pew Research Center's March 2019 political survey.

Three components were retained, collectively explaining **69% of total variance**, revealing that political distrust is multidimensional:

| Component | Interpretation | Variance Explained |
|-----------|---------------|-------------------|
| PC1 | General Political Dissatisfaction | 34% |
| PC2 | Systemic vs. Leadership Distrust | 19% |
| PC3 | Personal Representation Distrust | 16% |

The finding that these dimensions operate independently has direct implications for political messaging: a single broad campaign is unlikely to resonate equally across all voter distrust profiles.

---

## Repository Structure

```
political-distrust-pca/
├── README.md                            # This file
├── .gitignore                           # Files excluded from version control
├── political_distrust_pca.Rmd           # Main R Markdown analysis file
├── data/
│   ├── Mar19public.sav                  # Pew Research raw data (SPSS format — see note)
│   └── DATA_DICTIONARY.md               # Survey variable descriptions and coding
├── output/
│   └── political_distrust_pca.pdf       # Rendered report
└── docs/
    └── ANALYSIS_NOTES.md                # Method decisions and interpretation notes
```

> **Note on data:** `Mar19public.sav` is the Pew Research Center March 2019 Political Survey. The dataset is publicly available and can be downloaded from [Pew Research Center](https://www.pewresearch.org/politics/dataset/march-2019-political-survey/). Place it in the `data/` folder before running the analysis.

---

## Data

**Source:** [Pew Research Center — March 2019 Political Survey](https://www.pewresearch.org/politics/dataset/march-2019-political-survey/)  
**Conducted:** March 20–25, 2019  
**Sample size:** 1,503 respondents (combined landline and cell phone RDD sample)  
**Format:** SPSS `.sav` file, read into R using the `foreign` package

### Survey Items Used

| Variable | Question Summary | Scale (higher = more distrust) |
|----------|-----------------|-------------------------------|
| q1 | Satisfaction with direction of the country | 1 = Satisfied → 2 = Dissatisfied |
| q2 | Approval of presidential performance | 1 = Approve → 2 = Disapprove |
| q20 | Feelings toward the federal government | 1 = Content → 3 = Angry |
| q25 | Trust in government to do the right thing | 1 = Always → 4 = Never |
| q64 | Fairness of the federal tax system | 1 = Very fair → 4 = Not fair at all |
| q71 | How well government represents the respondent | 1 = Very well → 4 = Not at all well |

`Price` is excluded from all PCA inputs and retained only for post-analysis validation. Items with no clear connection to institutional distrust (e.g., media influence, scientist involvement in politics) were excluded from the analysis.

---

## Methods

1. **Data ingestion** — SPSS `.sav` file read via `foreign::read.spss()`; opinion items subset from columns 26–98
2. **Variable selection** — six distrust-related items selected; complete-case check performed across all opinion items
3. **Ordinal recoding** — categorical factor responses recoded to numeric ordinal scales using `car::recode()`, with higher values indicating greater distrust; "Don't know/Refused" set to `NA`
4. **Missing value handling** — median imputation applied (missing rates ranged from 1.5% to 5.6% across items)
5. **Standardization** — all variables scaled to mean = 0, SD = 1 using `scale()`
6. **EDA** — response frequency bar charts, diverging bar chart of high vs. low distrust, correlation heatmap
7. **PCA** — `prcomp()` applied to standardized data; number of components selected via scree plot and Kaiser rule (eigenvalue > 1); three components retained
8. **Interpretation** — loading heatmap and biplots (PC1 vs PC2, PC1 vs PC3, PC2 vs PC3) used to label each component

---

## Key Findings

- **PC1 (34% variance):** All six variables load negatively — this captures broad, undifferentiated negative sentiment toward government across presidential approval, national direction, and fairness of elected officials
- **PC2 (19% variance):** q25 and q20 load negatively (systemic frustration with democratic processes) while q2 and q71 load positively — this dimension separates voters who distrust the *system* from those dissatisfied only with *current leadership*
- **PC3 (16% variance):** Dominated almost entirely by q71 (loading = 0.87) — personal representation distrust operates as a standalone dimension, independent of broader political grievances
- The Kaiser rule technically suggested two components (PC3 eigenvalue = 0.94), but the scree plot elbow at PC3/PC4 and the meaningful variance gain from 53% to 69% justified retaining three

---

## How to Run

### Prerequisites

Install R (≥ 4.0) and the following packages:

```r
install.packages(c("foreign", "ggplot2", "GGally", "corrplot",
                   "reshape2", "car", "dplyr", "patchwork"))
```

### Steps

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/political-distrust-pca.git
   cd political-distrust-pca
   ```

2. Download `Mar19public.sav` from the Pew Research Center and place it in the `data/` folder.

3. Open `political_distrust_pca.Rmd` in RStudio.

4. Click **Knit** or run in the console:
   ```r
   rmarkdown::render("political_distrust_pca.Rmd")
   ```

---

## Limitations

- The survey reflects a single political moment — early in the third year of the Trump administration (March 2019). The component structure of distrust may differ under different partisan conditions or political events
- PCA was chosen over factor analysis because the goal was variance reduction and feature engineering, not latent construct modeling; results should not be interpreted as confirmatory factor analysis
- Median imputation was used for missing values (up to 5.6% per item), which preserves the ordinal distribution but does not account for potential systematic non-response bias
- The six items, while substantively grounded, represent a selective slice of political distrust and do not capture all dimensions that might emerge from a broader item set

---

## References

- Freeder, S., and E. Shino. 2024. "Access or Experience? Determinants of Distrust in US Elections." *American Politics Research* 52(2): 97–111.
- Izenman, A. J. 2008. *Modern Multivariate Statistical Techniques*. New York: Springer.
- Jones, D. R. 2021. "Institutional Context and Accountability for Political Distrust." *Political Research Quarterly* 74(4): 1097–1110.
- Kabacoff, R. I. 2015. *R in Action*. 2nd ed. Shelter Island, NY: Manning.
- Manento, C., and P. F. Testa. 2022. "In Party We Trust?" *Political Behavior* 44(4): 1633–1656.
- Peterson, G., and J. M. Wrighton. 1998. "Expressions of Distrust: Third-Party Voting and Cynicism in Government." *Political Behavior* 20(1): 17–34.
- Pew Research Center. 2019. *March 2019 Political Survey*. Washington, DC.

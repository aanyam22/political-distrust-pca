# Analysis Notes

Method decisions, interpretation notes, and reproducibility details for the Political Distrust PCA project.

---

## Variable Selection Rationale

Six items were selected from the Pew March 2019 survey's 73 opinion variables (columns 26–98). Selection criteria:

1. **Direct institutional distrust content** — items had to speak clearly to how respondents feel about government, not adjacent topics like media trust or scientific authority
2. **Ordinal structure** — items needed a clear ordering from trust to distrust to support ordinal recoding
3. **Coverage across distrust dimensions** — items were chosen to span presidential, systemic, democratic, and personal representation distrust rather than clustering around one facet

Items explicitly excluded: q19 (media influence on politics), items on scientist involvement in policy, items on personal financial situation. These were dropped because they do not cleanly reflect institutional distrust and would dilute the PCA structure.

---

## Recoding Decisions

All items were recoded so that **higher numeric values = more distrust/dissatisfaction**. This ensures a consistent directional interpretation of loadings: negative loadings on a component mean lower scores (more trust) pull in that direction.

| Variable | Original Labels | Recoded Scale |
|----------|----------------|---------------|
| q1 | Satisfied / Dissatisfied | 1 / 2 |
| q2 | Approve / Disapprove | 1 / 2 |
| q20 | Content / Frustrated / Angry | 1 / 2 / 3 |
| q25 | Always / Most / Some / Never | 1 / 2 / 3 / 4 |
| q64 | Very fair → Not fair at all | 1 / 2 / 3 / 4 |
| q71 | Very well → Not at all well | 1 / 2 / 3 / 4 |

"Don't know/Refused" responses were set to `NA` before imputation in all cases.

---

## Missing Value Handling

Median imputation was chosen over listwise deletion or mean imputation because:
- Ordinal variables have discrete distributions; the mean is not a valid response category
- Missingness rates were low (1.5% to 5.6%) — listwise deletion would remove ~200 respondents unnecessarily
- The median is robust to the skewed distributions observed in q1, q2, and q25

Post-imputation, all six variables have zero missing values. See Appendix B of the written report for the full missing value summary by variable.

---

## PCA Component Retention Decision

| Component | Eigenvalue | Variance | Cumulative | Retained? |
|-----------|-----------|----------|------------|-----------|
| PC1 | 2.059 | 34.3% | 34.3% | ✅ |
| PC2 | 1.153 | 19.2% | 53.5% | ✅ |
| PC3 | 0.943 | 15.7% | 69.3% | ✅ (marginal) |
| PC4 | 0.712 | 11.9% | 81.1% | ❌ |

**Why PC3 was retained despite falling below Kaiser threshold (eigenvalue = 1):**
- PC3 eigenvalue of 0.943 is marginally below 1 — not a meaningful drop
- Scree plot shows a clear elbow at the PC3-to-PC4 transition; the curve flattens noticeably after PC3
- Retaining PC3 increases cumulative variance from 53% to 69% — a 16-point gain that is substantively meaningful for survey opinion data, which rarely produces clean Kaiser cutoffs due to response noise
- PC3 has a substantive interpretation: it is dominated by q71 (loading = 0.87) and captures personal representation distrust as a standalone dimension

**Why not retain PC4:**
- Eigenvalue of 0.712 is clearly below threshold
- Cumulative variance gain from PC4 is only ~12 percentage points
- PC4 does not have a clean interpretable loading structure

---

## Biplot Interpretation Notes

Three biplots were produced (PC1 vs PC2, PC1 vs PC3, PC2 vs PC3). Key observations:

**PC1 vs PC2:** q1, q2, and q64 cluster tightly pointing left along PC1 — general dissatisfaction group. q20 and q25 point downward along PC2 — systemic frustration. q71 points upward and slightly right, already showing separation.

**PC1 vs PC3:** The cleanest visual for PC3. q71 stands completely alone as a lone upward arrow. q25 and q20 cluster together upper-left. q1, q2, q64 cluster lower-left. Three distinct arrow groups confirm three dimensions.

**PC2 vs PC3:** q71 points strongly upper-right (personal representation isolated). q20 and q25 point upper-left (systemic distrust). q2, q1, q64 point right along PC2 (leadership/approval distrust).

---

## Notes on the Pew Data File

- The `.sav` file is read using `foreign::read.spss()` with `use.value.labels = TRUE` and `to.data.frame = TRUE`
- Opinion items occupy columns 26–98 of the full dataset
- The complete-case check across all 73 opinion items finds that **no item has complete data** across all 1,503 respondents — the analysis therefore proceeds on the six selected items with median imputation rather than requiring complete cases across the full opinion battery
- `WEIGHT` is the appropriate weight variable for combined landline + cell phone analysis per Pew methodology; this analysis does not apply survey weights as the goal is dimensionality reduction rather than nationally representative point estimates

---

## Seed

No random seed is required for PCA (`prcomp` is deterministic). The sign of PCA loadings is arbitrary; what matters is the relative direction of loadings within each component.

# Data Dictionary — Pew Research Center March 2019 Political Survey

**Source:** [Pew Research Center — March 2019 Political Survey](https://www.pewresearch.org/politics/dataset/march-2019-political-survey/)  
**File:** `Mar19public.sav` (SPSS format)  
**Conducted:** March 20–25, 2019  
**N:** 1,503 (combined landline and cell phone RDD sample)

---

## Survey Items Used in This Analysis

| Variable | Full Question | Response Options | Recoded Scale |
|----------|--------------|-----------------|---------------|
| q1 | All in all, are you satisfied or dissatisfied with the way things are going in this country today? | Satisfied / Dissatisfied / Don't know/Refused | 1 = Satisfied, 2 = Dissatisfied |
| q2 | Do you approve or disapprove of the way Donald Trump is handling his job as President? | Approve / Disapprove / Don't know/Refused | 1 = Approve, 2 = Disapprove |
| q20 | Some people say they are basically content with the federal government, others say they are frustrated, and others say they are angry. Which of these best describes how you feel? | Basically content / Frustrated / Angry / Don't know/Refused | 1 = Content, 2 = Frustrated, 3 = Angry |
| q25 | How much of the time do you think you can trust the government in Washington to do what is right? | Just about always / Most of the time / Only some of the time / Never (VOL.) / Don't know/Refused | 1 = Always, 2 = Most, 3 = Some, 4 = Never |
| q64 | Thinking about the tax system — how fair do you think our present federal tax system is overall? | Very fair / Moderately fair / Not too fair / Not fair at all / Don't know/Refused | 1 = Very fair, 4 = Not fair at all |
| q71 | How well do you feel the government represents you and people like you? | Very well / Somewhat well / Not too well / Not at all well / Don't know/Refused | 1 = Very well, 4 = Not at all well |

In all cases, **higher values = greater distrust or dissatisfaction**. "Don't know/Refused" responses were treated as missing (`NA`) and replaced via median imputation prior to analysis.

---

## Weight Variables

| Variable | Description |
|----------|-------------|
| WEIGHT | Weight for the combined landline + cell phone sample. Use for all standard Pew analyses. |
| CELLWEIGHT | Weight for the cell RDD sample only. Landline interviews excluded when this weight is used. |

This analysis does not apply survey weights; PCA is used for dimensionality reduction rather than nationally representative inference.

---

## Geographic Variables

Beginning Fall 2008, Pew uses self-reported zip code as the basis for geographic variables (region, state, county). Variables prefixed with `s` (e.g., `sstate`) reflect original sample geographic information and are retained for archival purposes only.

Telephone numbers, county of residence, and zip codes have been removed from the public data file to protect respondent privacy.

---

## Survey Releases from This Data

- March 28, 2019: "Majority says Trump has done 'too little' to distance himself from white nationalists"
- April 2, 2019: "Large Majorities in Both Parties Say NATO Is Good for the U.S."
- April 4, 2019: "Growing Partisan Divide Over Fairness of the Nation's Tax System"

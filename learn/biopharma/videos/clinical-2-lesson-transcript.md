# From SDTM to the primary efficacy table: lesson video transcript

## Question (00:00)

Study CDISCPILOT01 tested xanomeline, given through the skin, in people with mild to moderate Alzheimer's disease.
A low dose and a high dose were compared with placebo.
The question: does the change in ADAS-Cog (11), from baseline to Week 24, show a dose response?
The answer feeds one decision: whether the evidence supports a marketing application.

## Data (00:24)

The data is CDISC's public pilot submission: SDTM, the data as collected, and ADaM, the analysis datasets.
In the analysis file, one row is one subject, one parameter and one visit.
First trap: read with pandas, a dose of zero comes back as 5.397605e-79. A filter for zero finds 0 rows.
Second trap: the change column, CHG, is labelled "Baseline Value". Trust the values, not the label.

## Analysis (00:50)

Now the notebook. DM, the demographics domain, has 306 rows, including 52 screen failures.
In the low-dose arm, 84 people were assigned and 81 are in the efficacy population. That 81 is the table's n.
QS holds the scores as collected. Subject 01-701-1211, on low dose, has only two: baseline and Week 8.
Yet the analysis file has a Week 24 value: 62, carried forward. Its DTYPE says LOCF.
The notebook checks the trace: all 799 observed analysis values equal the collected value.
It keeps the Week 24 efficacy set. In the low-dose arm, 32 of 81 values are carried forward.
For low dose, the mean went from 24.4 at baseline to 26.4 at Week 24: a mean change of 2.0 points.
The model is the one in the table's footnotes: analysis of covariance, adjusted for baseline and site group.
Low dose minus placebo: a difference of -0.47 points, standard error 0.82, p 0.569.
Each low-dose value matches the study report. Across the lab, 31 of 31 published values match.

## Answer (02:09)

The answer for the low-dose arm: 81 people, whose score rose by 2.0 points on average.
Adjusted for baseline and site, that is 0.47 points below placebo. With p 0.569, far above the usual 0.05, there is no clear difference.
And 32 of the 81 values, about 40 percent, were carried forward, not measured at Week 24.

## Big picture (02:35)

Where does this sit? Twelve steps span target choice to patient use.
This lab is step nine: confirm at scale, Phase 3.
Upstream is step eight: Phase 2 dose-finding.
Downstream is step ten: submission and regulatory review.

## Your turn (02:49)

Your turn. Download the notebook, run it, and rebuild the table for all three arms.
Then enter your values on the module page.

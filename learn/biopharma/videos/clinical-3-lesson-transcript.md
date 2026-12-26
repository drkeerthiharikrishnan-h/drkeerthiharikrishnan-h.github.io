# Reading a registry record against its paper: lesson video transcript

## Question (00:00)

This is remdesivir, the drug tested in the ACTT-1 trial.
The trial is registered on ClinicalTrials.gov. Its final report is in the New England Journal of Medicine.
The question: does the registry record carry the same primary outcome and the same counts as the paper?
The answer feeds one decision: whether the evidence supports a marketing application.

## Data (00:23)

The data is one JSON record from the ClinicalTrials.gov API: summary tables, no patient data.
A protocol section says what was planned, in 12 modules. A results section says what was found, in 5.
The registry processed these data on 30 November 2026. The record was last updated in 2022.
The first thing a careful reader notices: the registry lists Placebo first. The paper's Table 2 lists Remdesivir first.
And the same arm gets a new id in every module.

## Analysis (00:56)

Now the notebook, for the Placebo arm. A helper finds each group by its title, not its position.
Four of the 43 outcome measures are marked primary, so the notebook filters on the type and the exact title.
The median time to recovery is stored as text. For Placebo: 15 days, 95% interval 13 to 18.
The comparison sits in its own analysis. The registry calls it Cox Proportional Hazard; the paper, the rate ratio for recovery.
Next, the denominators. Deaths are counted over everyone randomised: 77 of 521.
Serious adverse events are counted over the people treated: 163 of 516.
One quantity is posted twice. The outcome measure says 32%. The counts give 31.6%. Trust the counts.
Then the check against the paper: all 10 Placebo values match, and 25 of 25 across the lab.

## Answer (01:55)

So, the answer for the Placebo arm.
Registry and paper agree: 521 randomised, and a median of 15 days to recovery.
77 deaths by day 29. 163 people with a serious adverse event, out of 516 treated.
They match only with the right group, the right measure and the right denominator.
And the record is not the whole paper: no count of recoveries, no results by baseline score.

## Big picture (02:23)

Where does this sit? Twelve steps span target choice to patient use.
This lab is step nine: confirm at scale, Phase 3.
Upstream is step eight: does it work, and at which dose. Phase 2.
Downstream is step ten: submission and regulatory review.
The check shows whether the public record carries the same evidence that a marketing application rests on.

## Your turn (02:44)

Your turn. Run the notebook. It downloads the record itself.
Then read the Remdesivir arm and the analysis, and enter three values on the module page.

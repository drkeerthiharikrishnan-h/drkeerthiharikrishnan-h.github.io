# PK analysis of oral theophylline: lesson video transcript

## Question (00:00)

Twelve people each took one oral dose of theophylline.
Blood was drawn eleven times over about a day.
The question: how much drug did each body see, and for how long?
Peak concentration and total exposure are the first numbers read from a dosing study.
They feed the dose range carried forward into Phase 2.

## Data (00:19)

The data is R's built-in theophylline dataset: 132 rows, twelve subjects, eleven samples each.
Each row is one blood sample: hours since the dose, and the concentration in serum, in milligrams per litre.
Subject 1's first sample, at time zero, already reads 0.74.
Subjects 7 and 10 also start above zero. Nothing is dropped or corrected.

## Analysis (00:44)

Now the analysis, run in the notebook. Plot concentration against time for subject 1.
The drug is absorbed, reaches a peak, and is then cleared.
Cmax is the highest concentration observed, and Tmax is when it was observed.
Both are read straight from the data: 10.5 milligrams per litre, at 1.12 hours.
Total exposure is the area under the curve. The notebook adds one slice per pair of samples.
A straight-line trapezoid while concentration rises, and a log trapezoid while it falls.
Slice by slice, the area up to the last sample comes to 147.2 hour milligrams per litre.
On a log scale, the tail lies close to a straight line. The notebook keeps the last three points.
Their slope gives a rate constant of 0.0485 per hour, and a half-life of 14.3 hours for this subject.
Sampling stopped at 24.37 hours, but drug remained.
The area beyond is the last concentration, 3.28, divided by the rate constant. That adds 67.7, for a total to infinity of 214.9.
Each value for subject 1 lands inside the rounding of the published table. Across the whole lab, 26 of 26 published values match.

## Answer (02:03)

So, the answer for subject 1.
The drug peaked at 10.5 milligrams per litre, 1.12 hours after the dose.
After that, the level fell by half about every 14.3 hours.
Total exposure was 147.2 up to the last sample, and 214.9 once the tail is added.
About 31 percent comes from the fitted tail, so the estimate rests heavily on that fit.

## Big picture (02:29)

Where does this sit? The site maps twelve steps from target choice to patient use.
This lab is step seven: first in people, Phase 1.
Upstream is step six: make it. Process, tests and supply.
Downstream is step eight: does it work, and at which dose. Phase 2.
These exposure numbers guide dose-range selection next.

## Your turn (02:48)

Your turn. Download the notebook and data, and run all twelve subjects.
Then enter your summary values on the module page.

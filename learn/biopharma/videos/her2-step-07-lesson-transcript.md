# Phase 1 PK (synthetic): lesson video transcript

## Question (00:00)

Step seven asks what happens when a drug first enters people: how high does blood exposure climb, and how quickly does it clear?
Individual patient PK tables for commercial HER2 drugs are confidential, so we anchor real FDA Section twelve point three labels and trial NCT04294628 onto clearly labelled synthetic curves.
The contrast explains why dosing schedules span daily tablets, three-week infusions, and one-time cell therapies.

## Data (00:30)

Live openFDA data confirms Tykerb's oral absorption and effective half-life text, while Enhertu's label separates intact ADC exposure from cleaved free DXd.
Our synthetic table samples concentrations over hours for small molecules and weeks for antibodies.

## Analysis (00:49)

Taking natural logs of the synthetic tail lets numpy fit terminal clearance rate slopes cleanly.
Because IgG antibodies recycle via FcRn receptors, trastuzumab decays on a multi-week timescale compared with rapid hepatic metabolism for lapatinib.

## Answer (01:08)

Phase one dose selection follows PK directly: daily oral pills, every-three-week infusions, and in-vivo proliferation measured by qPCR for CAR-T.

## Big picture (01:19)

This mirrors Step 7's non-compartmental workflow you saw in the clinical course, now spanning four modalities.
Those exposure targets set the dose tested for efficacy in Step 8.

## Your turn (01:31)

Run the Step 7 notebook to compute the log-linear PK metrics yourself.
Submit the synthetic small-molecule Tmax, small-molecule half-life, and antibody half-life on Module 7.

# Phase 3 survival (synthetic): lesson video transcript

## Question (00:00)

Step nine tests large confirmatory Phase 3 survival trials.
Patient-level follow-up tables are closed, so we inspect live Phase 3 postings from CLEOPATRA and DESTINY-Breast03 alongside synthetic Kaplan-Meier curves.
First, we uncover a common clinical parser crash: why an upper survival arm reads the text string N A.

## Data (00:22)

We download posted results for CLEOPATRA, testing dual antibodies, and DESTINY-Breast03, comparing two ADCs head-to-head.
In DESTINY-Breast03, the control arm prints six point eight months, while the experimental T-DXd arm prints N A because fewer than half of patients had progressed.

## Analysis (00:41)

A parser that blindly casts every registry value to float will fail on DESTINY-Breast03.
Next, our product-limit estimator draws synthetic survival curves so you can trace how medians cross the zero-point-five horizontal line.

## Answer (00:56)

In time-to-event trials, missing medians are often good news. Robust code preserves censoring flags while confirming Phase 3 benefit before regulatory filing.

## Big picture (01:07)

Step 9 completes clinical efficacy proof.
Those pivotal Phase 3 files assemble directly into NDA and BLA marketing submissions at Step 10.

## Your turn (01:17)

Run the Step 9 notebook to print CLEOPATRA's exact posted progression-free survival medians.
Enter both experimental and control medians on Module 9.

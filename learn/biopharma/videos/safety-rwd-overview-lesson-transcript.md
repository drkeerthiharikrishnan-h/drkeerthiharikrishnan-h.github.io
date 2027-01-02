# Post-market safety & real-world data: lesson video transcript

## Question (00:00)

Once a medicine reaches patients, safety and effectiveness monitoring moves from tidy clinical trials into messy observational databases and adverse-event feeds.
This course walks through four real-world data labs: OHDSI Eunomia, MIMIC-IV in OMOP, NHANES national surveys, and FDA FAERS reporting odds ratios.
Every module exposes a counting rule that routinely trips up analytics teams.

## Data (00:27)

We start on synthetic Eunomia OMOP tables and the one-hundred-patient MIMIC-IV EHR demo before moving to NHANES exam weights and live openFDA JSON records.
Two facts are crucial: Eunomia is purely synthetic teaching data, and openFDA FAERS returns only the latest version of each safety report.

## Analysis (00:49)

You write SQL across drug-exposure and condition-occurrence tables, incorporate complex survey weights, and construct a two-by-two reporting odds ratio.
Keep openFDA date fields straight: receivedate records when FDA first saw the report, whereas receiptdate tracks the latest follow-up.

## Answer (01:08)

Understanding synthetic testbeds, survey design weights, and live FAERS deduplication explains why public safety queries diverge from frozen literature.
Data engineers and safety analysts gain reusable SQL and statistical sanity checks.

## Big picture (01:25)

This course anchors Step 12 of the biopharma funnel: post-market safety monitoring and real-world evidence.
Clean pharmacovigilance signals close the loop back to regulatory labels and next-generation target selection.

## Your turn (01:39)

Open Module 1 to query OMOP SQL counts, then audit the live FAERS reporting odds ratio capstone.

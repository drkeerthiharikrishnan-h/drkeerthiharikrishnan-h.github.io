# Phase 2 efficacy (synthetic): lesson video transcript

## Question (00:00)

Step eight tests early clinical efficacy in patients.
While many trials randomise against standard care, high unmet-need cancers sometimes allow single-arm Phase two studies for accelerated approval.
We read three live ClinicalTrials.gov records across ADC, CAR-T, and small-molecule programmes plus a synthetic waterfall table.

## Data (00:22)

DESTINY-Breast oh one tested T-DXd without a control arm; ELIANA tested tisagenlecleucel CAR-T without a control arm.
By contrast, HER2CLIMB randomised patients between tucatinib plus backbone therapy versus placebo.
Individual tumour shrinkage tables are confidential, so our notebook creates synthetic cohorts scaled to the registry outcomes.

## Analysis (00:46)

In the registry JSON, check unit of measure carefully: one study posts raw responder counts, while another posts percentages directly.
Blindly averaging across unit types breaks meta-analyses immediately.

## Answer (01:00)

Strong single-arm tumour shrinkage lets ADCs and CAR-T reach patients fast when prior therapies fail, while confirmatory trials still settle overall survival.

## Big picture (01:12)

Phase 2 efficacy in Step 8 triggers confirmatory Phase 3 survival trials at Step 9.
Notice how DESTINY-Breast oh one later had to prove survival head-to-head in Phase 3.

## Your turn (01:24)

Execute the Step 8 notebook to extract DESTINY-Breast01 responders and both synthetic ORR values.
Submit all three figures on Module 8.

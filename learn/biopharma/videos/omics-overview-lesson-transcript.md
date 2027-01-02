# Target & translational omics data: lesson video transcript

## Question (00:00)

Re-running a landmark genomics, transcriptomics, or proteomics paper on today's public portals rarely matches every printed number.
This course walks through five multi-omic labs: TCGA AML, breast cancer PAM50 subtypes, airway RNA-seq, liver macrophages, and TMT proteomics spikes.
You see exactly when differences reflect pipeline choices versus missing patients or portal updates.

## Data (00:27)

All datasets come directly from open archives: cBioPortal TCGA cohorts, bulk airway counts, the MacParland liver single-cell atlas, and a four-protein Erwinia TMT spike-in.
Even the cohort case list holds surprises: only 196 of 200 sequenced AML patients appear in the MAF mutation table.

## Analysis (00:51)

You compute somatic mutation percentages across true denominators, derive CPM log2 fold changes, check single-cell MARCO markers, and measure TMT reporter attenuation.
Notice three practical lessons: portal snapshots drift slightly across AML genes, simple group ratios match gene direction rather than exact paired DESeq2 numbers, and TMT reference channels must be picked per protein.

## Answer (01:19)

By pinning denominators, checking model pairing, and accounting for TMT compression, biomarker teams turn noisy discrepancies into reproducible audits.
Data scientists run these checks in code, while translational leads learn why portal snapshots evolve.

## Big picture (01:36)

This course anchors Steps 1 and 4 of the biopharma funnel: early target discovery and translational patient stratification.
Those biomarker cutoffs guide clinical trial enrolment and companion diagnostic design downstream.

## Your turn (01:51)

Open Module 1 to audit TCGA AML prevalence, then tackle the three-gene reproducibility capstone.

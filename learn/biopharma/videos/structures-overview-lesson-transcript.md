# Structures, assays & QSAR models: lesson video transcript

## Question (00:00)

Structure predictions, screening curves, and QSAR scores look authoritative on a slide until you check the raw files.
This course runs five Python labs across PDB 1HSG, AlphaFold EGFR, PubChem AID 743085, and MoleculeNet ESOL and Lipophilicity.
Every step teaches how to audit the underlying coordinates, fits, and dataset splits yourself.

## Data (00:26)

All five modules execute directly on open scientific repositories: RCSB PDB, AlphaFold DB, PubChem BioAssay, and MoleculeNet.
Notice an important schema trap right away: the raw qHTS concentration table sits in AID 743085, whereas AID 743122 only holds a summary record.

## Analysis (00:52)

You inspect unit-cell symmetry and Matthews volume, stratify pLDDT confidence bands, refit four-parameter Hill curves on complete class 1.1 responses, and run XGBoost ECFP4 baselines.
Three classic pitfalls show up repeatedly: mixing up biological dimers with asymmetric units, poorly constrained AC50 slopes, and random-split analogue leakage.

## Answer (01:18)

By checking raw coordinates, raw dose-response points, and tree baselines side by side, teams avoid building campaigns on misleading summary scores.
The labs serve computational scientists daily while giving programme and delivery leads clear audit questions.

## Big picture (01:35)

In the twelve-step biopharma funnel, this course powers steps two, three, and four: structure triage, hit identification, and lead optimisation.
Reliable structural models, verified potencies, and trustworthy ADME predictions feed candidate nomination downstream.

## Your turn (01:53)

Open Module 1 to run the crystal solvent calculation, then progress to the PubChem capstone refit.

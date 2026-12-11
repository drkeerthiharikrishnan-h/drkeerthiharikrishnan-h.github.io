# Evaluating AI on life-science data: lesson video transcript

## Question (00:00)

Before adopting a new language model or graph neural network in drug discovery, teams need to audit the benchmarks behind the claim.
This course evaluates four pillars: curator-annotated BioRED counts, MoleculeNet QSAR baselines, grounded retrieval over FDA approvals, and GxP change control.
Every module replaces vendor hype with testable dataset audits.

## Data (00:24)

Module 1 runs Python checks directly on the BioRED corpus, while Modules 2 through 4 judge outputs across MoleculeNet ESOL, Lipophilicity, openFDA, and CDISC pilot datasets.
All governance checkpoints ground in FDA's 2025 AI credibility guidance and FDA-EMA 2026 Good AI Practice principles.

## Analysis (00:50)

You inspect train, development, and test corpus splits, compare tree baselines across chemical datasets, check retrieved regulatory filters, and trace schema drift.
Three failure patterns recur: miscounting entity relations, judging accuracy on leaky random chemical splits, and letting generative answers bypass pinned source fields.

## Answer (01:11)

Auditing raw counts, classical baselines, and live data drift separates durable AI systems from fragile demos.
Both technical leads and commercial buyers get concrete criteria to grade AI tools.

## Big picture (01:24)

Evaluation gates span discovery NLP at Step 1, lead QSAR at Step 4, and regulated clinical and filing data at Steps 9 and 10.
That end-to-end rigour keeps production pipelines reproducible as APIs update.

## Your turn (01:40)

Open Module 1 to audit BioRED directly in Python, then complete the test-set capstone.

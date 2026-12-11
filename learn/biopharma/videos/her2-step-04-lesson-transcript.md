# TCGA ERBB2 enrichment: lesson video transcript

## Question (00:00)

Step four translates lab candidates to human biology by measuring which patients carry the target alteration.
Not every breast tumour amplifies ERBB2, so enrolling everyone dilutes clinical signal.
We count high-level ERBB2 amplification across one thousand and seventy TCGA breast tumours.

## Data (00:19)

We query three cBioPortal endpoints for TCGA PanCancer Atlas breast cancer.
Notice the trap: the discrete copy-number endpoint returns only altered rows and silently drops every neutral sample.
Without fetching the separate one-thousand-seventy sample list as denominator, prevalence falsely calculates as one hundred percent.

## Analysis (00:41)

Merging amplified calls onto clinical patient IDs reveals fifty-five cases inside the canonical HER2 subtype, plus thirty-one in Luminal A and twenty-four in Luminal B.
DNA amplification cuts across transcriptional classes.

## Answer (00:57)

Antibodies and small molecules require true HER2 overexpression.
Yet ADC bystander killing allowed T-DXd to extend into HER2-low patients who would never respond to trastuzumab alone.

## Big picture (01:11)

Translational genomics at Step 4 defines patient selection criteria.
Next in Step 5, nonclinical safety sets the first safe human starting dose.

## Your turn (01:21)

Run the notebook to count every GISTIC plus-two sample against the full denominator.
Enter the exact amplified count and percentage on Module 4.

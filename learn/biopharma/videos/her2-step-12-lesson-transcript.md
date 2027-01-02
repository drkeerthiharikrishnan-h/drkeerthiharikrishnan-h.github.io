# FAERS safety ROR & EHR: lesson video transcript

## Question (00:00)

Step twelve closes the twelve-step journey with real-world safety surveillance.
Once medicines enter routine hospital care, spontaneous adverse event databases reveal how each modality behaves across tens of thousands of patients.
We compute live two-by-two reporting odds ratios across all four drug classes.

## Data (00:20)

We query thirteen live endpoints from openFDA FAERS, alongside an explicitly synthetic treatment-sequencing table showing how clinicians stack antibody, ADC, and small-molecule lines.
Two parser traps catch analysts constantly: MedDRA reaction terms use British spelling such as Diarrhoea, and CBER cell therapies search under medicinalproduct.

## Analysis (00:44)

In Python, building the two-by-two contingency table returns signature disproportionality signals with ninety-five percent confidence intervals.
Trastuzumab scores forty point three for ejection fraction drops; T-DXd scores forty-nine point seven for interstitial lung disease; lapatinib eleven point eight for diarrhoea; and tisagenlecleucel over five hundred fifty for cytokine release syndrome.

## Answer (01:11)

Remember: a FAERS reporting odds ratio reflects disproportionality, never true patient incidence.
Yet every bar maps cleanly back to mechanism, from myocardial HER2 dependence to T-cell cytokine activation.

## Big picture (01:25)

With Step 12, real-world safety completes the full end-to-end biopharma cycle and feeds back into next-generation targets and biomarkers.

## Your turn (01:35)

Run the Step 12 notebook live to read today's exact raw report counts for trastuzumab cardiotoxicity and T-DXd interstitial lung disease.
Submit both counts on Module 12 before moving to the independent HER2 capstone.

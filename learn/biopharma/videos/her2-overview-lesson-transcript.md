# One target, four modalities: lesson video transcript

## Question (00:00)

Most biopharma courses swap targets at every step, hiding how modalities actually compare.
Here, you follow one anchor protein, human HER2, across all twelve steps from target selection to post-market safety.
We compare oral small molecules, an antibody, and an ADC against CD19 CAR-T where cell therapy splits sharply.

## Data (00:22)

Seven steps run directly on open APIs: UniProt, AlphaFold, PDB, PubChem, TCGA on cBioPortal, openFDA, EMA, and ClinicalTrials.gov.
For steps five through nine, patient PK, animal SEND, and commercial batch sheets are proprietary.
So we pair live FDA and trial postings with explicitly labelled synthetic training datasets calibrated to published summaries.

## Analysis (00:50)

Each lab executes verified Python code in Jupyter against exact schema checks and reproduces published metrics.
Notice how the same analytical framework reveals radically different signatures, like reporting odds ratios across post-market adverse events.

## Answer (01:07)

By locking onto one target, four truths stand out: compartment drives modality, cold chain drives manufacturing, half-life sets dosing, and biology drives toxicity.

## Big picture (01:19)

Above, small molecules, antibodies, ADCs, and CAR-T run diverging wet-lab and manufacturing workflows.
Below, one molecule ID ties together six shared data layers: registration, assays, portfolio, DMPK, CMC, and AI.

## Your turn (01:37)

Open Module 1 to examine HER2 domain architecture against CD19.
Run every notebook yourself and enter the verified outputs on each page.

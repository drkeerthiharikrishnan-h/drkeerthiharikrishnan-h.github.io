# Lead optimisation across classes: lesson video transcript

## Question (00:00)

Step three narrows hits down to an optimised clinical candidate, and here every modality follows a completely different rulebook.
Oral small molecules must dissolve in the gut and cross cell membranes, whereas antibodies and ADCs are infused straight into blood.
We compare PubChem descriptors for lapatinib, next-generation tucatinib, and T-DXd's cytotoxin scaffold exatecan.

## Data (00:24)

We fetch molecular weight, calculated XLogP, polar surface area, and hydrogen bond counts from PubChem.
Lapatinib is a first-generation dual EGFR and HER2 inhibitor; tucatinib was engineered later for cleaner selectivity and brain penetration.
Exatecan acts as a DNA topoisomerase one payload carried inside an antibody.

## Analysis (00:47)

In Python, the notebook scores each small molecule against Lipinski's Rule of Five thresholds.
Lapatinib breaks two limits, including lipophilicity above five, whereas tucatinib lowers XLogP to four point zero and passes cleanly.

## Answer (01:03)

Chemical rules are guides, not rigid bans. Lapatinib still reached approval, while tucatinib improved drug-like margins.
Meanwhile, antibodies skip logP altogether and CAR-T optimises receptor signalling inside living T cells.

## Big picture (01:19)

Step 3 selects the candidate lead.
Next in Step 4, translational teams identify which patients carry the target alteration.

## Your turn (01:28)

Run the notebook to inspect all five descriptors across all three chemical files.
Report the exact molecular weights of lapatinib and tucatinib on Module 3.

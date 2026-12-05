# Choose the target: lesson video transcript

## Question (00:00)

Before a chemist synthesises a molecule or an engineer designs an antibody, the target protein itself dictates which drug classes can physically reach it.
Human HER2 spans an extracellular surface segment from residue twenty-three to six hundred fifty-two, and an intracellular protein kinase pocket from seven hundred twenty to nine hundred eighty-seven.
By contrast, CD19 has extracellular domains but zero catalytic kinase domain, explaining why CD19 requires biologics or CAR-T rather than oral pills.

## Data (00:35)

We load canonical JSON records for ERBB2 and CD19 straight from the open UniProt REST API.
Feature annotations list signal peptides, topological segments, transmembrane helices, and enzymatic domains cleanly.
Notice how the extracellular annotation begins right after the twenty-two-residue signal peptide, not at position one.

## Analysis (00:58)

In Python, the notebook filters both feature tables for topological domains and kinase domains.
ERBB2 registers one conserved kinase domain inside the cell, whereas CD19 registers zero.
Plotted side by side, only HER2 offers both a druggable surface epitope and a deep catalytic pocket.

## Answer (01:18)

Antibodies and ADCs lock onto HER2 outside the membrane, while lapatinib and tucatinib cross into the cell to compete with ATP.
Where a target like CD19 has no intracellular pocket, small-molecule kinase screens are non-starters.

## Big picture (01:35)

This sits at Step 1 of the twelve-step funnel: choose the target.
Those validated domain boundaries pass directly downstream to Step 2, where we check three-dimensional structure confidence.

## Your turn (01:46)

Download and execute the Step 1 notebook to read ERBB2's full sequence length and exact molecular mass.
Submit both computed figures on the Module 1 page.

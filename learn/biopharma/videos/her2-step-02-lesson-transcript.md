# 3D confidence & PDB hits: lesson video transcript

## Question (00:00)

Once ERBB2 is selected, structural teams check whether predicted 3D coordinates are accurate enough before running virtual screens.
AlphaFold reports a single global score near seventy-four for HER2, which looks borderline at first glance.
We need to see whether low confidence sits inside our binding sites, or inside a flexible tail.

## Data (00:21)

We pull AlphaFold's per-residue JSON alongside two experimental crystal structures from RCSB PDB.
Structure 1N8Z captures trastuzumab bound to HER2's extracellular domain, while 3PP0 resolves the intracellular kinase pocket with an inhibitor.
Notice that crystal entries solve only separate fragments, whereas AlphaFold covers the intact receptor.

## Analysis (00:47)

Splitting AlphaFold scores by UniProt region immediately resolves the paradox.
Both binding domains score well above eighty-four pLDDT, while the disordered C-terminal tail drops to thirty-five point five.

## Answer (01:02)

Whole-chain averages hide local quality. Ordered drug pockets support hit discovery, while high-resolution crystals lock in exact side-chain geometry.

## Big picture (01:12)

In Step 2, hit identification validates the physical 3D template.
Those bound coordinates feed Step 3, where chemists and engineers optimise candidate molecules.

## Your turn (01:23)

Run the notebook to inspect exact unrounded per-residue scores and the fraction above ninety.
Report the exact two-decimal mean pLDDT and very-high fraction on Module 2.

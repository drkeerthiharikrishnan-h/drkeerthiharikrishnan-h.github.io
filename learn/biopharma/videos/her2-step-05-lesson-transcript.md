# Nonclinical safety (synthetic): lesson video transcript

## Question (00:00)

Before any candidate enters a human trial, toxicologists determine its No Observed Adverse Effect Level in animals.
Note clearly: raw commercial animal SEND datasets are proprietary, so this lab uses synthetic training rows calibrated alongside real FDA labels.
We examine why animal models work differently for oral small molecules, antibodies, ADCs, and CAR-T cells.

## Data (00:25)

The notebook pulls live Section thirteen toxicology text from openFDA for Herceptin, Enhertu, and Tykerb.
Then it builds an explicit synthetic SEND table with fixed seed to contrast dose-grade patterns safely.
Notice how trastuzumab skips standard Ames mutagenicity assays, whereas Enhertu carries full genotoxicity warnings for its DXd payload.

## Analysis (00:49)

In Python, grouping adverse grade zero rows pulls the synthetic NOAEL per modality.
Oral lapatinib reaches grade two liver and gut findings above twenty milligrams per kilogram daily in rats.

## Answer (01:02)

Antibodies need a cross-reactive primate; ADCs add payload tox; and human CD19 CAR-T cells require immune-cell MABEL instead of standard rodent NOAELs.

## Big picture (01:15)

Step 5 sets human starting margins and organ monitoring before IND filing.
In parallel, Step 6 proves chemistry, manufacturing, and batch controls.

## Your turn (01:25)

Run the Step 5 notebook and check both openFDA Section thirteen extracts and the synthetic SEND group table.
Enter the computed synthetic antibody and ADC NOAELs on Module 5.

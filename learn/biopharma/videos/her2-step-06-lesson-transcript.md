# CMC & cold chain (synthetic): lesson video transcript

## Question (00:00)

Step six asks how a medicine is made consistently at scale.
Real commercial GMP batch sheets are trade secrets, so we combine live FDA label storage facts with a clear synthetic batch table.
Comparing small-molecule synthesis against CHO antibodies, ADCs, and patient-specific CAR-T explains why supply chains diverge.

## Data (00:23)

Live openFDA Description and Storage sections confirm room-temperature stability for oral lapatinib tablets versus two-to-eight degree refrigeration for trastuzumab.
For an ADC like Enhertu, the label adds light-protected storage and linker conjugation controls.
Our synthetic table simulates critical quality attributes across seven lots.

## Analysis (00:46)

The notebook programmatically verifies refrigerated cold-chain rules from Herceptin's label and summarises synthetic shelf life, DAR, and viability.
Shelf horizons step down from thirty-six months for tablets to liquid nitrogen storage for living cells.

## Answer (01:03)

A pill sits in pharmacy warehouses for years; an antibody needs continuous refrigeration.
An autologous CAR-T therapy has no shelf inventory at all: one patient apheresis run builds one living lot.

## Big picture (01:18)

CMC release in Step 6 certifies clinical material quality.
With toxicology and GMP supply complete, programmes enter first-in-human trials at Step 7.

## Your turn (01:29)

Run the Step 6 notebook and verify both the FDA cold-chain flag and the synthetic batch averages.
Enter the synthetic ADC mean DAR and CAR-T release viability on Module 6.

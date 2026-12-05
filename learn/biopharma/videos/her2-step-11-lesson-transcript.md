# Generics, biosimilars & supply: lesson video transcript

## Question (00:00)

Step eleven asks how medicines actually reach hospitals and clinics at scale, and what happens when patents expire.
Small molecules open cleanly to chemical generics, whereas biologics require biosimilarity under an antibody BLA.
Meanwhile, CAR-T therapies depend on certified transplant centres and apheresis slots rather than pharmacy wholesalers.

## Data (00:24)

We query Drugs at FDA for lapatinib and trastuzumab sponsors, plus the FDA Drug Shortages API.
Lapatinib records show Abbreviated New Drug Applications alongside the originator tablet.
Trastuzumab shows competing global sponsors across multiple biologic filings.

## Analysis (00:43)

Filtering application prefixes reveals Pfizer, Amgen, Celltrion, Samsung Bioepis, Mylan, and Accord alongside Genentech and Daiichi Sankyo.
In the sampled FDA shortage feed, zero active shortages hit HER2 therapies today.

## Answer (01:00)

Competition slashes tablet prices fastest via ANDAs; biosimilars lower antibody budgets more gradually; and ADC plus CAR-T capacity still hinges on complex biomanufacturing.

## Big picture (01:14)

Once thousands of patients receive these therapies routinely in Step 11, rare safety signals emerge at scale.
That triggers post-market surveillance at Step 12.

## Your turn (01:24)

Run the Step 11 notebook to count lapatinib generic ANDAs and total trastuzumab BLAs.
Enter both exact integers on Module 11.

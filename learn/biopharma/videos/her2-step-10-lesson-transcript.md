# FDA NDA vs BLA & EMA: lesson video transcript

## Question (00:00)

Step ten covers regulatory review: asking agencies for marketing approval.
Even against the same HER2 target, regulatory law routes chemical drugs and biologics down separate statutes.
And CAR-T cell therapies split away completely to a different FDA centre.

## Data (00:17)

We query live openFDA Drugs at FDA files alongside the European Medicines Agency's complete medicines register.
Lapatinib holds an NDA under the Food, Drug, and Cosmetic Act; trastuzumab and Enhertu hold BLAs under the Public Health Service Act.

## Analysis (00:36)

In Python, notice what fails to appear: searching CDER's Drugs at FDA database finds zero tisagenlecleucel records, because CAR-T is reviewed by FDA CBER.
Over in Europe, EMA lists small molecules, antibodies, ADCs, and Kymriah together in one catalogue.

## Answer (00:56)

Your modality determines your filing prefix, user fees, and which agency database tracks post-approval changes.

## Big picture (01:03)

Regulatory classification at Step 10 sets the legal track for Step 11 when patents expire.

## Your turn (01:10)

Run the Step 10 notebook to classify every application prefix.
Report the exact total Drugs at FDA record counts for trastuzumab and lapatinib on Module 10.

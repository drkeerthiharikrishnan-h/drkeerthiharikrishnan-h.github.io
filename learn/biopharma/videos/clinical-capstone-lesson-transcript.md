# Two arms of a trial, from its patient file: lesson video transcript

## Question (00:00)

This is aspirin. The International Stroke Trial tested it in 19,435 patients with suspected acute ischaemic stroke.
The design was factorial. Half the patients were allocated aspirin, and half were allocated heparin.
The question: did aspirin reduce deaths in the first 14 days?
And does the trial's public patient file reproduce the numbers its authors printed?
Here we work through the heparin comparison, step by step. The aspirin one is yours.

## Data (00:29)

The data is the trial's public file, version 2, from Edinburgh DataShare.
One row is one randomised patient. These are the first five rows.
The first surprise: the default encoding fails. So the notebook reads the file as Latin-1.
Two columns matter here. RXHEP is the heparin allocated. ID14 is death at 14 days.

## Analysis (00:51)

Now the analysis, run in the notebook. Take one record: row 3.
This patient's RXHEP code is H. The dictionary lists only M, L and N.
H was the higher dose in the pilot phase. The main trial called it M. So the notebook counts L, M and H as heparin.
ID14 for this patient is 0: alive at 14 days.
The comparison is by allocation. Everyone allocated stays in the denominator.
Run it for heparin. Of 9,717 patients allocated heparin, 876 died within 14 days.
Of 9,718 allocated no heparin, 905 died.
That is 9.02 percent against 9.31 percent.
So 2.97 fewer deaths per 1000 with heparin, with a 95% interval from −5.1 to 11.1.
Against the abstract of the 1997 report, all 5 heparin values match.

## Answer (01:51)

So, the answer for heparin.
9.02 percent of those allocated heparin died within 14 days, against 9.31 percent.
About 3 fewer deaths per 1000. The interval includes zero, and the report called the difference non-significant.
The counts and percentages reproduce from the file. The interval is the notebook's own; the abstract does not print it.
The data paper's other printed counts are a separate test. That test is yours.

## Big picture (02:19)

Where does this sit? This site lays out twelve steps, from choosing the target to a medicine in use.
This lab is step 9: Confirm at scale (Phase 3).
Upstream is step 8: Does it work, and at which dose (Phase 2).
Downstream is step 10: Submission and regulatory review.

## Your turn (02:36)

Your turn. Run the lab notebook. Its first cell downloads the corrected file.
Make the same comparison for aspirin, by allocation. Then test the data paper's counts of hospitals, CT scans and patients over 80.
Enter your six numbers on the module page, and write your answer in 300 words or fewer.

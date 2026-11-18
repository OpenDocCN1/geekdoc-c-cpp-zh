those columns become rows. Steps 4 and 6 create an INDEX variable that goes from 1-3, based on the PROC TRANSPOSE variable called _NAME_, so that Step 7 can join the data back together.

The rest of this job is similar to what we have seen in previous jobs. Step 8 is a simple Extract transform that maps INDEX to VISITNUM and creates columns for XPSEQ, XPTSTDTC, XPTTEST, VISIT, and XPDY that will be defined downstream. Step 10 is used to create VISIT with the Lookup transform. Steps 11 and 12 are there to join the pain data with the SDTM DM file so that the study-day XPDY can be created. Step 13 creates EXSEQ with the Subject Sequence Generator transform and Step 14 loads the pain data into the XP custom domain.

# Creating the EX Exposure Interventions Domain

The next SDTM domain to explore is the EX exposure model domain. Here is what that job diagram looks like:

![](bbox=[0.185, 0.395, 0.865, 0.505])

This is a fairly simple domain to generate in SAS Clinical Data Integration. Step 1 derives USUBJID, EXDOSE, EXDOSTTC, EXSTDTC, and EXENDTC. In Step 2, the temporary dataset from Step 1 is joined with the DM domain to get RFSTDTC so that EXSTDY and EXENDY can be derived in Step 3. Step 4 is the Subject Sequence Generator transform call, which creates EXSEQ. Finally, the dataset is loaded into the EX target dataset in Step 5.

# Creating the LB Laboratory Findings Domain

The last SDTM domain to look at that requires any real data manipulation is the LB domain. Here you will see transformations similar to ones you have seen before. The job diagram for LB in SAS Clinical Data Integration looks like this:

![](bbox=[0.185, 0.69, 0.85, 0.79])
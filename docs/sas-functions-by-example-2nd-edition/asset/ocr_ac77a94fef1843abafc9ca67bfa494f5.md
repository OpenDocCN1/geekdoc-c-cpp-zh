```
**Program to compute changes between visits;
data change;
   set visits;
   by ID;
**Delete any subject with only one visit;
   if first.ID and last.ID then delete;
Diff_SBP = dif(SBP);
Diff_DBP = dif(DBP);
if not first.ID then output;
run;
title "Listing of Data Set CHANGE";
proc print data=change noobs;
run;
```

# Explanation

Notice that the DIF function is executed during every iteration of the DATA step. For the first visit for subject one (the first observation in VISITS), the value of the DIF function will be missing (the current value minus a missing value). For the second visit, the DIF function will take the current value of SBP (178) minus the value from the previous visit (180) and return a value of -2. Now, what happens when the DATA step reaches the first visit for the second subject? It is actually computing the difference between the current value of SBP (170) and the value of SBP from the previous subject! This is OK. You need to execute the DIF function for every iteration of the DATA step. However, because of the IF NOT FIRST.ID statement (a subsetting IF statement), the DATA step does not output an observation when it is processing the first visit for every patient. You need to delete any subject with only one visit or you will be computing the difference between his or her values and the last value from the previous subject. Notice that the values for the first visit for each patient are missing from the following listing. (To learn more about FIRST. and LAST. variables, check out Longitudinal Data and SAS: A Programmer's Guide, by this author.)
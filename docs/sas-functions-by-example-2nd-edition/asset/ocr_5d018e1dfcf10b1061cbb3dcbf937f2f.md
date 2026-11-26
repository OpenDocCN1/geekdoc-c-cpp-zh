The program that follows uses the RANNOR function to demonstrate how to run a Monte Carlo simulation using SAS. Two groups are defined with their own mean, standard deviation, and sample size. The program then generates 1,000 sets of two samples, runs 1,000 t-tests on the 1,000 samples, and uses the Output Delivery System (ODS) to capture the p-values from each of these 1,000 samples. From this, the power of the t-tests can be determined. This same technique can be used with other distributions or other statistical tests.

# Program 9.11: Demonstrating a Monte Carlo simulation to determine the power of a t-test

```
/*Primary function: RANNOR;
/********************************************************************************
Group 1:mean = 100 n = 8 standard deviation = 10
Group 2:mean = 115 n = 6 standard deviation = 12
Scores are normally distributed in each group.
This program generates 1000 samples;
********************************************************************************/
data generate;
do Block = 1 to 1000;
do Group = 'A', 'B';
if group = 'A' then do Subj = 1 to 6;
x = rannor(123)*10 + 100;
output;
end;
else if group = 'B' then do subj = 1 to 8;
x = rannor(123)*12 + 115;
output;
end;
end;
end;
run;
/*"Test the distributions;
title "Mean and Standard Deviation of the 1000 Samples";
proc means data=generate n mean std;
class Group;
var x;
run;
/*run 1000 t-tests and capture the p-values;
ods listing close;
ods output ttests=work.p_values;
```
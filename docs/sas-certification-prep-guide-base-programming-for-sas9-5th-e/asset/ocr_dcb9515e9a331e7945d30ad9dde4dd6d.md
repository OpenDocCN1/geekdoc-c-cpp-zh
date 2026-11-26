```
TotalTime=(temin*60)+timesec;
retain SumSec 5400;
sumsec=totaltime;
length TestLength $6;
if totaltime=800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

# Chapter Quiz

Select the best answer for each question. Check your answers using the answer key in the appendix.

+   1. Given the following data set, which program creates the output shown below?

| | StockNum | Finish | Style | Item | Price |
|---|---|---|---|---|---|
| 1 | 310 | oak | pedestal | table | 229.99 |
| 2 | 311 | maple | pedestal | table | 369.98 |
| 3 | 312 | brass | floor | lamp | 79.99 |
| 4 | 312 | brass | floor | lamp | 59.99 |
| 5 | 314 | glass | table | chair | 153.39 |
| 6 | 315 | oak | rocking | chair | 178.99 |
| 7 | 316 | oak | pedestal | table | 49.99 |
| 8 | 317 | glass | table | lamp | 169.99 |
| 9 | 318 | maple | rocking | chair | 199.99 |

| StockNum | Finish | Style | Item | TotalPrice |
|---|---|---|---|---|
| 310 | oak | pedestal | table | 229.99 |
| 311 | maple | pedestal | table | 599.98 |
| 312 | brass | floor | lamp | 679.97 |
| 313 | glass | table | lamp | 739.96 |
| 316 | glass | table | lamp | 789.95 |
| 317 | maple | pedestal | table | 959.94 |
| 318 | maple | rocking | chair | 1159.93 |

+   a. data test2;
+   set cert.furniture;
+   if finish='oak';
+   if price<100 then delete;
+   TotalPrice=price;
+   drop price;
+   run;
+   proc print data=test2 noobs;
+   run;

+   b. data test2;
+   set cert.furniture;
+   if finish='oak' and price<200;
+   TotalPrice=price;
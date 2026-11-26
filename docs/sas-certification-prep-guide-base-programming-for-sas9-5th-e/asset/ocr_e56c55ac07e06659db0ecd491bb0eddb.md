# Output 14.6 PROC PRINT Output of Work.Datetemp

| Obs | year | month | day | date |
|---|---|---|---|---|
| 1 | 2018 | 1 | 22 | 01/22/2018 |
| 2 | 2018 | 2 | 9 | 02/09/2018 |
| 3 | 2018 | 3 | 5 | 03/05/2018 |
| 4 | 2018 | 4 | 27 | 04/27/2018 |
| 5 | 2018 | 5 | 10 | 05/10/2018 |
| 6 | 2018 | 6 | 6 | 06/06/2018 |
| 7 | 2018 | 7 | 23 | 07/23/2018 |
| 8 | 2018 | 8 | 11 | 08/11/2018 |
| 9 | 2018 | 9 | 3 | 09/03/2018 |
| 10 | 2018 | 10 | 5 | 10/05/2018 |
| 11 | 2018 | 11 | 23 | 11/23/2018 |
| 12 | 2018 | 12 | 13 | 12/13/2018 |

The MDY function can also add the same SAS date to every observation. This might be useful if you want to compare a fixed beginning date with different end dates. Just use numbers instead of date variables when providing values to the MDY function.

```
data work.datestemp;
   set cert.datestemp;
   DateCons=mdy(6,17,2018);
run;
proc print data=work.datestemp;
   format DateCons mmddyy10.;
run;
```

# Output 14.7 PROC PRINT Output of Work.Datetemp

| Obs | year | month | day | DateCons |
|---|---|---|---|---|
| 1 | 2018 | 1 | 22 | 06/17/2018 |
| 2 | 2018 | 2 | 9 | 06/17/2018 |
| 3 | 2018 | 3 | 5 | 06/17/2018 |
| 4 | 2018 | 4 | 27 | 06/17/2018 |
| 5 | 2018 | 5 | 10 | 06/17/2018 |
| 6 | 2018 | 6 | 6 | 06/17/2018 |
| 7 | 2018 | 7 | 23 | 06/17/2018 |
| 8 | 2018 | 8 | 11 | 06/17/2018 |
| 9 | 2018 | 9 | 3 | 06/17/2018 |
| 10 | 2018 | 10 | 5 | 06/17/2018 |
| 11 | 2018 | 11 | 23 | 06/17/2018 |
| 12 | 2018 | 12 | 13 | 06/17/2018 |
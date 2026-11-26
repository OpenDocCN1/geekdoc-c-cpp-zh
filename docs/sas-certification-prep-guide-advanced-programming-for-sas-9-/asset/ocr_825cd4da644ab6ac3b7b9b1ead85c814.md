# Using a Summary Function with a GROUP BY Clause

Below is the PROC SQL query from the previous page, to which has been added a GROUP BY clause that specifies the column JobCode. (In the SELECT clause, JobCode is specified but is not used as a summary function argument.) Other changes to the query include removing the OUTOBS= option (it is unnecessary) and specifying a format for the AvgSalary column.

```
proc sql;
    select jobcode,
        avg(salary) as AvgSalary format=dollar11.2
    from sasuser.payrollmaster
    group by jobcode;
```

Consider how the addition of the GROUP BY clause affects the output.

| JobCode | AvgSalary |
|---|---|
| BCK | $36,111.89 |
| FA1 | $32,255.18 |
| FA2 | $39,181.50 |
| FA3 | $46,107.57 |
| ME1 | $39,900.50 |
| ME2 | $49,807.64 |
| ME3 | $59,374.86 |
| NA1 | $58,845.00 |
| NA2 | $73,336.00 |
| PT1 | $95,071.13 |
| PT2 | $122,253.40 |
| PT3 | $154,706.50 |
| SCP | $25,632.14 |
| TA1 | $38,809.89 |
| TA2 | $47,004.90 |
| TA3 | $55,551.42 |

Success! The summary function has been calculated for each JobCode group, and the results are grouped by JobCode.
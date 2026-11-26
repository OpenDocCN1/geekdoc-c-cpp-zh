# Table 14.10 SAS Log

```
NOTE: Appending WORK.CAP2001 to WORK.CAPACITY.
WARNING: Variable Date was not found on BASE file.
NOTE: FORCE is specified, so dropping/truncating will occur.
NOTE: There were 50 observations read from the data set WORK.CAP2001.
NOTE: 50 observations added.
NOTE: The data set WORK.CAPACITY has 100 observations and 7 variables.
NOTE: PROCEDURE APPEND used (Total process time):
      real time           0.03 seconds
      cpu time            0.03 seconds
```

PROC PRINT output shows that the variable Date has been dropped from the appended version of Work.Capacity.

```
proc print
data=work.capacity
(firstobs=45 obs=55);
run;
```

| Obs | FlightID | RouteID | Origin | Dest | CaptSt | CapBusiness | CapEcon |
|---|---|---|---|---|---|---|---|
| 45 | IA045600 | 0000045 | LHR | GLA | 14 | . | 125 |
| 46 | IA046000 | 0000046 | GLA | LHR | 14 | . | 125 |
| 47 | IA047000 | 0000047 | LHR | FRA | 14 | . | 125 |
| 48 | IA048000 | 0000048 | FRA | LHR | 14 | . | 125 |
| 49 | IA049000 | 0000049 | LHR | BRU | 14 | . | 125 |
| 50 | IA050000 | 0000050 | BRU | LHR | 14 | . | 125 |
| 51 | IA00100 | 0000001 | RDJ | LHR | 14 | 30 | 163 |
| 52 | IA00101 | 0000001 | RDU | LHR | 14 | 30 | 163 |
| 53 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 |
| 54 | IA00301 | 0000003 | RDU | FRA | 14 | 30 | 163 |
| 55 | IA00603 | 0000006 | JFK | RDU | 16 | 34 | 251 |

# Appending Variables with Different Lengths

If the DATA= data set contains variables that are longer than the variables in the BASE= data set, the FORCE option must be used with PROC APPEND. Using the FORCE option enables you to append the data sets. However, the DATA= variable values will be truncated.

# Example

In the SAS data set Work.Acities, the variable City has a length of 22. In the SAS data set Work.WestAust, City has a length of 50. You can use the CONTENTS procedure to view the attributes of the variables in each data set.
| Obs | Year | Month | Ctarget1 |
|---|---|---|---|
| 2 | 1997 | Aug | 236996122 |
| 3 | 1997 | Dec | 136042505 |
| 4 | 1997 | Feb | 86376721 |
| 5 | 1997 | Jan | 192284420 |

PROC PRINT output shows the resulting data set Work.Merged. The values of RevCargo represent the actual cargo revenue for each month. The values of Ctarget1 represent the target cargo values for each month.

```
proc print
data=work.merged (obs=10);
format ctarget1 dollar15.2;
var month year revcargo ctarget1;
run;
```

| Obs | Month | Year | RevCargo | Ctarget1 |
|---|---|---|---|---|
| 1 | Apr | 1997 | $380,804,120.20 | $260,398,468.00 |
| 2 | Aug | 1997 | $196,639,501.10 | $236,996,122.00 |
| 3 | Dec | 1997 | $196,504,413.00 | $136,042,505.00 |
| 4 | Feb | 1997 | $177,671,530.40 | $86,376,721.00 |
| 5 | Jan | 1997 | $171,520,869.10 | $192,284,420.00 |
| 6 | Jul | 1997 | $197,163,278.20 | $196,728,648.00 |
| 7 | Jun | 1997 | $190,560,828.50 | $102,833,104.00 |
| 8 | Mar | 1997 | $196,591,378.20 | $28,528,103.00 |
| 9 | May | 1997 | $196,261,573.20 | $109,975,326.00 |
| 10 | Nov | 1997 | $190,228,066.70 | $72,551,855.00 |

# Using Hash Objects as Lookup Tables

# Overview

Beginning with SAS 9, the hash object is available for use in a DATA step. The hash object provides an efficient, convenient mechanism for quick data storage and retrieval.

Unlike an array, which uses a series of consecutive integers to address array elements, a hash object can use any combination of numeric and character values as addresses. A hash object can be loaded from hard-coded values or a SAS data set, is sized dynamically, and exists for the duration of the DATA step.
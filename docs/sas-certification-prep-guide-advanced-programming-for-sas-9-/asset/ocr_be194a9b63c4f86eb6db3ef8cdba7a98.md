| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary Amt |
|---|---|---|---|---|---|
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $48,126.00 |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $49,151.00 |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $41,677.00 |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $46,040.00 |
| 16DEC1948 | 21NOV1983 | 1401 | M | TA3 | $54,351.00 |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $60,235.00 |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $26,212.00 |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $124,048.00 |
| 20JAN1961 | 05DEC1988 | 1402 | M | TA2 | $45,661.00 |
| 26DEC1966 | 09OCT1987 | 1479 | F | TA3 | $54,299.00 |

The following PROC SQL step uses multiple clauses in the ALTER TABLE statement to make all three of the alterations listed above:

```
proc sql;
alter table work.payrollmaster4
   add Age num;
   modify dateOfHire date format=mmddyy10.;
   drop dateofbirth, gender;
```

The first 10 rows of Work.Payrollmaster4, with the three alterations, are shown below.

| DateOfHire | EmpID | JobCode | Salary Amt | Age |
|---|---|---|---|---|
| 06/07/1985 | 1919 | TA2 | $48,126.00 | . |
| 08/12/1988 | 1653 | ME2 | $49,151.00 | . |
| 10/19/1988 | 1400 | ME1 | $41,677.00 | . |
| 08/01/1988 | 1350 | FA3 | $46,040.00 | . |
| 11/21/1983 | 1401 | TA3 | $54,351.00 | . |
| 06/11/1978 | 1499 | ME3 | $60,235.00 | . |
| 10/04/1988 | 1101 | SCP | $26,212.00 | . |
| 02/14/1979 | 1333 | PT2 | $124,048.00 | . |
| 12/05/1988 | 1402 | TA2 | $45,661.00 | . |
| 10/09/1987 | 1479 | TA3 | $54,299.00 | . |

Use the UPDATE statement to populate the new columns.
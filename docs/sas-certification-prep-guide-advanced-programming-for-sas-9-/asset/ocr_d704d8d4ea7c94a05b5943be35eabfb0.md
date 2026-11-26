| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary | Bonus | Level |
|---|---|---|---|---|---|---|---|
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $48 126 | | |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $49,151 | | |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $41,677 | | |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $46,040 | | |
| 16DEC1948 | 21NOV1983 | 1401 | M | TA3 | $54,351 | | |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $60,235 | | |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $26 212 | | |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $124,048 | | |
| 20JAN1961 | 05DEC1988 | 1402 | M | TA2 | $45 661 | | |
| 26DEC1966 | 09OCT1987 | 1479 | F | TA3 | $54 299 | | |

Use the UPDATE statement to populate the new columns.

# Dropping Columns from a Table

To drop (delete) existing columns from a table, use the DROP clause in the ALTER TABLE statement. The DROP clause specifies one or more column names, and multiple column names are separated by commas.

# Example

Suppose you want to drop the existing columns Bonus and Level from the temporary table Work.Payrollmaster4. (These two columns were added to the table in the example in the previous section.) The first 10 rows of Work.Payrollmaster4 are shown below.

| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary | Bonus | Level |
|---|---|---|---|---|---|---|---|
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $48 126 | | |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $49,151 | | |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $41,677 | | |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $46,040 | | |
| 16DEC1948 | 21NOV1983 | 1401 | M | TA3 | $54,351 | | |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $60,235 | | |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $26 212 | | |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $124,048 | | |
| 20JAN1961 | 05DEC1988 | 1402 | M | TA2 | $45 661 | | |
| 26DEC1966 | 09OCT1987 | 1479 | F | TA3 | $54 299 | | |

The following PROC SQL step uses the DROP clause in the ALTER TABLE statement to drop the columns Bonus and Level from Work.Payrollmaster4:
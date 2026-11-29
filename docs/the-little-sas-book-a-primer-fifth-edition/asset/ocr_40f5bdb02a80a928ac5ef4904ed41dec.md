*   Create a data set, both, combining northentrance and southentrance;
*   Create a variable, AmountPaid, based on value of variable Age;
DATA both;
SET southentrance northentrance;
IF Age = , THEN AmountPaid = .;
ELSE IF Age < 3 THEN AmountPaid = 0;
ELSE IF Age < 65 THEN AmountPaid = 35;
ELSE AmountPaid = 27;
RUN;
PROC PRINT DATA = both;
TITLE 'Both Entrances';
RUN;

The following are the results of the three PRINT procedures in the program. Notice that the final data set has missing values for the variable Lot for all the observations which came from the south entrance. Because the variable Lot was not in the SOUTHEENTRANCE data set, SAS assigned missing values to those observations.

# South Entrance Data

| Obs | Entrance | PassNumber | PartySize | Age |
| --- | --- | --- | --- | --- |
| 1 | S | 43 | 3 | 27 |
| 2 | S | 44 | 3 | 24 |
| 3 | S | 45 | 3 | 2 |

# North Entrance Data

| Obs | Entrance | PassNumber | PartySize | Age | Lot |
| --- | --- | --- | --- | --- | --- |
| 1 | N | 21 | 5 | 41 | 1 |
| 2 | N | 87 | 4 | 33 | 3 |
| 3 | N | 65 | 2 | 67 | 1 |
| 4 | N | 66 | 2 | 7 | 1 |

# Both Entrances

| Obs | Entrance | PassNumber | PartySize | Age | Lot | AmountPaid |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | S | 43 | 3 | 27 | . | 35 |
| 2 | S | 44 | 3 | 24 | . | 35 |
| 3 | S | 45 | 3 | 2 | . | 0 |
| 4 | N | 21 | 5 | 41 | 1 | 35 |
| 5 | N | 87 | 4 | 33 | 3 | 35 |
| 6 | N | 65 | 2 | 67 | 1 | 27 |
| 7 | N | 66 | 2 | 7 | 1 | 35 |

> ³ Starting with SAS 9.2, you can also use numbered range lists and name prefix lists for data set lists in SET statements. This is similar to the variable name lists covered in section 3.12. See the SAS Help and Documentation for details.
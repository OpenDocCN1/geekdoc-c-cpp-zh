```
proc sql outobs=12;
select flightnumber, destination
from sasuser.internationalflights;
```

Here is the output.

| FlightNumber | Destination |
| :--- | :--- |
| 182 | YYZ |
| 219 | LHR |
| 387 | CPH |
| 622 | FRA |
| 821 | LHR |
| 132 | YYZ |
| 271 | CDG |
| 182 | YYZ |
| 219 | LHR |
| 387 | CPH |
| 622 | FRA |
| 821 | LHR |

As you can see, there are several duplicate pairs of values for **FlightNumber** and **Destination** in the first 12 rows alone. For example, flight number 182 to YYZ appears in rows 1 and 8. The entire table contains many more rows with duplicate values for each flight number and destination because each flight has a regular schedule.

To remove rows that contain duplicate values, add the keyword DISTINCT to the SELECT statement, following the keyword SELECT, as shown in the following example:

```
proc sql;
select distinct flightnumber, destination
from sasuser.internationalflights
order by 1;
```

With duplicate values removed, the output will contain many fewer rows, so the OUTOBS= option has been removed from the PROC SQL statement. Also, to sort the output by **FlightNumber** (column 1 in the SELECT clause list), the ORDER BY clause has been added.

Here is the output from the modified program.
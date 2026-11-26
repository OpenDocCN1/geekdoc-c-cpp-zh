| Table | Relevant Columns |
|---|---|
| Sasuser.Staffmaster lists information for all existing employees | FirstName, LastName |

The relationship between these two tables is shown in the diagram below:

![](bbox=[0.22, 0.19, 0.7, 0.28])

As shown in the earlier example with EXCEPT, the intersection of these two tables includes information for all existing employees who have had changes in job code or salary. It is the intersection of these two tables, shaded above, that you want to display.

To display the unique rows that are common to both tables, you use a PROC SQL set operation that contains INTERSECT. It is known that these tables contain no duplicates, so ALL is used to speed up query processing. The PROC SQL set operation is shown below:

```
proc sql;
   select firstname, lastname
   from sasuser.staffchanges
   intersect all
   select firstname, lastname
   from sasuser.staffmaster;
```

Note: In this PROC SQL step, which contains just one INTERSECT set operator, the order in which you list the tables in the SELECT statement does not make a difference. However, in a more complex PROC SQL step that contains multiple stacked INTERSECT set operators, it is important to think through the table order carefully, depending on when you want the non-matches to be eliminated. The output shows that there are four existing employees who have changed their salary or job code.

| FirstName | LastName |
|---|---|
| DIANE | WALTERS |
| KAREN | CARTER |
| NEIL | CHAPMAN |
| RAYMOND | SANDERS |
```
a. proc sql nodup;
   select membertype
   from sasuser.frequentflyers;
b. proc sql;
   select distinct(membertype)
   as MemberType
   from sasuser.frequentflyers;
c. proc sql;
   select unique membertype
   from sasuser.frequentflyers
   group by membertype;
d. proc sql;
   select distinct membertype
   from sasuser.frequentflyers;
```

2. Which of the following will cause PROC SQL to list rows that have **no** data in the **Address** column?

+   a. WHERE address is missing
+   b. WHERE address not exists
+   c. WHERE address is null
+   d. both a and c

3. You are creating a PROC SQL query that will list all employees who have spent (or overspent) their allotted 120 hours of vacation for the current year. The hours that each employee used are stored in the existing column **Spent**. Your query defines a new column, **Balance**, to calculate each employee's balance of vacation hours.
Which query will produce the report that you want?

```
a. proc sql;
   select name, spent,
   120-spent as calculated Balance
   from Company.Absences
   where balance < 0;
b. proc sql;
   select name, spent,
   120-spent as Balance
   from Company.Absences
   where calculated balance <= 0;
c. proc sql;
   select name, spent,
   120-spent as Balance
   from Company.Absences
   where balance <= 0;
d. proc sql;
   select name, spent,
   120-spent as calculated Balance
   from Company.Absences
   where calculated balance <= 0;
```

4. Consider this PROC SQL query:
proc sql;
   select flightnumber,
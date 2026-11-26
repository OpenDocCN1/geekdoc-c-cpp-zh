```
(select name
from library.volunteers);
```

6. By definition, a noncorrelated subquery is a nested query that

+   a. returns a single value to the outer query.
+   b. contains at least one summary function.
+   c. executes independently of the outer query.
+   d. requires only a single value to be passed to it by the outer query.

7. Which statement about the following PROC SQL query is false?

```
proc sql;
   validate;
   select name label='Country',
        rate label='Literacy Rate'
   from world.literacy
   where 'Asia' =
        (select continent
         from world.continents
         where literacy.name =
              continents.country)
   order by 2;
```

+   a. The query syntax is not valid.
+   b. The outer query must pass values to the subquery before the subquery can return values to the outer query.
+   c. PROC SQL will not execute this query when it is submitted.
+   d. After the query is submitted, the SAS log will indicate whether the query has valid syntax.

8. Consider the following PROC SQL query:

```
proc sql;
   select lastname, firstname,
        total, since
   from charity.donors
   where not exists
        (select lastname
         from charity.current
         where donor.lastname =
              current.lastname);
```

The query references two tables:

+   - Charity.Donors lists name and contact information for all donors who have made contributions since the charity was founded. The table also contains these two columns: Total, which shows the total dollars given by each donor, and Since, which stores the first year in which each donor gave money.
+   - Charity.Current lists the names of all donors who have made contributions in the current year, and the total dollars each has given this year (YearTotal).

Assume that the values of lastName are unique in both tables.

The output of this query displays

+   a. all donors whose rows do not contain any missing values.
+   b. all donors who made a contribution in the current year.
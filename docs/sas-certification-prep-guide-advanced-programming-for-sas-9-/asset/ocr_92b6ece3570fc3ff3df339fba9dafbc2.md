The set operator UNION returns all rows that are unique in the combined set of rows from both tables.

9. Which PROC SQL step will return the names of all the students who took both the PROG1 and PROG2 classes?

| FName | LName |
|---|---|
| Pete | Henry |
| Mary | Johnson |
| Alex | Kinsley |
| Dori | O'Neil |

| FName | LName |
|---|---|
| Clara | Addams |
| Pete | Henry |
| Dori | O'Neil |
| Cindy | Phillips |
| Mandi | Young |

| FName LName |
|---|
| Dori O'Neill |
| Pete Henry |

```
a. proc sql;
   select fname, lname
   from prog1
   union
   select fname, lname
   from prog2;
```

```
b. proc sql;
   select fname, lname
   from prog1
   except corr
   select fname, lname
   from prog2;
```

```
c. proc sql;
   select fname, lname
   from prog1
   intersect all
   select fname, lname
   from prog2;
```

```
d. proc sql;
   select fname, lname
   from prog1
   union corr
   select fname, lname
   from prog2;
```

Correct answer: c

The set operator INTERSECT returns all rows that are common to both tables. Specifying the keyword ALL suppresses PROC SQL's additional pass through the data to eliminate duplicate rows.

10. Which PROC SQL step will generate the same results as the following DATA step?
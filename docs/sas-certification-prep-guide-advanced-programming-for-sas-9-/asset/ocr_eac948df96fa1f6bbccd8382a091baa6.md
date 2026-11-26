```
except
select *
from dogs;

c. proc sql;
   select name, price
   from pets
   except corr all
   select *
   from dogs;

d. proc sql;
   select *
   from dogs
   except corr
   select name, price
   from pets;
```

7. The PROG1 and PROG2 tables list students who took the PROG1 and PROG2 courses, respectively. Which PROC SQL step will give you the names of the students who took only the PROG1 class?

| PROG1 | | PROG2 | | PROG1 Only |
|---|---|---|---|---|
| FName LName | | FName LName | | FName LName |
| Pete Henry | | Clara Addams | | Alex Kinsley |
| Mary Johnson | | Pete Henry | | Mary Johnson |
| Alex Kinsley | | Dori O'Neil | | |
| Dori O'Neill | | Cindy Phillips | | |
| | | Mandi Young | | |

```
a. proc sql;
   select fname, lname
   from prog1
   intersect
   select fname, lname
   from prog2;
```

```
b. proc sql;
   select fname, lname
   from prog1
   except all
   select fname, lname
   from prog2;
```

```
c. proc sql;
   select *
   from prog2
   intersect corr
   select *
   from prog1;
```

```
d. proc sql;
   select *
   from prog2
   union
   select *
   from prog1;
```
8. Which PROC SQL step will return the names of all the students who took PROG1, PROG2, or both classes?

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
| Alex Kinsley |
| Cindy Phillips |
| Clara Addams |
| Dori O'Neil |
| Mandi Young |
| Mary Johnson |
| Pete Henry |

```
proc sql;
   select fname, lname
   from prog1
   intersect
   select fname, lname
   from prog2;
```

```
proc sql;
   select fname, lname
   from prog1
   outer union corr
   select fname, lname
   from prog2;
```

```
proc sql;
   select fname, lname
   from prog1
   union
   select fname, lname
   from prog2;
```

```
proc sql;
   select fname, lname
   from prog1
   except corr
   select fname, lname
   from prog2;
```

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
| Dori O'Neil |
| Pete Henry |

```
proc sql;
   select fname, lname
```
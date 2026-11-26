
## Comparing Outer Unions and Other SAS Techniques

### Program 1: PROC SQL OUTER UNION Set Operation with CORR

```
proc sql;
   create table three as
   select * from one
   outer union corr
   select * from two;
quit;
```

### Program 2: DATA Step, SET Statement, and PROC PRINT Step

```
data three;
   set one two;
run;
proc print data=three noobs;
run;
```

These two programs create the same table as output, as shown below.

### One

| X | A |
|---|---|
| 1 | a |
| 1 | a |
| 1 | b |
| 2 | c |
| 3 | v |
| 4 | e |
| 6 | g |

### Two

| X | B |
|---|---|
| 1 | x |
| 2 | y |
| 3 | z |
| 3 | v |
| 5 | w |

| X | A | B |
|---|---|---|
| 1 | a | |
| 1 | a | |
| 1 | b | |
| 2 | c | |
| 3 | v | |
| 4 | e | |
| 6 | g | |
| 1 | | x |
| 2 | | y |
| 3 | | z |
| 3 | | v |
| 5 | | w |

When tables have a same-named column, the PROC SQL outer union will _not_ produce the same output unless the keyword CORR is also used. CORR causes the same-named columns (in this example, the two columns named x) to be overridden; without CORR, the OUTER UNION operator will include both of the same-named columns in the result set. The DATA step program will generate only one column x.

The two concatenation techniques shown above also vary in efficiency. A PROC SQL set operation generally requires more computer resources but might be more convenient and flexible than the DATA step equivalent.

### Summary

### Contents

This section contains the following topics.

- “Text Summary” on page 165
- “Syntax” on page 166
- “Sample Program” on page 166
- “Points to Remember” on page 166

## Understanding Set Operations

A set operation combines tables or views vertically (one on top of the other) by combining the results of two queries. A set operation is a SELECT statement that contains

- two queries (each beginning with a SELECT clause)
- one of the set operators EXCEPT, INTERSECT, UNION, and OUTER UNION
- one or both of the keywords ALL and CORR (CORRESPONDING) as modifiers.

A single SELECT statement can contain multiple set operations.

When processing a set operation that displays only unique rows (a set operation that contains the set operator EXCEPT, INTERSECT, or UNION), PROC SQL makes two passes through the data, by default. For set operations that display both unique and duplicate rows, only one pass through the data is required.

For the set operators EXCEPT, INTERSECT, and UNION, columns are overlaid based on the relative position of the columns in the SELECT clause rather than by column name. In order to be overlaid, columns in the same relative position in the two SELECT clauses must have the same data type.

One or both keywords can be used to modify the default action of a set operator.

### Using the EXCEPT Set Operator

The set operator EXCEPT selects unique rows from the first table (the table specified in the first query) that are not found in the second table (the table specified in the second query) and overlays columns. This set operation can be modified by using either or both of the keywords ALL and CORR.

### Using the INTERSECT Set Operator

The set operator INTERSECT selects unique rows that are common to both tables and overlays columns. This set operation can be modified by using either or both of the keywords ALL and CORR.

### Using the UNION Set Operator

The set operator UNION selects unique rows from both tables and overlays columns. This set operation can be modified by using either or both of the keywords ALL and CORR.

### Using the OUTER UNION Set Operator

The set operator OUTER UNION concatenates the results of two queries by selecting all rows (both unique and nonunique) from both tables and not overlaying columns. This set operation can be modified by using the keyword CORR.

### Comparing Outer Unions and Other SAS Techniques

A PROC SQL set operation that uses the OUTER UNION set operator is not the only way to concatenate tables in SAS. Other SAS techniques can be used, such as a program that consists of a DATA step, a SET statement, and a PROC PRINT step.

### Syntax

```
PROC SQL;
   SELECT column-1<, ... column-n>
   FROM table-1 | view-1<, ... table-n | view-n>
   <optional query clauses>
   set-operator <ALL> <CORR>
   SELECT column-1 <, ... column-n>
   FROM table-1 | view-1<, ... table-n | view-n>
   <optional query clauses>;
QUIT;
```

### Sample Program

```
proc sql;
   select firstname, lastname
   from sasuser.staffchanges
   intersect all
   select firstname, lastname
   from sasuser.staffmaster;
quit;
```

### Points to Remember

- Regardless of the number of set operations in a SELECT statement, the statement contains only one semicolon, which is placed after the last query.
- In order to be overlaid, columns must have the same data type.

### Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

- 1. Which statement is false with respect to a set operation that uses the EXCEPT, UNION, or INTERSECT set operator without a keyword?
  - a. Column names in the result set are determined by the first table.
  - b. To be overlaid, columns must be of the same data type.
  - c. To be overlaid, columns must have the same name.
  - d. By default, only unique rows are displayed in the result set.

- 2. The keyword ALL cannot be used with which of the following set operators?
  - a. EXCEPT
  - b. INTERSECT
  - c. UNION
  - d. OUTER UNION

- 3. Which PROC SQL step combines the tables Summer and Winter to produce the output displayed below?

| Month | Temp | Precip |
|---|---|---|
| 7 | 78 | .05 |
| 8 | 85 | .04 |
| 9 | 83 | .15 |

| Mo | Temp | Precip |
|---|---|---|
| 1 | 29 | .15 |
| 2 | 32 | .17 |
| 3 | 38 | .20 |
| 2 | 32 | .17 |

| Month | Temp | Precip |
|---|---|---|
| 1 | 29 | .15 |
| 2 | 32 | .17 |
| 3 | 38 | .20 |
| 7 | 78 | .05 |
| 8 | 85 | .04 |
| 9 | 83 | .15 |

```
a. proc sql;
   select *
   from summer
   intersect all
   select *
   from winter;
```

```
b. proc sql;
   select *
   from summer
   outer union
   select *
   from winter;
```

```
c. proc sql;
   select *
   from summer
   union corr
   select *
   from winter;
```

```
d. proc sql;
   select *
   from summer
   union
   select *
   from winter;
```

- 4. Which PROC SQL step combines tables but does not overlay any columns?

```
a. proc sql;
   select *
   from groupa
   outer union
   select *
   from groupb;
```

```
b. proc sql;
select *
from groupa as a
outer union corr
select *
from groupb as b;
```

```
c. proc sql;
select coalesce(a.obs, b.obs)
label='Obs', med, duration
from groupa as a
full join
groupb as b
on a.obs=b.obs;
```

```
d. proc sql;
select *
from groupa as a
intersect
select *
from groupb as b;
```

- 5. Which statement is false regarding the keyword CORRESPONDING?
  - a. It cannot be used with the keyword ALL.
  - b. It overlays columns by name, not by position.
  - c. When used in EXCEPT, INTERSECT, and UNION set operations, it removes any columns not found in both tables.
  - d. When used in OUTER UNION set operations, it causes same-named columns to be overlaid.

- 6. Which PROC SQL step generates the following output from the tables Dogs and Pets?

| Name | Price |
|---|---|
| FIFI | $101 |
| GEORGE | $75 |
| SPARKY | $136 |
| TRUFFLE | $250 |

| Name | Price | Arr |
|---|---|---|
| ANA | $25 | 09JAN2002 |
| FIFI | $101 | 14MAR2002 |
| GAO | $57 | 08DEC2001 |
| GAO | $57 | 08DEC2001 |
| SPARKY | $136 | 16SEP2002 |
| TRUFFLE | $250 | 20DEC2002 |
| ZEUS | $500 | 08JUN2002 |

| Name | Price |
|---|---|
| ANA | $25 |
| GAO | $57 |
| ZEUS | $500 |

```
a. proc sql;
select name, price
from pets
except all
select *
from dogs;
```

```
b. proc sql;
select name, price
from pets
```

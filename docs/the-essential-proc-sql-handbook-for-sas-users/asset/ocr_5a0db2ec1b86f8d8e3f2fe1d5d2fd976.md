All general and missing book category orders and stock

| Title | # Sold | Total Sale |
| :--- | :--- | :--- |
| | 400 | $13,600.00 |
| Greece and Beyond | - | - |
| Mountainering Skills - | 25 | $137.50 |
| Risks in Life - % Gain or Loss? | - | - |
| The Maestro | 1062 | $12,345.90 |
| Women Writers | 103 | $885.80 |

**Tip:** When a FULL join is specified, all rows in both tables that meet the criteria set out in the WHERE clause are reported, including those that do not have a corresponding entry in the table to which they are joined.

# Set operators

SET operators provide another method of joining tables. They can also be helpful in combining results from more than one table when complex selection criteria are included in the query. Moreover, they can be much easier to understand than self-joins and many outer join operations.

**Tip:** SET operations do not change or remove rows in any of the tables. A new table can be created from the results of a SET operation using the CREATE TABLE AS statement discussed in Chapter 6, “Creating and Managing Tables and Views.”

There are several SET operators available through PROC SQL including UNION, OUTER UNION, EXCEPT, and INTERSECT. The nature of the merge operation differs depending on the SET operator used. The SELECT expressions are often referred to as table expressions because each provides results or rowsets from a table based on one or more criteria.

**Tip:** Table joins may be included in one or more of the SELECT expressions used in conjunction with SET operators. The joins are processed first and the resulting rowsets passed to the SET operation. The SET operation next connects these rowsets to generate the result set.
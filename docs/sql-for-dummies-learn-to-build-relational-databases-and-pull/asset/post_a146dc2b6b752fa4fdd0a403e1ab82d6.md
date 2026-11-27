
fielding percentages are recorded. Outfielders, of course, don't have a won/lost record, a saves record, or a number of other stats that pertain only to pitching. You can still perform a UNION that takes data from the OUTFIELDER table and from the PITCHER table to give you some overall information about defensive skill:

```
SELECT *
FROM OUTFIELDER
UNION CORRESPONDING
(FirstName, LastName, Putouts, Errors, FieldPct)
SELECT *
FROM PITCHER ;
```

The result table holds the first and last names of all the outfielders and pitchers, along with the putouts, errors, and fielding percentage of each player. As with the simple UNION, duplicates are eliminated. Thus, if a player spent some time in the outfield and also pitched in one or more games, the UNION CORRESPONDING operation loses some of his statistics. To avoid this problem, use UNION ALL CORRESPONDING.

![](img/53aa434bb0522d8a751315156b105fa3_261_0.png)

Each column name in the list following the CORRESPONDING keyword must be a name that exists in both union-joined tables. If you omit this list of names, an implicit list of all names that appear in both tables is used. But this implicit list of names may change when new columns are added to one or both tables. Therefore you're better off explicitly listing the column names than you are if you omit them.

## INTERSECT

The UNION operation produces a result table containing all rows that appear in any of the source tables. If you want only rows that appear in all the source tables, you can use the INTERSECT operation, which is the SQL implementation of relational algebra's intersect operation. I illustrate INTERSECT by returning to the fantasy world in which Bob Turley was traded to the Dodgers in midseason:

| FirstName | LastName | CompleteGames |
|---|---|---|
| Sal | Maglie | 11 |
| Don | Newcombe | 9 |
| Sandy | Koufax | 13 |
| Don | Drysdale | 12 |
| Bob | Turley | 8 |

```
SELECT * FROM AMERICAN;
```

| FIRST_NAME | LAST_NAME | COMPLETE_GAMES |
|---|---|---|
| Whitey | Ford | 12 |
| Don | Larson | 10 |
| Bob | Turley | 8 |
| Allie | Reynolds | 14 |

Only rows that appear in all source tables show up in the INTERSECT operation's result table:

```
SELECT *
FROM NATIONAL
INTERSECT
SELECT *
FROM AMERICAN;
```

| FirstName | LastName | CompleteGames |
|---|---|---|
| Bob | Turley | 8 |

The result table tells you that Bob Turley was the only pitcher to throw the same number of complete games in both leagues (a rather obscure distinction for old Bullet Bob). **Note:** As was the case with UNION, INTERSECT DISTINCT produces the same result as the INTERSECT operator used alone. In this example, only one of the identical rows featuring Bob Turley is returned.

![](img/53aa434bb0522d8a751315156b105fa3_262_0.png)

The ALL and CORRESPONDING keywords function in an INTERSECT operation the same way they do in a UNION operation. If you use ALL, duplicates are retained in the result table. If you use CORRESPONDING, the intersected tables don't need to be union-compatible, although the corresponding columns must have matching types and lengths.

Here's what you get with INTERSECT ALL:

```
SELECT *
FROM NATIONAL
INTERSECT ALL
SELECT *
FROM AMERICAN;
```

| FirstName | LastName | CompleteGames |
|---|---|---|
| Bob | Turley | 8 |
| Bob | Turley | 8 |

Consider another example: A municipality keeps track of the cell phones carried by police officers, firefighters, street sweepers, and other city employees. A database table called PHONES contains data on all phones in active use. Another table named OUT, with an identical structure, contains data on all phones that have been taken out of service. No phones should ever exist in both tables. With an `INTERSECT` operation, you can test to see whether such an unwanted duplication has occurred:

```
SELECT *
FROM PHONES
INTERSECT CORRESPONDING (PhoneID)
SELECT *
FROM OUT ;
```

![](img/53aa434bb0522d8a751315156b105fa3_263_0.png)

If this operation gives you a result table containing any rows at all, you know you have a problem. You should investigate any `PhoneID` entries that appear in the result table. The corresponding phone is either active or out of service; it can't be both. After you detect the problem, you can perform a `DELETE` operation on one of the two tables to restore database integrity.

## EXCEPT

The `UNION` operation acts on two source tables and returns all rows that appear in either table. The `INTERSECT` operation returns all rows that appear in both the first and the second tables. In contrast, the `EXCEPT` (or `EXCEPT DISTINCT`) operation returns all rows that appear in the first table but that `do not` also appear in the second table.

Returning to the municipal phone database example (see the "INTERSECT" section, earlier in this chapter), say that a group of phones that had been declared out of service and returned to the vendor for repairs have now been fixed and placed back into service. The PHONES table was updated to reflect the returned phones, but the returned phones were not removed from the OUT table as they should have been. You can display the `PhoneID` numbers of the phones in the OUT table, with the reactivated ones eliminated, using an `EXCEPT` operation:

```
SELECT *
FROM OUT
EXCEPT CORRESPONDING (PhoneID)
SELECT *
FROM PHONES ;
```

This query returns all the rows in the OUT table whose `PhoneID` is not also present in the PHONES table.

## Join Operators

The UNION, INTERSECT, and EXCEPT operators are valuable in multitable databases that contain union-compatible tables. In many cases, however, you want to draw data from multiple tables that have very little in common. Joins are powerful relational operators that combine data from multiple tables into a single result table. The source tables may have little (or even nothing) in common with each other.

SQL supports a number of types of joins. The best one to choose in a given situation depends on the result you're trying to achieve. The following sections give you the details.

### Basic join

Any multitable query is a type of join. The source tables are joined in the sense that the result table includes information taken from all the source tables. The simplest join is a two-table SELECT that has no WHERE clause qualifiers: Every row of the first table is joined to every row of the second table. The result table is the Cartesian product of the two source tables. The number of rows in the result table is equal to the number of rows in the first source table multiplied by the number of rows in the second source table.

For example, imagine that you're the personnel manager for a company and that part of your job is to maintain employee records. Most employee data, such as home address and telephone number, is not particularly sensitive. But some data, such as current salary, should be available only to authorized personnel. To maintain security of the sensitive information, keep it in a separate table that is password protected. Consider the following pair of tables:

| EMPLOYEE | COMPENSATION |
| :--- | :--- |
| EmpID | Employ |
| FName | Salary |
| LName | Bonus |
| City | |
| Phone | |

Fill the tables with some sample data:

| EmpID | FName | LName | City | Phone |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Whitey | Ford | Orange | 555-1001 |
| 2 | Don | Larson | Newark | 555-3221 |
| 3 | Sal | Maglie | Nutley | 555-6905 |
| 4 | Bob | Turley | Passaic | 555-8908 |

| Employ | Salary | Bonus |
|---|---|---|
| 1 | 33000 | 10000 |
| 2 | 18000 | 2000 |
| 3 | 24000 | 5000 |
| 4 | 22000 | 7000 |

Create a virtual result table with the following query:

```
SELECT *
FROM EMPLOYEE, COMPENSATION ;
```

Here's what the query produces:

| EmpID | FName | LName | City | Phone | Employ | Salary | Bonus |
|---|---|---|---|---|---|---|---|
| 1 | Whitey | Ford | Orange | 555-1001 | 1 | 33000 | 10000 |
| 1 | Whitey | Ford | Orange | 555-1001 | 2 | 18000 | 2000 |
| 1 | Whitey | Ford | Orange | 555-1001 | 3 | 24000 | 5000 |
| 1 | Whitey | Ford | Orange | 555-1001 | 4 | 22000 | 7000 |
| 2 | Don | Larson | Newark | 555-3221 | 1 | 33000 | 10000 |
| 2 | Don | Larson | Newark | 555-3221 | 2 | 18000 | 2000 |
| 2 | Don | Larson | Newark | 555-3221 | 3 | 24000 | 5000 |
| 2 | Don | Larson | Newark | 555-3221 | 4 | 22000 | 7000 |
| 3 | Sal | Maglie | Nutley | 555-6905 | 1 | 33000 | 10000 |
| 3 | Sal | Maglie | Nutley | 555-6905 | 2 | 18000 | 2000 |
| 3 | Sal | Maglie | Nutley | 555-6905 | 3 | 24000 | 5000 |
| 3 | Sal | Maglie | Nutley | 555-6905 | 4 | 22000 | 7000 |
| 4 | Bob | Turley | Passaic | 555-8908 | 1 | 33000 | 10000 |
| 4 | Bob | Turley | Passaic | 555-8908 | 2 | 18000 | 2000 |
| 4 | Bob | Turley | Passaic | 555-8908 | 3 | 24000 | 5000 |
| 4 | Bob | Turley | Passaic | 555-8908 | 4 | 22000 | 7000 |

The result table, which is the Cartesian product of the EMPLOYEE and Compensation tables, contains considerable redundancy. Furthermore, it doesn't make much sense. It combines every row of EMPLOYEE with every row of COMPENSATION. The only rows that convey meaningful information are those in which the EmpID number that came from EMPLOYEE matches the Employ number that came from COMPENSATION. In those rows, an employee's name and address are associated with his or her compensation.

When you're trying to get useful information out of a multitable database, the Cartesian product produced by a basic join is almost never what you want, but it's almost always the first step toward what you want. By applying constraints to the JOIN with a WHERE clause, you can filter out the unwanted rows. The following section explains how to filter the stuff you don't need to see.

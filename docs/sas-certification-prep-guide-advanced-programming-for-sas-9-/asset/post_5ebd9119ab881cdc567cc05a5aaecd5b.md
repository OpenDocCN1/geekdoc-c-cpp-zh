
## Points to Remember

- Do not use a RUN statement with the SQL procedure.
- Do not end a clause with a semicolon unless it is the last clause in the statement.
- When you join multiple tables, be sure to specify columns that have matching data values in the WHERE clause.
- To end the SQL procedure, you can submit another PROC step, a DATA step, or a QUIT statement.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

1. Which of the clauses in the PROC SQL program below is written incorrectly?

```sql
proc sql;
select style sqfeet bedrooms
from choice.houses
where sqfeet ge 800;
```

a. SELECT
b. FROM
c. WHERE
d. both a and c

2. How many statements does the program below contain?

```sql
proc sql;
select grapes,oranges,
grapes + oranges as sumsales
from sales.produce
order by sumsales;
```

a. two
b. three
c. four
d. five

3. Complete the following PROC SQL query to select the columns Address and SqFeet from the table List.Size and to select Price from the table List.Price. (Only the Address column appears in both tables.)

```sql
proc sql;
________________________________
where size.address = price.address;
from list.size,list.price;
```

a. select address,sqfeet,price
b. select size.address,sqfeet,price
c. select price.address,sqfeet,price
d. either b or c

4. Which of the clauses below correctly sorts rows by the values of the columns Price and SqFeet?
a. order price, sqfeet
b. order by price,sqfeet
c. sort by price sqfeet
d. sort price sqfeet

5. Which clause below specifies that the two tables Produce and Hardware be queried? Both tables are located in a library to which the libref Sales has been assigned.
a. select sales.produce.sales.hardware
b. from sales.produce sales.hardware
c. from sales.produce,sales.hardware
d. where sales.produce, sales.hardware

6. Complete the SELECT clause below to create a new column named Profit by subtracting the values of the column Cost from those of the column Price.
select fruit,cost,price,
a. Profit-price-cost
b. price-cost as Profit
c. profit-price-cost
d. Profit as price-cost

7. What happens if you use a GROUP BY clause in a PROC SQL step without a summary function?
a. The step does not execute.
b. The first numeric column is summed by default.
c. The GROUP BY clause is changed to an ORDER BY clause.
d. The step executes but does not group or sort data.

8. If you specify a CREATE TABLE statement in your PROC SQL step,
a. the results of the query are displayed, and a new table is created.
b. a new table is created, but it does not contain any summarization that was specified in the PROC SQL step.
c. a new table is created, but no report is displayed.
d. results are grouped by the value of the summarized column.

9. Which statement is true regarding the use of the PROC SQL step to query data that is stored in two or more tables?
a. When you join multiple tables, the tables must contain a common column.
b. You must specify the table from which you want each column to be read.
c. The tables that are being joined must be from the same type of data source.
d. If two tables that are being joined contain a same-named column, then you must specify the table from which you want the column to be read.

10. Which clause in the following program is incorrect?

```sql
proc sql;
   select sex,mean(weight) as avgweight
   from company.employees, company.health
   where employees.id=health.id
   group by sex;
```

a. SELECT
b. FROM
c. WHERE
d. GROUP BY

# Chapter 2 Performing Advanced Queries Using PROC SQL

| Section | Page |
|---------|------|
| Overview | 29 |
| Introduction | 29 |
| Objectives | 30 |
| Prerequisites | 30 |
| Viewing SELECT Statement Syntax | 30 |
| Displaying All Columns | 31 |
| Using SELECT * | 31 |
| Using the FEEDBACK Option | 31 |
| Limiting the Number of Rows Displayed | 32 |
| Overview | 32 |
| Example | 32 |
| Eliminating Duplicate Rows from Output | 33 |
| Example | 33 |
| Subsetting Rows by Using Conditional Operators | 35 |
| Overview | 35 |
| Using Operators in PROC SQL | 35 |
| Using the BETWEEN-AND Operator to Select within a Range of Values | 36 |
| Using the CONTAINS or Question Mark (?) Operator to Select a String | 37 |
| Example | 38 |
| Using the IN Operator to Select Values from a List | 38 |
| Using the IS MISSING or IS NULL Operator to Select Missing Values | 39 |
| Example | 39 |
| Using the LIKE Operator to Select a Pattern | 40 |
| Specifying a Pattern | 40 |
| Example | 41 |
| Using the Sounds-Like (=*) Operator to Select a Spelling Variation | 42 |
| Subsetting Rows by Using Calculated Values | 42 |
| Understanding How PROC SQL Processes Calculated Columns | 42 |
| Using the Keyword CALCULATED | 43 |
| Enhancing Query Output | 45 |
| Overview | 45 |
| Specifying Column Formats and Labels | 46 |
| Specifying Titles and Footnotes | 47 |
| Adding a Character Constant to Output | 48 |
| Summarizing and Grouping Data | 51 |
| Overview | 51 |
| Number of Arguments and Summary Function Processing | 51 |
| Groups and Summary Function Processing | 52 |
| SELECT Clause Columns and Summary Function Processing | 52 |
| Using a Summary Function with a Single Argument (Column) | 53 |
| Using a Summary Function with Multiple Arguments (Columns) | 54 |
| Using a Summary Function without a GROUP BY Clause | 54 |
| Using a Summary Function with Columns Outside of the Function | 55 |
| Using a Summary Function with a GROUP BY Clause | 57 |
| Counting Values by Using the COUNT Summary Function | 58 |
| Counting All Rows | 58 |
| Counting All Non-Missing Values in a Column | 59 |
| Counting All Unique Values in a Column | 60 |
| Selecting Groups by Using the HAVING Clause | 61 |
| Understanding Data Reemerging | 63 |
| Example | 64 |
| Subsetting Data by Using Subqueries | 64 |
| Introducing Subqueries | 64 |
| Types of Subqueries | 65 |
| Subsetting Data by Using Noncorrelated Subqueries | 66 |
| Using Single-Value Noncorrelated Subqueries | 66 |
| Using Multiple-Value Noncorrelated Subqueries | 67 |
| Example | 67 |
| Using Comparisons with Subqueries | 68 |
| Using the ANY Operator | 69 |
| Example | 70 |
| Using the ALL Operator | 71 |
| Example | 72 |
| Subsetting Data by Using Correlated Subqueries | 73 |
| Overview | 73 |
| Example | 73 |
| Using the EXISTS and NOT EXISTS Conditional Operators | 73 |
| Example: Correlated Subquery with NOT EXISTS | 74 |
| Validating Query Syntax | 75 |
| Overview | 75 |
| Using the NOEXEC Option | 75 |
| Using the VALIDATE Keyword | 76 |
| Additional Features | 76 |
| Summary | 77 |
| Contents | 77 |
| Text Summary | 77 |
| Syntax | 79 |
| Sample Programs | 79 |
| Points to Remember | 80 |
| Quiz | 80 |

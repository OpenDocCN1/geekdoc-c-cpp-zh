
**Tip:** When the DISTINCT keyword is used, it is applied to every column on the SELECT clause. Only the unique combinations of the listed columns or expressions will be included in the report. If an asterisk is included on the SELECT clause, only rows that have a complete set of unique values are included.

## PROC SORT versus SELECT DISTINCT

There are several options available in the SORT procedure that eliminate duplicate values from the result set. The SORT procedure's NODUP, NODUPKEY, and NODUPRECS options provide similar functionality to the DISTINCT keyword shown here. However, there are important distinctions among these processes.

PROC SORT overwrites the existing table eliminating the duplicates unless an output table is indicated. Duplicates in the columns specified in the BY statement are identified, and all rows except for the first BY group are eliminated. All of the columns in the original table are kept unless a KEEP or DROP option is added. Alternatively, rows in which all column values are duplicated can be removed.

The PROC SQL SELECT statement with a DISTINCT keyword eliminates the duplicates only from the result set; the table itself remains unchanged. Moreover, the DISTINCT option checks for duplicate values in the specified columns and creates a result set that includes only those columns.

This allows for several queries checking for different duplicate values. In the following example the table is checked for duplicates in the order date (ord_date) and product code (procode) columns. Each of the columns is treated separately although they are part of the same SELECT statement. A count of the unique order dates and book product code values is generated. These counts can then be compared to the total number of entries in each column to quickly determine the number of unique values of each.

```sas
LIBNAME   bluesky 'C:\mydata\bluesky bookstore\';

SELECT    count(distinct ord_date)  'Distinct order dates',
          count(ord_date) 'Total number of order dates',
          count(distinct procode) 'Distinct products',
          count(procode) 'Total number of products'
FROM      bluesky.orders;
```

| Distinct order dates | Total order dates | Distinct products | Total products |
| --- | --- | --- | --- |
| 23 | 40 | 27 | 40 |

SELECT DISTINCT also provides an easy method of incorporating complex manipulation involving more than one table and a check for uniqueness in the same step. Consider the next example. In this query, four tables are joined to determine the categories of books sold by client country. This single SELECT statement merges the four tables using different common columns and retrieves the distinct combinations of country and category. The ability to merge two or more tables, filter or subset the results, and report unique values in a single statement is unique to PROC SQL.

```sas
LIBNAME "C:/mydata/bluesky bookstore";
SELECT DISTINCT address.country, stock.category
FROM   bluesky.client, bluesky.orders,
bluesky.address, bluesky.stock
WHERE  client.clientno = address.clientno
and client.clientno = orders.clientno
and orders.procode = stock.procode
and country ne 'USA';
```

| country | category |
| :--- | :--- |
| Australia | computer |
| Australia | medicine |
| Canada | arts |
| Canada | computer |
| Canada | general |
| Canada | medicine |
| Canada | science |
| France | general |
| France | medicine |
| France | science |
| Germany | arts |
| Germany | engineering |
| Germany | medicine |
| Singapore | engineering |
| Singapore | general |
| Singapore | medicine |
| UK | arts |
| UK | engineering |
| UK | general |
| UK | science |

As an alternative to overwriting the current table, the OUTPUT option of PROC SORT provides an easy method of creating a new table with the results of the sort. To create a new table populated only with unique values from the currency column of the currency table using PROC SQL, a DISTINCT keyword is added to the SELECT clause of the subquery in a CREATE TABLE statement. Compare the equivalent PROC SORT and PROC SQL statements in the following.

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC SORT data=bluesky.currency out=new_table(keep=currency) NODUPKEY;
     by currency;
RUN;

* The following PROC SQL statement performs the same task;

LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC SQL;

CREATE TABLE new_table
     AS   SELECT DISTINCT currency
          FROM bluesky.currency;

QUIT;
```

**Tip:** A subquery is an SQL statement within another SQL statement. In the above example, the SELECT statement is a subquery because it is part of the CREATE TABLE statement. Subqueries are commonly used in WHERE clauses of SELECT statements. More information on subqueries is found in Chapter 5, “Working with Two or More Tables.”

**Tip:** More details on the CREATE TABLE statement are provided in Chapter 6, “Creating and Managing Tables and Views.” Table joins are covered in Chapter 5, “Working with Two or More Tables.”

## Column modifiers—labels and formatting

The use of column labels and formats can greatly improve reports generated through the SQL procedure. One or both of these column modifiers can be applied to each column or expression in a SELECT clause. They can also be specified for columns or expressions for which an alias has been defined.

### Formats

Standard and custom user-defined SAS formatting can be applied to any column in a SELECT clause. The keyword FORMAT must precede the format specification.

In the next example, formats for three of the columns and expressions in the SELECT clause have been specified. A WHERE clause has been added to the query limiting the report to the arts category books currently stocked by the Bluesky Publishing Company.

```sas
LIBNAME   bluesky 'C:\mydata\bluesky bookstore';

TITLE1     'Report of value of Art Books in Stock';
TITLE2     'Bluesky Publishing Company';

SELECT       title FORMAT= $40.,
             stock,
             price FORMAT= dollar10.2,
             stock*price as totprice FORMAT= dollar12.2
FROM         bluesky.stock
WHERE        category = 'arts'
ORDER        by totprice;
```

| Report of value of Art Books in Stock | | | |
| --- | --- | --- | --- |
| | Bluesky Publishing Company | | |
| | | | |
| title | stock | price | totprice |
| The Ultimate Philosophy | 100 | $9.50 | $950.00 |
| Democracy in America | 55 | $36.00 | $1,980.00 |
| The Underground Economy | 1000 | $14.50 | $14,500.00 |
| Decorative Arts | 1500 | $16.95 | $25,425.00 |

**Tip:** A report title can be specified in a TITLE statement. These titles remain in effect until a new TITLE statement is issued. There are many more reporting options available through ODS. Information on ODS is provided in Chapter 2, “Working with PROC SQL,” and Chapter 8, “PROC SQL Enhancements in Version 9.”

The rules that apply to the application of a format to a column or expression are as follows:

- The FORMAT keyword must precede the format specification.
- An optional equal sign (=) may be specified after the FORMAT keyword for clarity.
- All SAS standard formats and user-defined formats created in PROC FORMAT are available. Information on SAS formats is included in the *SAS Language: Reference: Dictionary*; PROC FORMAT is covered in the *Base SAS Procedures Guide*.

PROC FORMAT can be used to associate formats with columns listed in a SELECT clause in the same way they are used in Base SAS. However, PROC SQL does not acknowledge formats in either the GROUP BY or ORDER BY clauses.

In the next example PROC FORMAT is used to associate a book category for specified product code ranges.

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

PROC FORMAT;
value $category
    'science'='General Science'
    'engineering'='Engineering'
    'arts' = 'General Arts'
    'medicine' = 'Medicine'
    'computer' = 'Information Technology'
    'general' = 'General Interest'
;

PROC SQL;
SELECT    distinct category "Category" format= $category.
FROM      bluesky.stock;
```

| Category |
| --- |
| General Arts |
| Information Technology |
| Engineering |
| General Interest |
| Medicine |
| General Science |

**Tip:** Formats defined using PROC FORMAT can be included in a SELECT statement to modify the appearance of column values. However, the original data value is used for sorting and grouping in ORDER BY and GROUP BY statements. To use a format value in the ORDER BY or GROUP BY statements, consider using the CASE expression to generate a new variable.


be performed on integers, dates, and strings, in either ascending or descending order. The default order is ascending. Without specifying an order, results display in the order they appear in the table.

You can pick and choose which records you want to return using WHERE clauses to test for the validity of conditions. Comparison or logical operators are used in WHERE clauses, and sometimes both types are used for compound statements. Selecting records from multiple tables within one statement is as advanced as it gets because JOINs require good planning to produce correct results. Common types of JOINs are INNER JOIN, LEFT JOIN, and RIGHT JOIN, although MySQL supports a few other kinds of JOINs. You also learned that you can use subqueries instead of JOINs when working with multiple tables.

The UPDATE and REPLACE statements modify existing data in your MySQL tables. UPDATE is good for changing values in specific columns and for changing values in multiple records based on specific conditions. REPLACE is a variation of INSERT that deletes and then reinserts a record with a matching primary key. Be careful when using UPDATE or REPLACE to change values in a column because failure to add a condition results in the given column being updated throughout all records in the table.

The DELETE statement removes whole records from tables. This also makes it dangerous, so be sure you give DELETE privileges only to users who can handle the responsibility. You can specify conditions when using DELETE so that records are removed only if a particular expression in a WHERE clause is true. Also, you can delete smaller sets of records in your table using a LIMIT clause. If you have an exceptionally large table, deleting portions is less resource-intensive than deleting each record in a huge table.

You were introduced to MySQL functions that perform actions on strings, dates, and times. If you have strings in MySQL that you want to concatenate or for which you want to count characters, you can use functions such as CONCAT(), CONCAT_WS(), and LENGTH(). To pad or remove padding from strings, use RPAD(), LPAD(), TRIM(), LTRIM(), and RTRIM() to get just the strings you want. You can also find the location of a string within another string, or return a part of a given string using the LOCATE(), SUBSTRING(), LEFT(), and RIGHT() functions. Functions such as LCASE(), UCASE(), REPEAT(), and REPLACE() also return variations of the original strings.

MySQL's built-in date and time functions can definitely take some of the load off your application by internally formatting dates and times and performing the date and time arithmetic. The formatting options used for the DATE_FORMAT() function provide a simple method to produce a custom display string from any sort of date field. The DATE_ADD() and DATE_SUB() functions and their numerous available interval types help you determine dates and times in the past or future. In addition, functions such as DAY(), WEEK(), MONTH(), and YEAR() prove useful for extracting parts of dates for use in WHERE or ORDER BY clauses.

## Q&A

Q. What characters can I use to name my tables and fields, and what is the character limit?

A. The maximum length of database, table, and field names is 64 characters. Any character you can use in a directory name or filename, you can use in database and table names, except the slash (/) and period (.) characters. These limitations are in place because MySQL creates directories and files in your file system, which correspond to database and table names. No character limitations (besides length) apply in field names.

Q. Can I use multiple functions in one statement, such as making a concatenated string all uppercase?

A. Sure. Just be mindful of your opening and closing parentheses. This example shows how to uppercase the concatenated first and last names from the master name table:

```
SELECT UCASE(CONCAT_WS(' ', firstname, lastname)) FROM master_name;
```

The result would be something like this:

| UCASE(CONCAT_WS(' ', firstname, lastname)) |
|---|
| JOHN SMITH |
| JANE SMITH |
| JIMBO JONES |
| ANDY SMITH |
| CHRIS JONES |
| ANNA BELL |
| JIMMY CARR |
| ALBERT SMITH |
| JOHN DOE |

9 rows in set (0.00 sec)

If you want to uppercase just the last name, use this:

```
SELECT CONCAT_WS(' ', firstname, UCASE(lastname)) FROM master_name;
```

The result would be something like this:

| CONCAT_WS(' ', firstname, UCASE(lastname)) |
|---|
| John SMITH |
| Jane SMITH |
| Jimbo JONES |
| Andy SMITH |
| Chris JONES |
| Anna BELL |
| Jimmy CARR |
| Albert SMITH |
| John DOE |

9 rows in set (0.00 sec)

## Workshop

The Workshop is designed to help you review what you've learned and begin putting your knowledge into practice.

## Quiz

- 1. The Integer 56678685 could be which data type(s)?
- 2. How would you define a field that could contain only the following strings: apple, pear, banana, cherry?
- 3. What would be the LIMIT clauses for selecting the first 25 records of a table? Then the next 25?
- 4. How do you formulate a string comparison using LIKE to match first names of John or Joseph?
- 5. How do you explicitly refer to a field called id in a table called table1?
- 6. Write a SQL query that joins two tables, orders and items_ordered, each of which has a primary key of order_id. From the orders table, select the following fields: order_name and order_date. From the items_ordered table, select the item_description field.
- 7. Write a SQL query to find the starting position of the substring "grape" in the string "applepearbananagrape".
- 8. Write a query that selects the last five characters from the string "applepearbananagrape".

## Answers

- 1. MEDIUMINT, INT, or BIGINT
- 2. ENUM ('apple', 'pear', 'banana', 'cherry')
- or
- SET ('apple', 'pear', 'banana', 'cherry')
- 3. LIMIT 0, 25 and LIMIT 25, 25
- 4. LIKE 'Jo%'
- 5. Use table1.id instead of id in your query.
- 6. SELECT orders.order_name, orders.order_date, items_ordered.item_description FROM orders LEFT JOIN items_ordered ON orders.order_id = items_ordered.id;
- 7. SELECT LOCATE('grape', 'applepearbananagrape');
- 8. SELECT RIGHT('applepearbananagrape', 5);

## Exercises

- Take the time to create some sample tables and practice using basic INSERT statements and SELECT queries.

## CHAPTER 18

### Interacting with MySQL Using PHP

### What You'll Learn In This Chapter:

- How to connect to MySQL using PHP
- How to insert and select data through PHP scripts

Now that you have learned the basics of PHP and the basics of working with MySQL, you are ready to make the two interact. Think of PHP as a conduit to MySQL: The statements and queries you learned to use in the previous chapter are the same statements and queries that you send to MySQL in this chapter, only this time you send them with PHP. Putting these two pieces together will help form a solid foundation for dynamic applications.

## MySQL or MySQLi?

If you are returning to PHP from working with it years earlier, you might have used the mysql_* extension and its family of functions.

However, since the release of MySQL 4.1.3 (well over a decade ago), the database system includes functionality necessitating new communications methods in PHP, which are now encompassed in the mysql_* family of functions. A mention of the old extension is still warranted, however, because you are still likely to find code examples all over the Internet that use the mysql extension instead of mysqli.

All code in this chapter, and throughout the rest of this book, uses the mysqli extension for interacting with MySQL using PHP. For more information, see the PHP Manual chapter titled “MySQL Improved Extension,” at http://www.php.net/mysqli.

## Connecting to MySQL with PHP

To successfully use PHP functions to communicate with MySQL, you must have MySQL running at a location to which your web server can connect (not necessarily the same machine as your web server). You also must have created a user (with a password), and you must know the name

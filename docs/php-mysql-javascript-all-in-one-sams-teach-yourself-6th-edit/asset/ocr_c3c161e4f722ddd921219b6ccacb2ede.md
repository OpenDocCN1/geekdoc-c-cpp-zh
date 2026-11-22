# NOTE

The outer statement of a subquery can be SELECT, INSERT, UPDATE, DELETE, as well as more advanced statements not addressed in this book (e.g. SET and DO).

The subquery must always appear in parentheses—no exceptions!

When you use subqueries, the WHERE portion of the outer statement does not have to use the = comparison operator. In addition to =, you can use any of the basic comparison operators as well as keywords such as IN, which you’ll see in a moment.

The following example uses a subquery to obtain records from users in the master_name table who have an email address in the email table:

```
SELECT firstname, lastname FROM master_name
WHERE name_id IN (SELECT name_id FROM email);
```

The results of this query may look something like this:

| firstname | lastname |
|---|---|
| Jane | Smith |
| Anna | Bell |
| John | Doe |

3 rows in set (0.00 sec)

For a more detailed discussion of subqueries, including limitations, see the “Subqueries” section of the MySQL Manual at http://dev.mysql.com/doc/refman/5.7/en/subqueries.html.

# Using the UPDATE Statement to Modify Records

UPDATE is the SQL statement used to modify the contents of one or more columns in an existing record or set of records. The most basic UPDATE syntax looks like this:

```
UPDATE table_name
SET column1='new value',
    column2='new value2'
[WHERE some_condition_is_true]
```

The guidelines for updating a record are similar to those used when inserting a record: The data you’re entering must be appropriate to the data type of the field, and you must enclose your strings in single or double quotes, escaping where necessary.
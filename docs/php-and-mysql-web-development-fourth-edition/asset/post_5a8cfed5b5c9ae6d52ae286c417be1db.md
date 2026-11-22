
Column names are not case sensitive in MySQL, so the following queries all retrieve the same information:

```
SELECT name, student_id FROM student;
SELECT NAME, STUDENT_ID FROM student;
SELECT NaMe, StUdEnT_iD FROM student;
```

On the other hand, database and table names might be case sensitive. It depends on the filesystem used on the server host and on how MySQL is configured. Windows filenames are not case sensitive, so a server running on Windows does not treat database and table names as case sensitive. On Unix systems, filenames generally are case sensitive, so a server would treat database and table names as case sensitive. An exception to this occurs under Mac OS X, which offers both HFS+ and UFS filesystems. HFS+ is the default, and it uses case-insensitive filenames.

If you want to have MySQL treat database and table names as not case sensitive, you can configure the server that way. See Section 11.2.5, “Operating System Constraints on Database Object Names.”

## 1.4.9.1 Specifying Retrieval Criteria

To restrict the set of rows retrieved by the SELECT statement, use a WHERE clause that specifies criteria for selecting rows. You can select rows by looking for column values that satisfy various criteria, and you can look for different types of values. For example, you can search for certain numeric values:

```
mysql> SELECT * FROM score WHERE score > 95;
```

| student_id | event_id | score |
|---|---|---|
| 5 | 3 | 97 |
| 18 | 3 | 96 |
| 1 | 6 | 100 |
| 5 | 6 | 97 |
| 11 | 6 | 98 |
| 16 | 6 | 98 |

You can look for string values containing character data. For the default character set and collation (sort order), string comparisons are not case sensitive:

```
mysql> SELECT last_name, first_name FROM president
-> WHERE last_name='ROOSEVELT';
```

| last_name | first_name |
|---|---|
| Roosevelt | Theodore |
| Roosevelt | Franklin D. |

```
mysql> SELECT last_name, first_name FROM president
-> WHERE last_name='roosevelt';
```

| last_name | first_name |
|-----------|------------|
| Roosevelt | Theodore   |
| Roosevelt | Franklin D.|

You can look for dates:

```
mysql> SELECT last_name, first_name, birth FROM president
-> WHERE birth < '1750-1-1';
```

| last_name | first_name | birth      |
|-----------|------------|------------|
| Washington| George     | 1732-02-22 |
| Adams     | John       | 1735-10-30 |
| Jefferson | Thomas     | 1743-04-13 |

It's also possible to search for combinations of values:

```
mysql> SELECT last_name, first_name, birth, state FROM president
-> WHERE birth < '1750-1-1' AND (state='VA' OR state='MA');
```

| last_name | first_name | birth      | state |
|-----------|------------|------------|-------|
| Washington| George     | 1732-02-22 | VA    |
| Adams     | John       | 1735-10-30 | MA    |
| Jefferson | Thomas     | 1743-04-13 | VA    |

Expressions in WHERE clauses can use arithmetic operators (Table 1.1), comparison operators (Table 1.2), and logical operators (Table 1.3). You can also use parentheses to group parts of an expression. Operations can be performed using constants, table columns, and function calls. We will have occasion to use several of MySQL's functions in statements throughout this tutorial, but there are far too many to show here. See Appendix C, "Operator and Function Reference," for a complete list.

**Table 1.1 Arithmetic Operators**

| Operator | Meaning |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| DIV | Integer division |
| % | Modulo (remainder after division) |

**Table 1.2 Comparison Operators**

| Operator | Meaning |
|---|---|
| < | Less than |
| <= | Less than or equal to |
| = | Equal to |
| <=> | Equal to (works even for NULL values) |
| <> or != | Not equal to |
| >= | Greater than or equal to |
| > | Greater than |

**Table 1.3 Logical Operators**

| Operator | Meaning |
|---|---|
| AND | Logical AND |
| OR | Logical OR |
| XOR | Logical exclusive-OR |
| NOT | Logical negation |

When you're formulating a statement that requires logical operators, take care not to confuse the meaning of the logical AND operator with the way we use “and” in everyday speech. Suppose that you want to find “presidents born in Virginia and presidents born in Massachusetts.” That condition is phrased using “and,” which seems to imply that you’d write the statement as follows:

```
mysql> SELECT last_name, first_name, state FROM president
-> WHERE state='VA' AND state='MA';
Empty set (0.36 sec)
```

It's clear from the empty result that the statement didn't work. Why not? Because what the statement really means is "Select presidents who were born both in Virginia and in Massachusetts," which makes no sense. In English, you might express the statement using "and," but in SQL, you connect the two conditions with OR:

```
mysql> SELECT last_name, first_name, state FROM president
-> WHERE state='VA' OR state='MA';
```

| last_name | first_name | state |
|---|---|---|
| Washington | George | VA |
| Adams | John | MA |
| Jefferson | Thomas | VA |
| Madison | James | VA |
| Monroe | James | VA |
| Adams | John Quincy | MA |
| Harrison | William H. | VA |
| Tyler | John | VA |
| Taylor | Zachary | VA |
| Wilson | Woodrow | VA |
| Kennedy | John F. | MA |
| Bush | George H.W. | MA |

This disjunction between natural language and SQL is something to be aware of, not just when formulating your own queries, but also when you write queries for other people. It's best to listen carefully as they describe what they want to retrieve, but you don't necessarily want to transcribe their descriptions into SQL using the same logical operators. For the example just described, the proper English equivalent for the query is "Select presidents who were born either in Virginia or in Massachusetts."

You might find it easier to use the IN() operator when formulating queries like this, where you're looking for any of several values. The preceding query can be rewritten using IN() like this:

```
SELECT last_name, first_name, state FROM president
WHERE state IN('VA', 'MA');
```

IN() is especially convenient when you're comparing a column to a large number of values.

## 1.4.9.2 The NULL Value

The NULL value is special. It means "no value" or "unknown value," so you can't compare it to known values the way you can compare two known values to each other. If you attempt to use NULL with the usual arithmetic comparison operators, the result is undefined:

```
mysql> SELECT NULL < 0, NULL = 0, NULL <> 0, NULL > 0;
```

| NULL < 0 | NULL = 0 | NULL <> 0 | NULL > 0 |
|---|---|---|---|
| NULL | NULL | NULL | NULL |

In fact, you can't even compare NULL to itself because the result of comparing two unknown values cannot be determined:

```
mysql> SELECT NULL = NULL, NULL <> NULL;
```

| NULL = NULL | NULL <> NULL |
|---|---|
| NULL | NULL |

To perform searches for NULL values, you must use a special syntax. Instead of using =, <>, or != to test for equality or inequality, use IS NULL or IS NOT NULL. For example, presidents who are still living have their death dates represented as NULL in the president table. To find them, use the following query:

```
mysql> SELECT last_name, first_name FROM president WHERE death IS NULL;
```

| last_name | first_name |
|---|---|
| Carter | James E. |
| Bush | George H.W. |
| Clinton | William J. |
| Bush | George W. |

To find non-NULL values, use IS NOT NULL. This query finds names that have a suffix part:

```
mysql> SELECT last_name, first_name, suffix
-> FROM president WHERE suffix IS NOT NULL;
```

| last_name | first_name | suffix |
|---|---|---|
| Carter | James E. | Jr. |

The MySQL-specific <=> comparison operator is true even for NULL-to-NULL comparisons. The preceding two queries can be rewritten to use this operator as follows:

```
SELECT last_name, first_name FROM president WHERE death <=> NULL;
SELECT last_name, first_name, suffix
FROM president WHERE NOT (suffix <=> NULL);
```

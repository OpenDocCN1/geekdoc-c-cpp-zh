two fields to form a new string. The following examples are by no means a complete library of MySQL string-related functions, but are some interesting and commonly used functions. For more, see the MySQL Manual at http://dev.mysql.com/doc/refman/5.7/en/string-functions.html.

# # Length and Concatenation Functions

The group of length and concatenation functions focuses on the length of strings and concatenating strings together. Length-related functions include LENGTH(), OCTET_LENGTH(), CHAR_LENGTH(), and CHARACTER_LENGTH(), which do almost the same thing: count characters in a string.

```
SELECT LENGTH('This is cool!');
```

The result is this:

| LENGTH('This is cool!') |
|-------------------------|
| 13                      |

1 row in set (0.00 sec)

The fun begins with the CONCAT() function, which concatenates two or more strings:

```
SELECT CONCAT('My', 'S', 'QL');
```

This query results in the following:

| CONCAT('My', 'S', 'QL') |
|-------------------------|
| MySQL                   |

1 row in set (0.00 sec)

Imagine using this function with a table containing names, split into firstname and lastname fields. Instead of using two strings, use two field names to concatenate the firstname and the lastname fields. By concatenating the fields, you reduce the lines of code necessary to achieve the same result in your application:

```
SELECT CONCAT(firstname, lastname) FROM master_name;
```

This query results in the following:

| CONCAT(firstname, lastname) |
|-----------------------------|
| JohnSmith                   |
| JaneSmith                   |
| JimboJones                  |
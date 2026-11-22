This query results in the following, with the whitespace clearly stripped:

```
| LTRIM( '   stringstring' ) |
+--------------------------+
| stringstring             |
+--------------------------+
1 row in set (0.00 sec)
```

You may have padded strings to trim if the string is coming out of a fixed-width field and either doesn't need to carry along the additional padding or is being inserted into a varchar or other non-fixed-width field. If your strings are padded with a character besides whitespace, use the TRIM() function to name the characters you want to remove. For example, to remove the leading X characters from the string XXXneedleXXX, use

```
SELECT TRIM(LEADING 'X' FROM 'XXXneedleXXX');
```

Here is the result of this query:

```
+---------------------------------+
| TRIM(LEADING 'X' FROM 'XXXneedleXXX') |
+---------------------------------+
| needleXXX                       |
+---------------------------------+
1 row in set (0.00 sec)
```

You can use TRAILING to remove the characters from the end of the string:

```
SELECT TRIM(TRAILING 'X' FROM 'XXXneedleXXX');
```

The results of this query are as follows:

```
+---------------------------------+
| TRIM(TRAILING 'X' FROM 'XXXneedleXXX') |
+---------------------------------+
| XXXneedle                       |
+---------------------------------+
1 row in set (0.00 sec)
```

If neither LEADING nor TRAILING is indicated, both are assumed:

```
SELECT TRIM('X' FROM 'XXXneedleXXX');
```

This query results in this:

```
+-----------------------+
| TRIM('X' FROM 'XXXneedleXXX') |
+-----------------------+
| needle                |
+-----------------------+
1 row in set (0.00 sec)
```
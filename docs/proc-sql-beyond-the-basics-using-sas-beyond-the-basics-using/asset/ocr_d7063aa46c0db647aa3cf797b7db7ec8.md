# Finding the Occurrence of a Pattern with INDEX

To find the occurrence of a pattern, the INDEX function can be used. Frequently, requirements call for a column to be searched using a specific character string. The INDEX function can be used in the SQL procedure to search for patterns in a character string. The character string is searched from left to right for the first occurrence of the specified value. If the desired string is found, the column position of the first character is returned. Otherwise, a value of zero (0) is returned. The following arguments are used to search for patterns in a column: the character column or expression, and the character string to search for. To find all products with the characters “phone” in the product name (PRODNAME) column, the following code can be specified:

# SQL Code

```
PROC SQL;
   SELECT PRODNUM,
          PRODNAME,
          PRODTYPE
   FROM PRODUCTS
   WHERE INDEX(PRODNAME, 'phone') > 0;
QUIT;
```

# SAS Log Results

```
PROC SQL;
   SELECT PRODNUM,
          PRODNAME,
          PRODTYPE
   FROM PRODUCTS
   WHERE INDEX(PRODNAME, 'phone') > 0;
NOTE: No rows were selected.
QUIT;
```

# Analysis

As in the DATA step, no rows were selected because the search is case sensitive and “phone” is specified as all lowercase characters.

# Changing the Case in a String

SAS provides two functions that enable you to change the case of a string’s characters: LOWCASE and UPCASE. The LOWCASE function converts all of the characters in a string or expression to lowercase characters. The UPCASE function converts all of the characters in a string or expression to uppercase characters.

Getting back to the previous example, the results of the search were negative even though the character string “phone” appeared multiple times in more than one row. In order to make this search recognize all the possible lower- and uppercase variations of the word “phone,” the search criteria in the WHERE clause could be made “smarter” by combining an UPCASE function with the INDEX function as follows.
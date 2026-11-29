```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
* The names data set would contain only those clients whose first name begins with A;
```

```
DATA names;
SET bluesky.client;
IF cont_fst = 'A';
RUN;
* The following substring function would give the same results;
```

```
PROC SQL;
SELECT *
FROM bluesky.client
WHERE SUBSTR(cont_fst,1,1) = 'A';
```

**Tip:** A new substring function, SUBSTRN was introduced in SAS 9. It handles nonpositive and missing length and position values differently than its predecessor, the SUBSTR function. The SUBSTR function continues to be available. More information on the features introduced in Version 9 is included in Chapter 8, “PROC SQL Enhancements in Version 9.”

# Logical (Boolean) operators

Logical or Boolean operators can be used to link a series of conditions together. There are two main operators, AND and OR, and each of these operators can be combined with a NOT operator. The operator symbols and their mnemonic equivalents are shown in the following table:

| Symbol | Mnemonic equivalent |
| :--- | :--- |
| & | AND |
| \|, \|\| | OR |
| !, ! | NOT |
| ^ | NOT |
| ~ | NOT |

![](bbox=[0.57, 0.74, 0.86, 0.88])

These operators cause an expression to evaluate to TRUE or FALSE. When the AND operator is used to join two conditions, both conditions must be TRUE for that observation or row to be included in the report.
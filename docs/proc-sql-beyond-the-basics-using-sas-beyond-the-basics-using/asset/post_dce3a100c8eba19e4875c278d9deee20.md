
## Results

| Custnum | Prodnum | Units | Unitcost | Total |
|---|---|---|---|---|
| 501 | 5004 | 1 | $299.00 | $299.00 |
| 1101 | 2200 | 3 | $130.00 | $390.00 |
| 901 | 5004 | 2 | $299.00 | $598.00 |
| 101 | 5004 | 2 | $299.00 | $598.00 |
| 901 | 5001 | 2 | $299.00 | $598.00 |
| 201 | 5001 | 2 | $299.00 | $598.00 |
| 1301 | 5002 | 2 | $399.00 | $798.00 |
| 201 | 2102 | 5 | $175.00 | $875.00 |
| 801 | 2102 | 5 | $175.00 | $875.00 |
| 501 | 5001 | 3 | $299.00 | $897.00 |
| 701 | 5004 | 3 | $299.00 | $897.00 |
| 401 | 5004 | 3 | $299.00 | $897.00 |
| 1301 | 5001 | 3 | $299.00 | $897.00 |
| 101 | 5003 | 3 | $299.00 | $897.00 |
| 1401 | 2102 | 7 | $175.00 | $1,225.00 |
| 301 | 2102 | 8 | $175.00 | $1,400.00 |
| 501 | 5003 | 5 | $299.00 | $1,495.00 |
| 1301 | 5003 | 5 | $299.00 | $1,495.00 |
| 501 | 2102 | 9 | $175.00 | $1,575.00 |
| 101 | 2102 | 9 | $175.00 | $1,575.00 |
| 1101 | 2102 | 9 | $175.00 | $1,575.00 |
| 201 | 5002 | 4 | $399.00 | $1,596.00 |
| 701 | 5002 | 4 | $399.00 | $1,596.00 |
| 301 | 5001 | 6 | $299.00 | $1,794.00 |
| 201 | 5001 | 6 | $299.00 | $1,794.00 |
| 201 | 5001 | 6 | $299.00 | $1,794.00 |
| 1301 | 2102 | 11 | $175.00 | $1,925.00 |
| 401 | 5002 | 5 | $399.00 | $1,995.00 |
| 901 | 5002 | 5 | $399.00 | $1,995.00 |
| 101 | 5001 | 7 | $299.00 | $2,093.00 |
| 401 | 5003 | 7 | $299.00 | $2,093.00 |
| 501 | 2102 | 12 | $175.00 | $2,100.00 |
| 901 | 5003 | 8 | $299.00 | $2,392.00 |
| 701 | 5003 | 8 | $299.00 | $2,392.00 |
| 201 | 5003 | 9 | $299.00 | $2,691.00 |
| 901 | 5001 | 9 | $299.00 | $2,691.00 |
| 1701 | 1110 | 1 | $3,200.00 | $3,200.00 |
| 701 | 5001 | 11 | $299.00 | $3,289.00 |
| 401 | 5001 | 11 | $299.00 | $3,289.00 |
| 701 | 1110 | 2 | $3,200.00 | $6,400.00 |
| 701 | 1700 | 2 | $3,400.00 | $6,800.00 |
| 901 | 1700 | 2 | $3,400.00 | $6,800.00 |
| 1101 | 1700 | 2 | $3,400.00 | $6,800.00 |
| 901 | 1200 | 3 | $3,300.00 | $9,900.00 |
| 101 | 1200 | 3 | $3,300.00 | $9,900.00 |
| 701 | 1200 | 3 | $3,300.00 | $9,900.00 |
| 201 | 1700 | 3 | $3,400.00 | $10,200.00 |
| 401 | 1700 | 3 | $3,400.00 | $10,200.00 |
| 1301 | 1700 | 3 | $3,400.00 | $10,200.00 |
| 501 | 1700 | 4 | $3,400.00 | $13,600.00 |
| 1801 | 1700 | 4 | $3,400.00 | $13,600.00 |
| 901 | 1110 | 5 | $3,200.00 | $16,000.00 |
| 1001 | 1700 | 5 | $3,400.00 | $17,000.00 |
| 101 | 1700 | 5 | $3,400.00 | $17,000.00 |
| 401 | 1200 | 6 | $3,300.00 | $19,800.00 |
| 1601 | 1700 | 7 | $3,400.00 | $23,800.00 |
| 1201 | 1200 | 8 | $3,300.00 | $26,400.00 |

## SQL Keywords

SQL provides three keywords: AS, DISTINCT, and UNIQUE to perform specific operations on the results. Each will be presented in order as follows.

### Creating Column Aliases

In situations where data is computed using system functions, statistical functions, or arithmetic operations, a column name or header can be left blank. To prevent this from occurring, users may specify the AS keyword to provide a name to the column or heading itself along with formatting directions. The next example illustrates using the AS keyword to prevent the name for the computed column from being assigned a temporary column name similar to _TEMAxxx. The name assigned with the AS keyword is also used as the column header on output, as shown below.

### SQL Code

```
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST * 0.80 AS Discount_Price FORMAT=DOLLAR9.2
FROM PRODUCTS
ORDER BY 3;
QUIT;
```

### Results

| Product Name | Product Type | Discount_Price |
|---|---|---|
| Analog Cell Phone | Phone | $28.00 |
| Office Phone | Phone | $104.00 |
| Digital Cell Phone | Phone | $140.00 |
| Spreadsheet Software | Software | $239.20 |
| Graphics Software | Software | $239.20 |
| Wordprocessor Software | Software | $239.20 |
| Database Software | Software | $319.20 |
| Dream Machine | Workstation | $2,560.00 |
| Business Machine | Workstation | $2,640.00 |
| Travel Laptop | Laptop | $2,720.00 |

### Finding Duplicate Values

In some situations, several rows in a table may contain identical or duplicate column values. To select only one of each identical or duplicate values, SAS supports and processes the DISTINCT and UNIQUE keywords the same and without any noticeable performance differences. On another note, the ANSI standards support the DISTINCT keyword as the keyword of choice with SELECT statements enabling greater code portability to other databases. The DISTINCT keyword can be used in the SELECT statement as follows.

### SQL Code

```
PROC SQL;
SELECT DISTINCT MANUNUM
FROM INVENTORY;
QUIT;
```

### Results

| Manufacturer Number |
|---|
| 111 |
| 170 |
| 500 |
| 600 |

### Finding Unique Values

In some situations, several rows in a table will contain identical column values. To select each of these duplicate values only once, the UNIQUE keyword can be used in the SELECT statement.

### SQL Code

```
PROC SQL;
SELECT UNIQUE MANUNUM
FROM INVENTORY;
QUIT;
```

### Results

| Manufacturer Number |
|---|
| 111 |
| 170 |
| 500 |
| 600 |

## SQL Operators and Functions

SQL programmers have a number of ways to accomplish their objectives, particularly when the goal is to retrieve and work with data. The SELECT statement is an extremely powerful statement in the SQL language. Its syntax can be somewhat complex because of the number of ways that columns, tables, operators, functions, and predicates can be combined into executable statements.

There are several types of operators and functions in PROC SQL:

- comparison operators
- logical operators
- arithmetic operators
- character string operators
- summary functions
- predicates

Operators and functions provide value-added features for PROC SQL programmers. Each will be presented below.

### Comparison Operators

Comparison operators are used in the SQL procedure to compare one character or numeric value to another. As in the DATA step, SQL comparison operators, mnemonics, and their descriptions appear in the following table.

| SAS Operator | Mnemonic Operators | Description |
|---|---|---|
| = | EQ | Equal to |
| ^= or ~= | NE | Not equal to |
| < | LT | Less than |
| <= | LE | Less than or equal to |
| > | GT | Greater than |
| >= | GE | Greater than or equal to |

Suppose you want to select only those products from the PRODUCTS table that cost more than $300.00. The example illustrates the use of the greater than sign (>) in a WHERE clause to select products meeting the condition.

### SQL Code

```
PROC SQL;
   SELECT PRODTYPE,
          PRODCOST
FROM PRODUCTS
WHERE PRODCOST > 300;
QUIT;
```

### Results

| Product Name | Product Type | Product Cost |
| :--- | :--- | :--- |
| Dream Machine | Workstation | $3,200.00 |
| Business Machine | Workstation | $3,300.00 |
| Travel Laptop | Laptop | $3,400.00 |
| Database Software | Software | $399.00 |

PROC SQL also supports the use of truncated string comparison operators. These operators work by first truncating the longer string to the same length as the shorter string, and then perform the specified comparison. The result of using any of the comparison operators has no permanent affect on the strings themselves. The list of truncated string comparison operators and their meanings appear below.

| Truncated String Comparison Operator | Description |
| :--- | :--- |
| EQT | Equal to |
| GTT | Greater than |
| LTT | Less than |
| GET | Greater than or equal to |
| LET | Less than or equal to |
| NET | Not equal to |

### Logical Operators

Logical operators are used to connect two or more expressions together in a WHERE or HAVING clause. The available logical operators consist of AND, OR, and NOT. Suppose you want to select only those software products that cost more than $300.00. The example illustrates how the AND operator is used to ensure that both conditions are true.

### SQL Code

```
PROC SQL;
SELECT PRODNAME,
       PRODTYPE,
       PRODCOST
FROM PRODUCTS
WHERE PRODTYPE = 'Software' AND
      PRODCOST > 300;
```

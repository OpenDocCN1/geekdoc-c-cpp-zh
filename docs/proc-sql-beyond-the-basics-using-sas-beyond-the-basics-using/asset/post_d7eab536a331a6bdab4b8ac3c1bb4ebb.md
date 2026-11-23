
### Table 1.14: INVENTORY TABLE

| Obs | prodnum | invqty | ordate | invcst | manunum |
|---|---|---|---|---|---|
| 1 | 1110 | 20 | 09/01/2000 | $45,000.00 | 111 |
| 2 | 1700 | 10 | 08/15/2000 | $28,000.00 | 170 |
| 3 | 5001 | 5 | 08/15/2000 | $1,000.00 | 500 |
| 4 | 5002 | 3 | 08/15/2000 | $900.00 | 500 |
| 5 | 5003 | 10 | 08/15/2000 | $2,000.00 | 500 |
| 6 | 5004 | 20 | 09/01/2000 | $1,400.00 | 500 |
| 7 | 5001 | 2 | 09/01/2000 | $1,200.00 | 600 |
| | | | | | N = 7 |

### Table 1.15: INVOICE Table

| Obs | invnum | manunum | custnum | invqty | invprice | prodnum |
|---|---|---|---|---|---|---|
| 1 | 1001 | 500 | 201 | 5 | $1,495.00 | 5001 |
| 2 | 1002 | 600 | 1301 | 2 | $1,598.00 | 6001 |
| 3 | 1003 | 210 | 101 | 7 | $245.00 | 2101 |
| 4 | 1004 | 111 | 501 | 3 | $9,600.00 | 1110 |
| 5 | 1005 | 500 | 801 | 2 | $798.00 | 5002 |
| 6 | 1006 | 500 | 901 | 4 | $396.00 | 6000 |
| 7 | 1007 | 500 | 401 | 7 | $23,100.00 | 1200 |
| | | | | | | N = 7 |

### Table 1.16: MANUFACTURERS Table

| Obs | manunum | manuname | manucity | manustat |
|---|---|---|---|---|
| 1 | 111 | Cupid Computer | Houston | TX |
| 2 | 210 | Global Comm Corp | San Diego | CA |
| 3 | 600 | World Internet Corp | Miami | FL |
| 4 | 120 | Storage Devices Inc | San Mateo | CA |
| 5 | 500 | KPL Enterprises | San Diego | CA |
| 6 | 700 | San Diego PC Planet | San Diego | CA |
| | | | N = 6 | |

### Table 1.17: PRODUCTS Table

| Obs | prodnum | prodname | manunum | prodtype | prodcost |
|---|---|---|---|---|---|
| 1 | 1110 | Dream Machine | 111 | Workstation | $3,200.00 |
| 2 | 1200 | Business Machine | 120 | Workstation | $3,300.00 |
| 3 | 1700 | Travel Laptop | 170 | Laptop | $3,400.00 |
| 4 | 2101 | Analog Cell Phone | 210 | Phone | $35.00 |
| 5 | 2102 | Digital Cell Phone | 210 | Phone | $175.00 |
| 6 | 2200 | Office Phone | 220 | Phone | $130.00 |
| 7 | 5001 | Spreadsheet Software | 500 | Software | $299.00 |
| 8 | 5002 | Database Software | 500 | Software | $399.00 |
| 9 | 5003 | Wordprocessor Software | 500 | Software | $299.00 |
| 11 | 5004 | Graphics Software | 500 | Software | $299.00 |
| | | | N = 10 | |

### Table 1.18: PURCHASES Table

| Obs | custnum | prodnum | units | unitcost |
|---|---|---|---|---|
| 1 | 1701 | 1110 | 1 | $3,200.00 |
| 2 | 101 | 5001 | 7 | $299.00 |
| 3 | 701 | 5001 | 11 | $299.00 |
| 4 | 701 | 5003 | 8 | $299.00 |
| 5 | 701 | 5002 | 4 | $399.00 |
| 6 | 701 | 5004 | 3 | $299.00 |
| 7 | 701 | 1700 | 2 | $3,400.00 |
| 8 | 701 | 1200 | 3 | $3,300.00 |
| 9 | 701 | 1110 | 2 | $3,200.00 |
| 10 | 1301 | 5001 | 3 | $299.00 |
| 11 | 1301 | 5003 | 5 | $299.00 |
| 12 | 1301 | 5002 | 2 | $399.00 |
| 13 | 901 | 1700 | 2 | $3,400.00 |
| 14 | 901 | 1200 | 3 | $3,300.00 |
| 15 | 901 | 1110 | 5 | $3,200.00 |
| 16 | 901 | 5001 | 9 | $299.00 |
| 17 | 901 | 5002 | 5 | $399.00 |
| 18 | 901 | 5003 | 8 | $299.00 |
| 19 | 901 | 5004 | 2 | $299.00 |
| 20 | 401 | 5001 | 11 | $299.00 |
| 21 | 401 | 5002 | 5 | $399.00 |
| 22 | 401 | 5003 | 7 | $299.00 |
| 23 | 401 | 5004 | 3 | $299.00 |
| 24 | 401 | 1700 | 3 | $3,400.00 |
| 25 | 401 | 1200 | 6 | $3,300.00 |
| 26 | 201 | 5001 | 6 | $299.00 |
| 27 | 201 | 5001 | 6 | $299.00 |
| 28 | 201 | 5003 | 9 | $299.00 |
| 29 | 201 | 5002 | 4 | $399.00 |
| 30 | 201 | 1700 | 3 | $3,400.00 |
| 31 | 901 | 5001 | 2 | $299.00 |
| 32 | 201 | 5001 | 2 | $299.00 |
| 33 | 201 | 2102 | 5 | $175.00 |
| 34 | 1101 | 2102 | 9 | $175.00 |
| 35 | 1301 | 2102 | 11 | $175.00 |
| 36 | 1401 | 2102 | 7 | $175.00 |
| 37 | 801 | 2102 | 5 | $175.00 |
| 38 | 501 | 2102 | 12 | $175.00 |
| 39 | 301 | 2102 | 8 | $175.00 |
| 40 | 1101 | 2200 | 3 | $130.00 |
| 41 | 101 | 2102 | 9 | $175.00 |
| 42 | 101 | 5003 | 3 | $299.00 |
| 43 | 101 | 5004 | 2 | $299.00 |
| 44 | 101 | 1200 | 3 | $3,300.00 |
| 45 | 101 | 1700 | 5 | $3,400.00 |
| 46 | 1301 | 1700 | 3 | $3,400.00 |
| 47 | 1601 | 1700 | 7 | $3,400.00 |
| 48 | 1801 | 1700 | 4 | $3,400.00 |
| 49 | 1001 | 1700 | 5 | $3,400.00 |
| 50 | 1101 | 1700 | 2 | $3,400.00 |
| 51 | 1201 | 1200 | 8 | $3,300.00 |
| 52 | 501 | 5001 | 3 | $299.00 |
| 53 | 501 | 5003 | 5 | $299.00 |
| 54 | 501 | 5004 | 1 | $299.00 |
| 55 | 501 | 1700 | 4 | $3,400.00 |
| 56 | 301 | 5001 | 6 | $299.00 |
| 57 | 501 | 2102 | 9 | $175.00 |
| N = 57 | | | | |

## Summary

- 1. Good database design often improves the relative ease by which tables can be created and populated in a relational database and can be implemented into any database (see the “Conceptual View” section).
- 2. SQL was designed to work with sets of data and accesses a data structure known as a table or a “virtual” table, known as a view (see the “Table Definitions” section).
- 3. Achieving optimal design of a database means that the database contains little or no redundant information in two or more of its tables. This means that good database design calls for little or no replication of data (see the “Redundant Information” section).
- 4. Good database design avoids data redundancy, update anomalies, costly or inefficient processing, coding complexities, complex logical relationships, long application development times, and/or excessive storage requirements (see the “Normalization” section).
- 5. Design decisions made in one phase may involve making one or more tradeoffs in another phase (see the “Normalization” section).
- 6. A database in third normal form (3NF) is defined as a column that is dependent on the key, the whole key, and nothing but the key (see the “Normalization” section).

## Chapter 2: Working with Data in PROC SQL

- Introduction .................................... 24
- Overview of Data Types ........................ 24
  - Numeric Data .............................. 24
  - Date and Time Column Definitions .......... 27
  - Character Data ............................ 28
  - Missing Values and NULL ................... 28
  - Arithmetic and Missing Data ............... 29
  - SQL Keywords .............................. 32
- SQL Operators and Functions ................... 35
  - Comparison Operators ...................... 35
  - Logical Operators ......................... 36
  - Arithmetic Operators ...................... 38
  - Character String Operators and Functions .. 40
  - Summarizing Data .......................... 58
  - Predicates ................................ 62
- Dictionary Tables ............................. 72
  - Dictionary Tables and Metadata ............ 72
  - Displaying Dictionary Table Definitions ... 74
  - Dictionary Table Column Names ............. 75
  - Accessing a Dictionary Table's Contents ... 78
- Summary ....................................... 89

## Introduction

PROC SQL is essentially a database language as opposed to a procedural or computational language. In addition to having two data types available in the SAS implementation of SQL, numerous extensions including operators, functions, and predicates are available to PROC SQL programmers.

## Overview of Data Types

The purpose of a database is to store data. A database contains one or more tables (and other components). Tables consist of columns and rows of data. In the SAS implementation of SQL, the available data types are limited to only two possibilities:

- numeric
- character

## Numeric Data

The SAS implementation of SQL provides programmers with numerous arithmetic, statistical, and summary functions. It offers one numeric data type to represent numeric data. Columns defined as a numeric data type with the NUMERIC or NUM column definition are assigned a default length of 8 bytes, even if the column is created with a numeric length of less than 8 bytes. This provides the greatest degree of precision allowed by SAS software. In the example, a table called PURCHASES is created consisting of four numeric columns. The resulting table contains no rows of data, as illustrated by the SAS log results. For more information about the CREATE TABLE statement, see Chapter 5, “Creating, Populating, and Deleting Tables.”

### SQL Code

```
PROC SQL;
CREATE TABLE PURCHASES
(CUSTNUM NUM,
PRODNUM NUM,
UNITS NUM,
UNITCOST NUM(8,2));
QUIT;
```

### SAS Log Results

```
PROC SQL;
CREATE TABLE PURCHASES
(CUSTNUM NUM,
PRODNUM NUM,
UNITS NUM,
UNITCOST NUM(8,2));
NOTE: Table PURCHASES created, with 0 rows and 4 columns.
QUIT;
```

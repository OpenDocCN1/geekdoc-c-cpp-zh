
```
ERROR 22-322: Syntax error, expecting one of the following: ;, ', !!,
&, *, **, +, -, /, AND, ESCAPE, EXCEPT, GROUP, HAVING, INTERSECT, OR,
ORDER, OUTER, UNION, |, ||.
ERROR 200-322: The symbol is not recognized and will be ignored.
QUIT;
```

## Corrective Action

A subquery must conform to valid syntax rules. To correct this problem, a right parenthesis must be added at the beginning of the second SELECT statement immediately after the IN clause.

## ERROR 22-322: expecting one of the following: a name, (, '', AS, ON

## Problem Description

In the next example, the syntax error identifies a WHERE clause that is being used in a left outer join. Although the SQL procedure permits an optional WHERE clause to be specified in the outer join syntax, an ON clause must be specified as well.

## Code and Error

```
PROC SQL;
SELECT prodname, prodtype,
       products.manunum, inventqty
FROM PRODUCTS LEFT JOIN INVENTORY
WHERE products.manunum =
------
22
76
ERROR 22-322: Syntax error, expecting one of the following: a name, (,
' , '', AS, ON
ERROR 76-322: Syntax error, statement will be ignored.
inventory.manunum;
QUIT;
```

## Corrective Action

To correct this problem and to conform to valid outer join syntax requirements, specify an ON clause before an optional WHERE clause that is used to subset joined results.

## ERROR 180-322: Statement is not valid or it is used out of proper order

## Problem Description

In the next example, the syntax error identifies the UNION statement as being invalid or used out of proper order. Under further inspection, it is clear that one of two problems exists. The SQL procedure code consists of two separate queries with an invalid UNION operator specified, or a misplaced semicolon appears at the end of the first SELECT query.

## Code and Error

```
PROC SQL;
SELECT *
FROM products
WHERE prodcost < 300.00;
UNION
-----
180
ERROR 180-322: Statement is not valid or it is used out of proper order.
SELECT *
FROM products
WHERE protype = 'Workstation';
QUIT;
```

## Corrective Action

To correct this problem and conform to valid rules of syntax for a UNION operation, remove the semicolon after the first SELECT query.

## ERROR 73-322: Expecting an AS

## Problem Description

In the next example, the syntax error identifies a missing AS keyword in the CREATE VIEW statement and highlights the view's SELECT statement. If the AS keyword is not specified, the CREATE VIEW step is not executed and the view is not created.

## Code and Error

```
PROC SQL;
CREATE VIEW WORKSTATION_PRODUCTS_VIEW
    SELECT PRODNUM, PRODNAME, PRODTYPE, PRODCOST
    -----
    73
ERROR 73-322: Expecting an AS.
FROM PRODUCTS
WHERE UPCASE(PRODTYPE)="WORKSTATION";
QUIT;
```

## Corrective Action

To correct the problem, add the AS keyword in the CREATE VIEW statement to follow valid syntax rules and define the view's query.

## Summary

- 1. The objective of the debugging process is to identify, classify, fix, and verify a problem in a PROC SQL step, program, or application as quickly and easily as possible (see "The Debugging Process" section).
- 2. Usage errors can cause the SAS System to stop processing, produce warnings, or produce unexpected results (see the "Types of Problems" section).
- 3. PROC SQL provides numerous troubleshooting and debugging capabilities for the practitioner (see the "Troubleshooting and Debugging Techniques" section).
- 4. PROC SQL options provide effective troubleshooting and debugging techniques for resolving coding problems (see the "Documented PROC SQL Options and Statements" section).
- 5. Several useful, but nonproduction, PROC SQL options are available for troubleshooting and debugging (see the "Undocumented PROC SQL Options" section).

## Chapter 10: Tuning for Performance and Efficiency

- Introduction ........................ 351
- Understanding Performance Tuning........... 352
- Sorting and Performance ................... 352
- User-Specified Sorting (SORTPGM= System Options)........ 353
- Automatic Sorting ....................... 353
- Grouping and Performance ................ 354
- Splitting Tables ........................ 354
- Indexes and Performance.................. 354
- Reviewing CONTENTS Output and System Messages ............ 355
- Optimizing WHERE Clause Processing with Indexes ............ 358
- Constructing Efficient Logic Conditions................... 359
- Avoiding UNIONs ......................... 361
- Summary ............................... 365

## Introduction

A book on PROC SQL would not be complete without some discussion of query optimization and performance. Enabling a query to run efficiently involves writing code that can take advantage of the PROC SQL query optimizer. Because PROC SQL is designed to handle a variety of processes while accommodating small to large database environments, this chapter presents a number of query tuning strategies, techniques, and options to help you to write more efficient PROC SQL code. In this chapter, you will find tips and suggestions to help identify areas where a query's inefficiencies might exist and to conduct the tuning process to achieve the best performance possible.

## Understanding Performance Tuning

Performance tuning is the process of improving the way a program operates. It involves taking a program and seeing what can be done to improve performance in an intelligent, controlled manner. As you might imagine, a tuned program is one that gets the most from the existing hardware and software environment.

Performance tuning involves measuring, evaluating, and modifying a program until it uses the minimum amount of computer resources to complete its execution. The biggest problem with the tuning process is that it is sometimes difficult to determine the amount of computer resources that a program uses. Complicating matters further, adequate and complete information about resource utilization is often unavailable. In fact, no simple formula exists to determine how efficiently a program runs. Often the only way to assess whether a program is running efficiently is to evaluate its performance under varying conditions, such as during interactive use or during shortages of specific resources including memory and storage.

Performance issues might be difficult to identify. It is possible to have a program that operates without any apparent problem, but does not perform as efficiently as it could. In fact, a program might perform well in one environment and poorly in another. Take, for example, an organization that has a shortage of Direct Access Storage Device (DASD). A program that uses excessive amounts of this resource might be deemed a poor performer under these circumstances. But if the same program were run in an environment that had adequate levels of DASD, it might not be suspected or tagged as a poor performer. This distinction demonstrates the subjectivity that is frequently used to determine how a program performs and how it is linked to the specific needs (related to resource issues) that an organization has at any point in time.

## Sorting and Performance

Sorting data in the SQL procedure, as in other parts of SAS, involves CPU and memory-intensive operations. When the table size is large, and CPU and/or memory resources are in short supply or simply not available, the number of sorts in programs must be minimized. You can minimize problems by understanding your query's requirements and remembering a few simple guidelines.

Performance bottlenecks can occur if sorts are performed on disk as opposed to in memory because processing on disk is typically slower than processing in memory. The most logical and efficient place to perform a sort is in memory. If the sort requires more space than can fit in available memory, the sort must be performed on disk. The objective is to determine how much space a sort will require as well as where the sort will be performed before the sort is executed.

The performance of a sort is most influenced by the number of rows selected in a query. To reduce the row count, select specific parts of a table for processing rather than selecting the entire table. Another performance consideration is to reduce the number of columns that are specified in an ORDER BY clause. The technique of concatenating two or more columns as opposed to specifying each column individually can be used. Finally, sort performance can be influenced by the size of the columns that

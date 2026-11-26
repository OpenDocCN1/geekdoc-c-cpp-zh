Programming hash objects in SAS is sounds like a geeky process. A quick review of the statements associated with hash objects shows that the statements look geeky too. Although the items are associated with hashed object programming seem to resemble statements or functions, they are not called statements or functions. Instead they are called methods and they're written in something called dot notation.

If you are reading this book, you probably already know how to write a DATA step. And you may have picked up this book because it's worth your time to learn new ways of processing data in the DATA step. You understand how SAS compiles and executes a DATA step. You know how to apply procedures like SORT, SQL, and FORMAT to structure the data you need to use and to look-up information efficiently.

If you are already skilled SAS programmer and you know how to use SAS procedures effectively, why should you learn how to use hash objects? The answer is that they are amazingly efficient tools for looking up information and joining information from data sets and tables.

Because you already know how SAS processes data, you can quickly learn how to write code that includes hash objects. The methods that define and work with hash objects are used in the DATA step in ways that are familiar to you.

This book shows you how to make hash objects fit into what you already know, and it often compares the hash solution to a solution that uses SAS language and procedures, one that you're likely already familiar with applying. This book introduces you to hash object programming and connects it to concepts you already understand.

If you write lots of SAS programs and use SAS procedures to structure and look up data, then it is worth it to take the time to learn how to use hash objects. Once you become familiar with the syntax, you will find many places where you can use hash objects. You are likely to save processing time and computer processing time when you incorporate hash object programming in your SAS programming toolkit. If you've already used hash objects some, this book offers some examples for techniques that you may not have tried or understood how to use.

The example is this book is complex and are generally organized in order of increasing complexity, by studying an example using a hash object, you will find ways to adapt hash object programming techniques to your own applications.

# Introducing a Simple Hash Object Application

In general, SAS language in SAS DATA step follows a linear, logical process. A typical DATA step processes a SAS data set one observation at a time. It reads a raw data file or record at a time. SAS executes the statements one after the other. While language statements can direct processing to different locations within a DATA step, a DATA step typically starts at the top and proceeds sequentially statement-by-statement to the bottom of the DATA step.

A common SAS programming task is to look up information based on data in the observation currently being processed. Many methods exist in SAS to look up information. Some of these include:

+   - IF-THEN and SELECT statements
+   - referencing elements/arrays
+   - applying formats
+   - merging data sets
+   - joining tables

Some of these methods require more than just a single DATA step PROC step to achieve the lookup.

For example, as shown in the first table in Output 1.1, say you have data set EMPHOURS with hours worked for a group of employees where each employee is identified in each observation solely by employee ID. To compute the total employee payroll, you need the employee's full name. This data is stored in another data set, EMPLOYEES, as shown in the second table in Output 1.1.

Output 1.1: PROC PRINT of EMPHOURS (all 6 observations) and EMPLOYEES (first 20 observations)

| Obs | empid | emhours |
| :--- | :--- | :--- |
| 1 | 64381F | 38.5 |
| 2 | MA047B | 22.0 |
| 3 | VVA9EF | 43.0 |
| 4 | TSG00B | 11.5 |
| 5 | L46885 | 29.0 |
| 6 | EF7WML | 38.0 |

| Obs | empid | empln | empfn | empmi | gender | startdate | empaylevel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 64381F | Ramirez | Danielle | | F | 04/21/1989 | A10 |
| 2 | AM1IME | Thompson | Catherine | D | F | 04/18/1986 | P11a |
| 3 | 064858G | Chang | William | T | M | 07/23/2002 | P11a |
| 4 | MA047B | Garcia | Brenna | X | F | 08/20/1992 | A10 |
| 5 | 000738 | Jones | Brooke | E | F | 08/28/1994 | M11a |
| 6 | 127U88 | Smith | Matthew | I | M | 08/22/1992 | T11b |
| 7 | V0AD8E | Hall | Samuel | B | M | 05/25/2010 | P10 |
| 8 | 1G7Q2B | Parker | Nathaniel | S | M | 08/12/1996 | P10 |
| 9 | VVA9EF | Baker | Cheyenne | C | F | 02/24/1990 | A11a |
| 10 | 01P7LG | Hughes | Alexander | N | M | 08/08/1991 | T11b |
| 11 | Q1A5U | Sanchez | Nathaniel | N | M | 08/23/1998 | T11a |
| 12 | AMFWD | Green | Tyler | I | M | 12/04/1991 | T10 |
| 13 | L187Y | Edwards | Angelica | O | F | 11/18/1991 | M11a |
| 14 | TSG00B | Wille | Heather | T | F | 01/27/1999 | A11a |
| 15 | 23DTW | King | Briana | N | F | 10/08/1992 | T11c |
| 16 | YXOJCT | Scott | Mark | T | M | 01/13/2002 | T11a |
| 17 | EF7WML | Miller | Tyler | J | M | 08/31/1998 | A11c |
| 18 | US3D2J | Brown | Sarah | U | F | 12/11/2000 | T1b |
| 19 | 00AD1B | Jones | Rachel | T | F | 10/11/1999 | P11b |
| 20 | A4G05E | Johnson | Angelica | Z | F | 01/01/1997 | A10 |

Typing a series of IF-THEN or SELECT statements to find an employee's name seems prohibitive, especially if your demographic lookup data set is large. Probably a merge in the DATA step or a PROC SQL join would work to bring the names of the employees based on their employee ID. If you do the merge, both your hours-worked data set and your demographic data set must be concatenated or sorted by employee ID before the DATA step or PROC SQL step can work.

While PROC SQL does not require that you sort your tables before you have PROC SQL join them, the step processes more efficiently if tables are sorted or indexed by the columns that do the join. However, when you use PROC SQL, if you need to do other processing of the table, like calculations, it can be more difficult to code tables statements in SQL than if you wrote SAS language statements in a DATA step. If you add a second SORT step statement to your PROC SQL step or join the PROC SQL step with a DATA step, you have now processed your data twice.
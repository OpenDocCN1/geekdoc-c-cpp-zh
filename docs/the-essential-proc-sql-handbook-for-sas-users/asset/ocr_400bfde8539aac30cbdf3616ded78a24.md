| | | Books ordered by multiple clients - ON clause | |
|---|---|---|---|
| Product | Code | Clients | |
|  | 200345 | 2 | |
|  | 300456 | 3 | |
|  | 300680 | 2 | |
|  | 400100 | 3 | |
|  | 400128 | 2 | |
|  | 400178 | 2 | |
|  | 600125 | 4 | |

Tip: If a self-join is the only join in your query, the WHERE and FROM-ON clauses are more or less the same in terms of readability. You should choose the form with which you are most comfortable.

# Outer joins

An outer join allows rows from one table that do not have a corresponding value in another table to be reported. All of the rows from one table are retrieved together with matching rows from another table. These types of joins require that one or both of the tables be augmented with rows that do not match the other table during processing.

Tip: Outer joins require the same data type in each of the columns used to construct the join. Neither the name, length of character data, nor number of decimal places declared for numeric data types have to match. Remember, the INPUT and PUT functions can be used to convert the data type of a column.

Three forms of outer joins are available: right, left and full outer joins. The left and right keywords refer to the position of a table name relative to the JOIN keyword. Outer joins in the SQL procedure must be constructed using the FROM and ON clauses.

Tip: Outer joins cannot be constructed using the WHERE clause in PROC SQL.

SAS/ACCESS and SQL Pass-Through Facility users: The SQL products associated with many databases support outer join criteria in the WHERE clause. Refer to the documentation relating to your RDBMS for more information.
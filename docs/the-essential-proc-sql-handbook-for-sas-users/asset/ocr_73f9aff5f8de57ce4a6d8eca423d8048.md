+   - SAS formatting options can be applied only to columns listed in the SELECT clause of the outer SELECT statement.

+   - The inner SELECT statement may only include those clauses and options that can be resolved by the RDBMS.

+   - Appendix C, “Information for Database Users,” contains RDBMS specific information for both SAS/ACCESS and SQL Pass-Through Facility users.

# Chapter 4: Functions

# SAS functions and PROC SQL

+   - PROC SQL supports most of the SAS DATA step functions and includes an additional function, COALESCE.

# Single functions

+   - Single functions are applied to the value in the specified column in each record of the table. The COALESCE function is a special function available only in PROC SQL.

# Summary functions

+   - Summary functions return a single value for each group of data specified. If a group is not specified, the function returns one value for all records read from the table. Summary functions are commonly used with GROUP BY clauses.

# Remerging summary function results

+   - SAS will automatically calculate a summary function for a group and merge that single value with each record in a table.

# SAS/ACCESS and SQL Pass-Through Facility users

+   - Not all SAS supported functions are available in inner SQL statements submitted against a database when using the SQL Pass-Through Facility. However, they can be added to the outer SELECT query that acts on the results returned by the RDBMS.
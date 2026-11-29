**Tip:** Review your results carefully if one or more of the columns in your DBMS tables contain NULL values. A DBMS may ignore NULL values when a WHERE clause is processed whereas SAS does not. Refer to the section above on NULL values for more information.

# Passing functions to a DBMS

All ANSI-standard functions, such as MAX, COUNT, and MEAN can be passed to a DBMS directly by SAS. In some cases, SAS can translate a SAS-only function into an equivalent function known to the DBMS. For example, a SAS UPCASE function is translated into an UCASE function in DB2 and an UPPER function in Oracle.

**Tip:** A summary of the ANSI-standard functions versus SAS functions is included earlier in this appendix. For details on functions that can be translated into DBMS-specific functions, refer to the Base SAS documentation for your database.

# Passing joins to a DBMS

Performance can be improved when two or more table joins are processed by a DBMS and only the results are passed to the SAS session. Only those rows in the joined tables that meet the join criteria are returned to the session rather than all rows in each of the tables.

Inner joins between two or more tables residing in a DBMS can be processed by the DBMS. Outer joins, on the other hand, must either support ANSI outer join syntax or meet the conditions described in the table below.

| DBMS | Conditions for outer join |
| --- | --- |
| Informix | Outer joins between only two tables |
| SQL Server and ODBC | Query containing outer joins between two or more tables does not also include inner joins |
| Sybase | Query containing outer joins between two or more tables does not also include a WHERE clause |
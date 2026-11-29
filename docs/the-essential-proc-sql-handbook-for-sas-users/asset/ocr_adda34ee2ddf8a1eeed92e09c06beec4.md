| DIRECT_SQL setting | Effect |
| :--- | :--- |
| NO | SQL joins are not passed to the DBMS; however, other SQL statements can be passed to the DBMS. |
| NONE | All SQL is processed by SAS. |
| NOFUNCTIONS | SAS handles all functions; other operations or clauses in the SQL statement may be passed to the DBMS for processing. |
| NOMULTIOUTJOINS | SAS handles outer joins involving more than 2 tables; outer joins with two tables are passed to the DBMS for processing. |
| NOGENSQL | SAS handles the entire SQL statement. |
| NOWHERE | SAS handles the WHERE clause of the SQL statement; other clauses may be passed to the DBMS for processing. |
| YES | DEFAULT; joins that meet the conditions discussed above are submitted to the DBMS for processing. |

In many cases the DIRECT_SQL setting is used to prevent PROC SQL from attempting to pass queries to a DBMS that cannot be processed by that DBMS. For example, DIRECT_SQL=NOMULTIOUTJOINS might be used to allow outer joins between two tables to be passed to Informix but not outer joins between more than two tables. If you recall from the table preceding the one above, Informix will reject outer joins involving more than two tables.

The DIRECT_SQL option might also be set to NOWHERE if indexes that would improve the performance of a WHERE clause are available locally but not in the database.

# DBINDEX, DBKEY and MULTI_DATASRC_OPT options

If a join cannot be passed to a DBMS for processing, individual queries for each of the tables involved in the join are run by SAS when it processes the join. By default, SAS reads an entire DBMS table before it processes a join between a DBMS table and a SAS data set. For large DBMS tables, the DBKEY, DBINDEX and MULTI_DATASRC_OPT options cause a subset of the DBMS data to be retrieved for the join. As a result, they may improve performance for joins between large DBMS tables and smaller SAS tables.
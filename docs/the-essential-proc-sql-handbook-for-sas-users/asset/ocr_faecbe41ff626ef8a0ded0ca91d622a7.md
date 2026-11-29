| Product Code | Date Ordered | Company |
| :--- | :--- | :--- |
| 200145 | 12APR04 | Chicago State University |
| 400128 | 12APR04 | Chicago State University |
| 200507 | 08APR04 | National University of Singapore |
| 400100 | 11APR03 | University of Adelaide |
| 500238 | 12APR04 | University of Adelaide |
| 300456 | 10APR04 | Heymann's |
| 400128 | 11APR03 | Cosmos 2000 |
| 600489 | 12APR04 | Cosmos 2000 |

**Tip:** The column or expression used to construct the join does not have to be included in the report. In the above example, the client number (clientno) column was used to join the tables, but the company name is included in the report instead of the client number. This technique can also be used to associate formatting labels or other details stored in one table with values or codes in another.

Snowflake and star schemas deployed in data warehouses often translate codes in the fact table with a join to the dimension table. Fact tables hold measures grouped by one or more codes or dimensions. A field description of the code is stored in a dimension table.

In a SAS DATA step, a BY statement used in conjunction with a MERGE statement will produce the same result.

The next example gives a comparable DATA step that will achieve the same equijoin presented above. The processing of these statements differs from the SELECT statement above. The data in each of the tables is first sorted by the join column clientno using PROC SORT. In the DATA step, all rows with the same column number in each table are joined or merged. An IF statement is then used to limit the records in the dataset to those with an order in April.
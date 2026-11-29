| prod | | | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| code | ord_date | | | | | | | | |
| | | invoice | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | 040310-01 | 100345 | 10MAR04 | | | |
| | | | | 030411-01 | 400128 | 11APR03 | | | |
| | | | | 041223-04 | 500116 | 23JUL04 | | | |
| | | | | 040412-03 | 600489 | 12APR04 | | | |

**Tip:** A subquery coupled with an EQUAL operator in a WHERE clause criterion must return a single value. In the above example, only a single Paris customer can be retrieved by the subquery. If the subquery returns more than one value, the following error message will be printed to the SAS log and the query will not be processed:

    ERROR: Subquery evaluated to more than one row.

Although the value returned by the subquery SELECT statement may be a single, specific value, it is often the result of a summary function such as MAX or AVG. Consider how you would generate a report detailing all client orders, which are higher than the average size or dollar amount of all book orders received. A query could be written to first obtain the average book order size and sale amount for the company and those results used to generate the client order report. The set of queries needed to generate the report and the result of each are shown in the next exhibit.

**Step 1: Calculate the average quantity and total sale values from the existing orders.**

```
LTENAME bluesky "C:\mydata\bluesky bookstore\";

SELECT   round(avg(quantity)) "Average Order",
         round (avg(totsale)) "Average Total Sale"
FROM     bluesky.orders;
```

| Average | Average |
| :---: | :---: |
| Order | Total | | Sale |
| | | | |
| | | | 538 | 18770 |
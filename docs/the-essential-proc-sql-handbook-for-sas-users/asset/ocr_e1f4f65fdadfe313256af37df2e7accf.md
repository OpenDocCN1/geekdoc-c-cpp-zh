Tip: The previous example shows a report generated through a SAS remerging operation. If you check the SAS log, you will find a note indicating that remerging has occurred.

> NOTE: The query requires remerging summary statistics back with the original data.

Remerging is executed automatically in situations where two passes are required through a table or view. Summary functions by the specified group, or for the entire table or view are calculated in the first pass and stored. These values are then merged back to the original table or view in the second pass. More information on remerging is included later in this chapter.

The following example shows the inclusion of a single function in a GROUP BY clause. Although the function is correctly written and an identical function is included in the SELECT clause, the results are not as expected. The average quantity and total sale values for each month are repeated for each row in the table that has the corresponding order month. If you compare this report to the original data in the Bluesky Publishing Company partial orders table shown earlier, you will find that the average quantity and total sale values are correct for each month.

```
```text
TITLE1 'Average Monthly quantity sold and total sales';
TITLE2 'Between Jan 1, 2004 and May 31, 2004';

LIBNAME bluesky "C:\mydata\bluesky bookstore";

SELECT month(ord_date) as month "Month" format monthChar.,
       sum(totsale) format= comma10.2 "Total Sale" as total,
       mean(quantity) format= comma10.2 "Avg Quantity" as avgqty
FROM bluesky.orders
WHERE ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY month(ord_date);
```
```
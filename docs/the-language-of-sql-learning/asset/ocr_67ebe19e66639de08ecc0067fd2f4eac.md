```
```sql
SELECT
  ISNULL(State, ' ') AS 'State',
  ISNULL(Channel, ' ') AS 'Channel',
  SUM(SalesAmount) AS 'Sales Amount',
  CASE WHEN GROUPING(State) = 1
            AND GROUPING(Channel) = 1 THEN 'Grand Total'
       WHEN GROUPING(State) = 1
            AND GROUPING(Channel) = 0 THEN 'Channel Subtotal'
       WHEN GROUPING(State) = 0
            AND GROUPING(Channel) = 1 THEN 'State Subtotal'
       ELSE '' END AS 'Subtotal/Total'
FROM SalesSummary
GROUP BY CUBE(State, Channel)
ORDER BY
  CASE
    WHEN GROUPING(State) = 0 AND GROUPING(Channel) = 0 THEN 1
    WHEN GROUPING(State) = 0 AND GROUPING(Channel) = 1 THEN 2
    WHEN GROUPING(State) = 1 AND GROUPING(Channel) = 0 THEN 3
    ELSE 4
  END
```
```

The output is:

| State | Channel | Sales Amount | Subtotal/Total |
|---|---|---|---|
| NY | Retail | 410 | |
| VT | Retail | 90 | |
| NY | Internet | 570 | |
| VT | Internet | 250 | |
| NY | | 980 | State Subtotal |
| VT | | 340 | State Subtotal |
| | Internet | 820 | Channel Subtotal |
| | Retail | 500 | Channel Subtotal |
| | | 1320 | Grand Total |

Let’s pause now to discuss how this output was produced. The first column uses a CASE statement to print the State label only if the row is not for a subtotal or grand total. Similarly, the second column does the same for the Channel label. The third column uses a SUM function to print the sales amount for that row. The fourth column uses a CASE statement to produce the Subtotal/Total label. As you can see, the CASE uses the GROUPING function to determine whether this is a State subtotal, a Channel subtotal, or a grand total. If it’s none of those, SQL prints a blank in that column. The GROUP BY clause uses the CUBE keyword to create subtotals for all of the combinations specified. Finally, we’ve used a CASE statement and the GROUPING function in the ORDER BY clause to make sure that the subtotals appear after the detail rows, and the grand total row appears at the very end.

# Database Differences: MySQL

MySQL doesn't support the CUBE keyword.
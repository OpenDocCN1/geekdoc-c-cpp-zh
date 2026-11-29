# Selecting groups

In the Edit Groups window, select the column or columns to use for the groups. Click the column name, City for this example, in the Available columns list and click the plus arrow to add it to the **Group by** list. Click OK to return to the Query Builder window.

Notice that the name for the summarized column, in this case SUM_OF_AdDollars, does not change. But now the grouping column, City from the AdResults table (t1), appears in the area labeled **Summary Groups** near the bottom of the window. Click **Run** to run the query.

![](bbox=[0.5, 0.136, 0.835, 0.345])

![](bbox=[0.206, 0.359, 0.794, 0.695])

# Results

Here are the results of the query. Notice that the rows for Seattle have a different value for SUM_OF_AdDollars than the rows for Portland. Also the resulting data table is now sorted by the grouping column.

| | City | Month | SUM_of_AdDollars | AdDollars | Bookings |
|---|---|---|---|---|---|
| 8 | Portland | 3 | 3655 | 250 | 17 |
| 9 | Portland | 1 | 3655 | 325 | 25 |
| 10 | Portland | 10 | 3655 | 350 | 24 |
| 11 | Portland | 12 | 3655 | 400 | 33 |
| 12 | Portland | 4 | 3655 | 300 | 18 |
| 13 | Seattle | 7 | 4180 | 150 | 17 |
| 14 | Seattle | 3 | 4180 | 325 | 32 |
| 15 | Seattle | 6 | 4180 | 325 | 18 |
| 16 | Seattle | 1 | 4180 | 250 | 16 |
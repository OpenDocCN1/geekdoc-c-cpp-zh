# Building the advanced filter

In the second window, type the desired filter expression in the text box labeled **Enter a filter.** If you want to use functions in the expression, you can expand the Functions node in the box on the lower right to view all available functions. All the columns in the table, along with the selected columns for the query, are also listed in this box. In this example, the `SUBSTR` function is used to select all rows where the first two characters of the `CustomerID` column from the `Bookings` data table (`t1`) are equal to “DE.” When you are finished building your filter, click **Next** to see a summary of your filter in the third window (not shown), then click **Finish** to return to the Query Builder window.

![](bbox=[0.37, 0.13, 0.83, 0.47])

Your filter will appear on the **Filter Data** tab of the Query Builder. Click **Run** to run the query and view the results.

![](bbox=[0.48, 0.5, 0.83, 0.74])

# Results

Here is the new data table produced after filtering the Bookings data table. Only the rows with a `CustomerID` that starts with the letters “DE” appear in the result.

| | Office | CustomerID | Tour | Travele | Deposit | Deposit_Date |
|---|---|---|---|---|---|---|
| 1 | Portland | DE27 | PS27 | 6 | 75 | 11JUL2011 |
| 2 | Portland | DE31 | FJ12 | 3 | 175 | 25JUL2011 |
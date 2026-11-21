+   3. On the menu, point to **Month**, and then click **End of Month**. The EndOfMonth column is added to the Preview grid.
+   4. Right-click the **EndOfMonth** column heading, and then click **Rename** on the shortcut menu.
+   5. Type **Month** to replace the selected column heading, and then press the **Enter** key. The column is now named Month. See Figure 11-5.

# Figure 11-5 Month column created in the data query

![](bbox=[0.245, 0.255, 0.865, 0.585])

# Grouping Values in a Query

In a query, you can group the data by the values within one of the columns. When you create a grouping, the query editor adds a new column to summarize the numeric values within each group by calculating the

+   * Sum, average, median, minimum, or maximum of the data values
+   * Count of rows within each group
+   * Count of rows with distinct values within each group

Gabriel wants to see the total revenue within each month. You will group the query by the values in the Month column and create a new column containing the sum of the Revenue values within each month.

# To calculate the monthly revenues:

+   1. On the ribbon, click the **Transform** tab, and then in the Table group, click the **Group By** button. The Group By dialog box opens.
+   2. If necessary, click the **Group by** box, and then click **Month**. This will group the values by the dates in the Month column.
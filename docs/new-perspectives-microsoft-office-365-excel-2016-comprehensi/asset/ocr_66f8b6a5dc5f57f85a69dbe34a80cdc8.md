# # Transforming Data with Queries

A data source is not usually organized in the way you need it for your report. As you have seen, you can use the Query Editor to remove columns from the data source. The Query Editor also includes tools to create new columns, group data values, and calculate summary statistics. This capability is particularly useful for large datasets in which analyst is interested in only overall measures and not individual values.

Gabriel has another CSV file that contains daily orders from the past two years from World Rhythm customers. Although Gabriel limited his survey to 93 products from five stores, the file still contains information on more than 14,000 transactions. To make the data a more manageable size, Gabriel wants to see only the monthly totals. You will access this data file now.

+   To write a query to access the Two Year Revenue data source:
+   
+   1. In the Revenue Report workbook, click the **Recent Revenue** sheet tab, and then click cell **A3** if necessary to make it the active cell.
+   
+   2. On the Data tab, in the Get & Transform group, click the **New Query** button.
+   
+   3. Point to **From File**, and then click **From CSV**. The Import Data dialog box opens.
+   
+   4. Click the Two Year Revenue CSV file located in the **Excel11 > Module** folder, and then click the **Import** button. The Query Editor opens and applies the first three steps of the query.
+   
+   The data in the Two Year Revenue file includes 11 columns of data, which is more information than Gabriel needs. You’ll remove all of the columns except the OrderDate and Revenue columns.
+   
+   5. Click the **OrderDate** column heading, hold down the **Ctrl** key, click the **Revenue** column heading, and then release the **Ctrl** key. The two columns are selected in the Preview grid.
+   
+   6. On the Home tab, in the Manage Columns group, click the **Remove Columns** button arrow to open a menu of remove options, and then click **Remove Other Columns**. All of the columns that were not selected are removed. Only the OrderDate and Revenue columns remain in the query.
+   
+   Trouble? If you deleted the selected columns rather than the other columns, delete the last step listed in the Query Settings pane, and then repeat Steps 5 and 6.

> Be sure to click the Remove Columns button arrow, and not the Remove Columns button; otherwise, you will delete the selected columns.

# ## Adding a New Column

You can add columns to a query to display other data. Gabriel wants to know the monthly revenue totals, not the daily revenue totals as is currently displayed in the Preview grid. To do this, you’ll first create a new column named Month to display the date of the last day in each month—that is, 1/31/2016 for January, 2/29/2016 for February, and so forth.

+   To create a new column with the end-of-month dates:
+   
+   1. If necessary, click the **OrderDate** column heading to select only the OrderDate column in the Preview grid.
+   
+   2. On the ribbon, click the **Add Column** tab, and then in the From Date & Time group, click the **Date** button. A menu opens with date options.
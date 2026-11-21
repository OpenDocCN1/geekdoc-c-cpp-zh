+   5. On the Home tab, in the Manage Columns group, click the Remove Columns button arrow, and then click Remove Other Columns. Only the selected columns remain in the query.
+   6. On the Home tab, in the Close group, click the Close & Load button arrow, and then click Close & Load To. The Load To dialog box opens.
+   7. Click the Only Create Connection option button, and then click the Add this data to the Data Model check box.
+   8. Click the Load button. The dialog box closes, and the five rows of data are loaded from the Stores table to the Data Model.

You have added three queries to the Product Report workbook. The last query will retrieve the customer orders data stored in the Two Year Revenue CSV file that you worked with in the previous session. Using the data in this workbook, Gabriel will be able to track when and where each product was purchased in the last two years.

# To create the query for the customer order data:

+   1. On the Data tab, in the Get & Transform group, click the New Query button, point to From File, and then click From CSV. The Import Data dialog box opens.
+   2. Navigate to the Excel11 > Module folder included with your Data Files, click the Two Year Revenue CSV file, and then click the Import button. The file opens in the Query Editor.

Gabriel wants to import the OrderID, OrderDate, StoreID, and CustZipCode columns. However, Power Query has imported the CustZipCode values as numbers, rather than as text so that a zip code like 07920 is retrieved as 7920 with the leading 0 removed. To correct this problem, you'll first remove the step that changed the data types of the data values.

+   3. In the Query Settings pane, in the APPLIED STEPS box, click the delete icon X next to the Changed Type step. The step is removed, and the values in the CustZipCode column are once again treated as text rather than numbers.
+   4. Select the OrderID, OrderDate, StoreID, and CustZipCode columns.
+   5. On the Home tab, in the Manage Columns group, click the Remove Columns button arrow, and then click Remove Other Columns. Only the four selected columns remain in the query.
+   6. Click the OrderDate column header to select that column. Gabriel wants these values to be treated as dates.
+   7. On the ribbon, click the Transform tab. In the Any Column group, click the Data Type button, and then click Date.
+   8. In the Query Settings pane, in the Name box, rename the query as Customer Orders. See Figure 11-18.
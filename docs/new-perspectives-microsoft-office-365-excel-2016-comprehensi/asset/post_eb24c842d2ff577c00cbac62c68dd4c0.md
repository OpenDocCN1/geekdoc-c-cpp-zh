

### Figure 11-15 Two tables related based on a common field

![](img/bfb362756a85d7209eea121a5a434438_717_0.png)

Databases in which tables can be joined through the use of common fields are known as relational databases. Because the tables can be joined through common fields, it is unnecessary to duplicate the same piece of information in multiple tables. For example, the price of a product needs to be entered in only one table rather than in several tables. By removing duplication, relational databases make it easier to manage large datasets and improve data quality and integrity.

## Querying an Access Database

To extract specific information from a database, you use Power Query and the Query Editor. Power Query supports almost all of the popular database applications, including Microsoft Access, SQL Server, Oracle, IBM DB2, and MySQL. You then use the Query Editor to create a query that extracts data from any one table within those databases, or you can create a query that extracts data from several tables.

> TIP
> To use a different database, on the Data tab, in the Get & Transform group, click the New Query button, point to From Other Sources, and then click From ODBC.

Gabriel wants to use the data from the World Rhythm database in another report he is preparing that describes sales of individual products from the World Rhythm stores.

## To connect the Product Report workbook to the World Rhythm database:

- 1. Open the Product workbook located in the Excel11 > Module folder included with your Data Files, and then save the workbook as Product Report in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name and the date.
- 3. Go to the Products Sold by Store worksheet.
- 4. On the ribbon, click the Data tab.
- 5. In the Get & Transform group, click the New Query button, point to From Database, and then click From Microsoft Access Database. The Import Data dialog box opens.
- 6. Navigate to the Excel11 > Module folder included with your Data Files, click the World Rhythm database file, and click the Import button. Excel connects to the database, and the Navigator dialog box opens, listing all of the tables in the database.
- 7. Click the Items Purchased table. A preview of the selected table appears in the right pane of the Navigator dialog box. See Figure 11-16.

### Figure 11-16 Navigator dialog box

![](img/bfb362756a85d7209eea121a5a434438_718_0.png)

preview of the Items Purchased table

list of tables in the World Rhythm database

click to start the Query Editor using the table as the data source

click to load the table into Excel

The Items Purchased table has three fields. The OrderID field identifies in which order the product was purchased, the ItemID field identifies the product, and the ItemQty provides the quantity of the product purchased on that order. Though not shown in the dialog box, this table has 21,418 records—one for each product purchase from the World Rhythm stores over the past two years. Gabriel wants you to load this large table into the Data Model.

## Exploring the Data Model

The Data Model is a database attached to an Excel workbook that provides many of the tools found in database programs such as Microsoft Access. Because the Data Model is part of the workbook, its contents are immediately available to PivotTables, PivotCharts, and other Excel tools. Data stored in the Data Model is compressed, resulting in a smaller file than if the data were stored in an Excel table. Compressing the data also means that queries run faster and PivotTables load more quickly. However, the Data Model contents are not visible in the workbook. To view them, you must use Power Pivot, an Excel add-in for managing database tables and defining table relationships. You use the Query Editor to establish a connection between the data source and the Data Model.

Gabriel wants you to connect the Items Purchased table in the World Rhythm database to the Data Model.

- To load Items Purchased table into the Data Model:
- 1. In the Navigator dialog box, click the Load button arrow, and then click Load To. The Load To dialog box opens.
- 2. Click the Only Create Connection option button. This creates a connection to the Items Purchased table but does not load that data into an Excel table in the workbook.
- 3. Click the Add this data to the Data Model check box. See Figure 11-17.

![](img/bfb362756a85d7209eea121a5a434438_719_0.png)

- 4. Click the Load button to establish the connection to the Data Model. When the data loading is complete, the Items Purchased query appears in the Workbook Queries pane with 21,418 rows loaded, but you do not see any actual data in the worksheet.

Trouble? If you see an Excel table containing the Items Purchased data, delete the table and the query, and then repeat the query and repeat Steps 1 through 4, making sure to load the table only to the Data Model and not to an Excel table.

You can also create a query based on a table's data by clicking the Edit button in the Navigator dialog box to open the Query Editor. Gabriel wants the Data Model to include data from the Products table.

## To write a query and load data from the Products table:

- 1. On the Data tab, in the Get & Transform group, click the New Query button, point to From Database, and then click From Microsoft Access Database. The Import Data dialog box opens.
- 2. Navigate to the Excel11 > Module folder included with your Data Files, select the World Rhythm database file, and click the Import button. The Navigator dialog box opens.
- 3. Click the Products table, and then click the Edit button. The Query Editor opens.
- 4. Select the ItemID, Category, Subcategory, and Description columns.
- 5. On the Home tab, in the Manage Columns group, click the Remove Columns button arrow, and then click Remove Other Columns. Only the selected columns remain in the query.
- 6. On the Home tab, in the Close group, click the Close & Load button arrow, and then click Close & Load To. The Load To dialog box opens.
- 7. Click the Only Create Connection option button, and then click the Add this data to the Data Model check box.
- 8. Click the Load button. The dialog box closes, and the 93 rows of data from the Products table are loaded to the Data Model.

The last table you'll access from the World Rhythm database is the Stores table, which contains information about each of the five World Rhythm stores.

## To write a query and load data from the Stores table:

- 1. On the Data tab, in the Get & Transform group, click the New Query button, point to From Database, and then click From Microsoft Access Database. The Import Data dialog box opens.
- 2. Navigate to the Excel11 > Module folder included with your Data Files, select the World Rhythm database file, and click the Import button. The Navigator dialog box opens.
- 3. Click the Stores table, and then click the Edit button. The Query Editor opens.
- 4. Select the StoreID, StoreCity, and StoreState columns.
- 5. On the Home tab, in the Manage Columns group, click the Remove Columns button arrow, and then click Remove Other Columns. Only the selected columns remain in the query.
- 6. On the Home tab, in the Close group, click the Close & Load button arrow, and then click Close & Load To. The Load To dialog box opens.
- 7. Click the Only Create Connection option button, and then click the Add this data to the Data Model check box.
- 8. Click the Load button. The dialog box closes, and the five rows of data are loaded from the Stores table to the Data Model.

You have added three queries to the Product Report workbook. The last query will retrieve the customer orders data stored in the Two Year Revenue CSV file that you worked with in the previous session. Using the data in this workbook, Gabriel will be able to track when and where each product was purchased in the last two years.

## To create the query for the customer order data:

- 1. On the Data tab, in the Get & Transform group, click the New Query button, point to From File, and then click From CSV. The Import Data dialog box opens.
- 2. Navigate to the Excel11 > Module folder included with your Data Files, click the Two Year Revenue CSV file, and then click the Import button. The file opens in the Query Editor.

Gabriel wants to import the OrderID, OrderDate, StoreID, and CustZipCode columns. However, Power Query has imported the CustZipCode values as numbers, rather than as text so that a zip code like 07920 is retrieved as 7920 with the leading 0 removed. To correct this problem, you'll first remove the step that changed the data types of the data values.

- 3. In the Query Settings pane, in the APPLIED STEPS box, click the delete icon X next to the Changed Type step. The step is removed, and the values in the CustZipCode column are once again treated as text rather than numbers.
- 4. Select the OrderID, OrderDate, StoreID, and CustZipCode columns.
- 5. On the Home tab, in the Manage Columns group, click the Remove Columns button arrow, and then click Remove Other Columns. Only the four selected columns remain in the query.
- 6. Click the OrderDate column header to select that column. Gabriel wants these values to be treated as dates.
- 7. On the ribbon, click the Transform tab. In the Any Column group, click the Data Type button, and then click Date.
- 8. In the Query Settings pane, in the Name box, rename the query as Customer Orders. See Figure 11-18.


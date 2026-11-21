
## M: The Language of Power Query

All steps in Power Query are written in the language M, which is a mashup query language used to extract and transform data. Each expression in M is applied as a function that creates or acts upon the connection to the data source. For example, the following Csv.Document() function retrieves the contents of the Revenue CSV file located in the Excel folder of the user's MAIN computer, using a comma symbol as the delimiter to separate one column of data from the next:
=Csv.Document(Folder.Contents("\\MAIN\\Excel\\Revenue.csv"),
[Delimiter=",",Encoding=1252])
You can view and edit all of the M commands in a query by clicking the Advanced Editor button in the Query group on the Home tab of the Query Editor window.

## Retrieving Data into an Excel Table

You can retrieve the query data into an Excel table in the current workbook, placing it within a current worksheet or a new sheet. Gabriel wants you to load the revenue data into the Revenue History worksheet.

- **To load the query data into an Excel table:**

1. On the Home tab, in the Close group, click the Close & Load button arrow, and then click Close & Load To. The Load To dialog box opens.

Trouble? If Excel automatically loaded the data into a new worksheet, you clicked the Close & Load button. Cut and paste the Excel table into cell A3 of the Revenue History worksheet, and read but do not perform Steps 2 through 4.

2. Verify that the Table option button is selected, and then click the Existing worksheet option button.

3. If necessary, enter $A$3 in the cell reference box so that the upper-left corner of the table will be placed in cell A3 of the active sheet.

4. Click the Load button. After a few seconds, the data is loaded into a new table on the Revenue History worksheet. See Figure 11-3.

## Figure 11-3 Query retrieved into an Excel table

![](img/bfb362756a85d7209eea121a5a434438_700_0.png)

When the Revenue_History table is selected, the ribbon displays the Table Tools Design tab and the Query Tools Query tab, which contains commands for editing the selected query. The Workbook Queries pane also appears, listing all of the queries in the active workbook.

## Editing a Query

Gabriel wants you to edit the Revenue History query, removing the Units Sold and Notes columns so he can focus on the revenue data. To edit a query, point to that query in the Workbook Queries pane. A box opens, displaying information about the selected query and options for modifying the query.

- **To edit the existing Revenue History query:**

1. In the Workbook Queries pane, point to Revenue History. A box appears with information about the query. See Figure 11-4.

## Figure 11-4 Revenue History box

![](img/bfb362756a85d7209eea121a5a434438_701_0.png)

2. At the bottom of the box, click EDIT. The Query Editor window for the Revenue History query opens.

3. Click the **Units Sold** column header, hold down the **Ctrl** key, click the **Notes** column header to select both columns, and then release the **Ctrl** key.

4. On the Home tab, in the Manage Columns group, click the **Remove Columns** button. The Units Sold and Notes columns are removed from the query, leaving only the Year, Business Year, and Revenue ($mil) columns.

5. On the Home tab, in the Close group, click the **Close & Load** button. The edited query is loaded, and the Excel table now shows only the first three columns from the data source.

Note that removing columns from a query does not affect the data in the data source; it only affects the data that was imported into Excel.

## Refreshing Query Data

Loading data from a query into Excel creates a snapshot of that data. If the values in the data source change, the connection can be refreshed to show the most current information. You can refresh a query by clicking the Refresh button in the Load group on the Query tab.

To automatically refresh a data query, you can go to the Data tab and click the Connections button in the Connections group to open the Workbook Connections dialog box. From that dialog box, you can view all of the connections established in your workbook and modify the properties of each connection. First, select a connection, and then click the Properties button to define when and how the connection should be refreshed. You can have Excel automatically refresh external data on a periodic schedule or whenever the workbook is opened. In this way, you can ensure that your workbook contains timely and accurate information.

## Opening Text and CSV Files Directly in Excel

Text files, including TXT and CSV files, are file types that are supported by Microsoft Excel. That means that you can open them directly in Excel without using the Query Editor. To open a text or CSV file in Excel, importing all of the data, complete the following steps:

1. On the ribbon, click the File tab to display Backstage view, and then click Open in the navigation bar (or press the Ctrl+O keys).
2. On the Open screen, click the Browse button or the location where the text file you want to open is stored. The Open dialog box appears.
3. In the Open dialog box, click the file type button, and then click Text Files (*.prn; *.txt; *.csv) as the file type.
4. Navigate to the file you want to open, and then click its filename in the file list to select it.
5. Click the Open button.

Excel will retrieve all of the columns in the text or CSV file, and place the data in separate cells in the active worksheet.
If you want to select some columns and not others to import into Excel, you can use the Query Editor or you can use the Text Import Wizard. To use the Text Import Wizard, complete the following steps:

1. On the Data tab, in the Get External Data group, click the From Text button. The Import Text File dialog box opens.
2. Navigate to the file you want to open, and then click its filename in the file list to select it.
3. Click the Import button. The Text Import Wizard starts.
4. In Step 1 of the Text Import Wizard, choose to import data from a fixed-width or delimited format and which row to start the import, and then click the Next button.
5. In Step 2, select the type of delimiter used in the file, and then click the Next button.
6. In Step 3, select which columns to include and which columns to omit in the text input, specify the data type of each column, and then click the Finish button. The Import Data dialog box opens.
7. Select where to place the data in an existing worksheet or a new worksheet, and then click the OK button.

Once the text data is imported, Excel establishes a connection between the text file and the Excel workbook. If you update the text file, you can refresh the data connection so that it shows the most current data values.

The Text Import Wizard is the older standard for importing text data into Excel. For sophisticated tasks involving more manipulation of the imported data, you should use the Query Editor.

## Transforming Data with Queries

A data source is not usually organized in the way you need it for your report. As you have seen, you can use the Query Editor to remove columns from the data source. The Query Editor also includes tools to create new columns, group data values, and calculate summary statistics. This capability is particularly useful for large datasets in which the analyst is interested in only overall measures and not individual values.

Gabriel has another CSV file that contains daily orders from the past two years from World Rhythm customers. Although Gabriel limited his survey to 93 products from five stores, the file still contains information on more than 14,000 transactions. To make the data a more manageable size, Gabriel wants to see only the monthly totals. You will access this data file now.

- To write a query to access the Two Year Revenue data source:

1. In the Revenue Report workbook, click the **Recent Revenue** sheet tab, and then click cell **A3** if necessary to make it the active cell.
2. On the Data tab, in the Get & Transform group, click the **New Query** button.
3. Point to **From File**, and then click **From CSV**. The Import Data dialog box opens.
4. Click the Two Year Revenue CSV file located in the **Excel11 > Module** folder, and then click the **Import** button. The Query Editor opens and applies the first three steps of the query.

The data in the Two Year Revenue file includes 11 columns of data, which is more information than Gabriel needs. You’ll remove all of the columns except the OrderDate and Revenue columns.

5. Click the **OrderDate** column heading, hold down the **Ctrl** key, click the **Revenue** column heading, and then release the **Ctrl** key. The two columns are selected in the Preview grid.
6. On the Home tab, in the Manage Columns group, click the **Remove Columns** button arrow to open a menu of remove options, and then click **Remove Other Columns**. All of the columns that were not selected are removed. Only the OrderDate and Revenue columns remain in the query.

Trouble? If you deleted the selected columns rather than the other columns, delete the last step listed in the Query Settings pane, and then repeat Steps 5 and 6.

> Be sure to click the Remove Columns button arrow, and not the Remove Columns button; otherwise, you will delete the selected columns.

### Adding a New Column

You can add columns to a query to display other data. Gabriel wants to know the monthly revenue totals, not the daily revenue totals as is currently displayed in the Preview grid. To do this, you’ll first create a new column named Month to display the date of the last day in each month—that is, 1/31/2016 for January, 2/29/2016 for February, and so forth.

- To create a new column with the end-of-month dates:

1. If necessary, click the **OrderDate** column heading to select only the OrderDate column in the Preview grid.
2. On the ribbon, click the **Add Column** tab, and then in the From Date & Time group, click the **Date** button. A menu opens with date options.

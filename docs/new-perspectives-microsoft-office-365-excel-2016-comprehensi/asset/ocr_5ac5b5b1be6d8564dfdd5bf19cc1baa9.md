To automatically refresh a data query, you can go to the Data tab and click the Connections button in the Connections group to open the Workbook Connections dialog box. From that dialog box, you can view all of the connections established in your workbook and modify the properties of each connection. First, select a connection, and then click the Properties button to define when and how the connection should be refreshed. You can have Excel automatically refresh external data on a periodic schedule or whenever the workbook is opened. In this way, you can ensure that your workbook contains timely and accurate information.

# Opening Text and CSV Files Directly in Excel

Text files, including TXT and CSV files, are file types that are supported by Microsoft Excel. That means that you can open them directly in Excel without using the Query Editor. To open a text or CSV file in Excel, importing all of the data, complete the following steps:

+   1. On the ribbon, click the File tab to display Backstage view, and then click Open in the navigation bar (or press the Ctrl+O keys).
+   2. On the Open screen, click the Browse button or the location where the text file you want to open is stored. The Open dialog box appears.
+   3. In the Open dialog box, click the file type button, and then click Text Files (*.prn; *.txt; *.csv) as the file type.
+   4. Navigate to the file you want to open, and then click its filename in the file list to select it.
+   5. Click the Open button.

Excel will retrieve all of the columns in the text or CSV file, and place the data in separate cells in the active worksheet.
If you want to select some columns and not others to import into Excel, you can use the Query Editor or you can use the Text Import Wizard. To use the Text Import Wizard, complete the following steps:

+   1. On the Data tab, in the Get External Data group, click the From Text button. The Import Text File dialog box opens.
+   2. Navigate to the file you want to open, and then click its filename in the file list to select it.
+   3. Click the Import button. The Text Import Wizard starts.
+   4. In Step 1 of the Text Import Wizard, choose to import data from a fixed-width or delimited format and which row to start the import, and then click the Next button.
+   5. In Step 2, select the type of delimiter used in the file, and then click the Next button.
+   6. In Step 3, select which columns to include and which columns to omit in the text input, specify the data type of each column, and then click the Finish button. The Import Data dialog box opens.
+   7. Select where to place the data in an existing worksheet or a new worksheet, and then click the OK button.

Once the text data is imported, Excel establishes a connection between the text file and the Excel workbook. If you update the text file, you can refresh the data connection so that it shows the most current data values.

The Text Import Wizard is the older standard for importing text data into Excel. For sophisticated tasks involving more manipulation of the imported data, you should use the Query Editor.
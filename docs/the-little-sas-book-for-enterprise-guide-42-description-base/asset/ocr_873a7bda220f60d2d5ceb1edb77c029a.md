Chapter 2

# 2.7 Importing Microsoft Excel Spreadsheets

When you open or import a Microsoft Excel spreadsheet, SAS Enterprise Guide converts it to a SAS data set.

**Input data** This example uses a Microsoft Excel spreadsheet named Bookings.xls, which contains six columns: the office that booked the tour, the customer identification number, the tour identification number, the number of travelers, the money deposited, and the date the deposit was made. Notice that the first row contains the column names.

![](bbox=[0.47, 0.205, 0.835, 0.314])

**Import Data wizard** There are several ways to open a Microsoft Excel file. You can select **File ▶ Open ▶ Data** or **File ▶ Import Data** from the menu bar, or drag the file from the Server List window to the Process Flow. The Import Data wizard will open.

![](bbox=[0.45, 0.33, 0.84, 0.5])

The Import Data wizard has four windows. In the first window under the heading **Output SAS data set**, appears the SAS server, SAS data library, and data set name for the data set you are creating. To change any of these, click **Browse**. When you are satisfied, click **Next**.

In the second window under the heading **Select range**, you specify either a sheet, a specific range of cells, or a named range. You can also check the option **First row of range contains field names** to use values from the first row of the spreadsheet for column names. You can check the option **Rename columns to comply with SAS naming conventions** to tell SAS Enterprise Guide to automatically rename columns according to traditional rules for SAS names.

![](bbox=[0.45, 0.53, 0.84, 0.72])
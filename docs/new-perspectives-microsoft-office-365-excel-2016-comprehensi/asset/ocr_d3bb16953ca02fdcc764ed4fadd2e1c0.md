# Figure 11-1 First lines of the Revenue History CSV file

```
commas separate the columns
Year,Business Year,Revenue (Smill),Units Sold,Notes
1995,11.092,83000,First year of operation in the expanded Brooklyn store
1996,2.2,946,21500,Website goes online
1997,3.4,697,33700,
1998,4.7,375,55400,Opening of the Philadelphia store
1999,5.8,391,62600,
2000,6.8,562,68000,
2001,7.6,254,46800,Decline in sales after 9/11
2002,8.7,127,53100,
2003,9.8,454,63500,
2004,10.8,792,64400,Opening of the Washington store
2005,11.9,897,72600,Expansion of the Brooklyn store
```

first line contains the column titles

subsequent lines contain annual sales figures and notes

# Constructing a Query

+   • On the Data tab, in the Get & Transform group, click New Query.
+   • On the New Query menu, select a data source category, click the type of file or the data source, and then import the data source file.
+   • In the Query Editor, click toolbar commands to transform the data from the data source.
+   • In the Query Settings pane, edit the steps in the query.
+   • On the Home tab, in the Close group, click the Close & Load arrow button, and then click Close & Load To.
+   • In the Load To dialog box, select how to load the data, and then click the Load button.

You will use Power Query to connect to the data values in the Revenue History CSV file.

# To create a query to the revenue history data:

+   1. Open the Revenue workbook located in the Excel11 > Module folder included with your Data Files, and then save the workbook as Revenue Report in the location specified by your instructor.
+   2. Go to the Documentation worksheet, and then enter your name and the date.
+   3. Go to the Revenue History worksheet. You will place the company's past revenue values in this worksheet.
+   4. On the ribbon, click the Data tab, and then in the Get & Transform group, click the New Query button. The New Query menu opens.
+   5. On the menu, point to From File to open a menu of file categories, and then click From CSV. The Import Data dialog box opens with CSV (Comma delimited) specified as the file format.
+   6. Navigate to the Excel11 > Module folder included with your Data Files, click the Revenue History CSV file, and then click the Import button. Power Query opens the Query Editor window, previewing the data from the Revenue History CSV file. See Figure 11-2.

> TIP
> To use the Query Editor tools with a table in the workbook, select the table, and then click From Table button in the Get & Transform group on the Data tab.
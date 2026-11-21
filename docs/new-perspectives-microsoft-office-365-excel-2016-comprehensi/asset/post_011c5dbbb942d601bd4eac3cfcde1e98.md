
- 8. Click the Add Level button to add a second Then by row.
- 9. Click the second Then by arrow, click Amount, verify that Values appears in the Sort On box, click the Order arrow, and then click Largest to Smallest to specify a descending sort order for the Amount values. See Figure 5-12.

### Figure 5-12 Sort dialog box with three sorted fields

![](img/bfb362756a85d7209eea121a5a434438_307_0.png)

- 10. Click the OK button. Excel sorts the records first in ascending order by the Day field, then within each Day in ascending order by the Business field, and then within each Business in descending order by the Amount field. For example, the first 20 records are Friday sales. Of these records, the first five are Group Home, the next five are Individual, and so on. Finally, the Friday Group Home sales are arranged from highest to lowest in the Amount column. See Figure 5-13.

### Figure 5-13 Sales sorted by Day, then by Business, and then by Amount

![](img/bfb362756a85d7209eea121a5a434438_307_1.png)

- 11. Scroll the table to view the sorted table data.

The table data is sorted in alphabetical order by the day of the week—Friday, Monday, Saturday, and so forth. This default sort order for fields with text values is not appropriate for days of the week. Instead, Victoria wants you to base the sort on chronological rather than alphabetical order. You'll use a custom sort list to set up the sort order Victoria wants.

## Sorting Using a Custom List

Text is sorted in ascending or descending alphabetical order unless you specify a different order using a custom list. A custom list indicates the sequence in which you want data ordered. Excel has two predefined custom lists—day-of-the-week (Sun, Mon, Tues, ... and Sunday, Monday, Tuesday, ...) and month-of-year (Jan, Feb, Mar, Apr, ... and January, February, March, April, ...). If a column consists of day or month labels, you can sort them in their correct chronological order using one of these predefined custom lists. You can also create custom lists to sort records in a sequence you define. For example, you can create a custom list to logically order high school or college students based on their admittance date (freshman, sophomore, junior, and senior) rather than alphabetical order (freshman, junior, senior, and sophomore).

- On the Data tab, in the Sort & Filter group, click the Sort button.
- Click the Order arrow, and then click Custom List.
- If necessary, in the List entries box, type each entry for the custom list (in the desired order), and press the Enter key, and then click the Add button.
- In the Custom lists box, select the predefined custom list.
- Click the OK button.

You'll use a predefined custom list to sort the records by the Day column in chronological order rather than alphabetical order.

- 1. Make sure the active cell is in the JuneTbl table.
- 2. On the Data tab, in the Sort & Filter group, click the Sort button. The Sort dialog box opens, showing the sort specifications from the previous sort.
- 3. In the Sort by Day row, click the Order arrow to display the sort options, and then click Custom List. The Custom Lists dialog box opens.
- 4. In the Custom lists box, click Sunday, Monday, Tuesday, Wednesday... to place the days in the List entries box. See Figure 5-14.

### Figure 5-14 Custom Lists dialog box

![](img/bfb362756a85d7209eea121a5a434438_309_0.png)

predefined list selected

adds new custom list entries to the Custom lists box

permanently removes a selected user-created custom list

sort order for days of the week

- 5. Click the OK button to return to the Sort dialog box. The custom sort list—Sunday, Monday, Tuesday, Wednesday ...—appears in the Order box.
- 6. Click the OK button. The table is sorted based on the predefined custom list.
- 7. Scroll the sorted table to verify that the sales are sorted by their chronological day order—Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. No sales appear for Sundays because Victoria's Veggies is closed on that day.

So far, you created an Excel table for the sales and then named and formatted the table. You updated the table by adding, editing, and deleting records. You also sorted the records and used a predefined custom list to sort the Day field by its chronological order. In the next session, you will continue to work with the JuneTbl table.

## Session 5.1 Quick Check

- 1. In Excel, what is the difference between a range of data and a structured range of data?
- 2. Explain the difference between a field and a record.
- 3. What is the purpose of the Freeze Panes button in the Window group on the View tab? Why is this feature helpful?
- 4. What three elements indicate that a range of data is an Excel table?
- 5. How can you quickly find and delete duplicate records from an Excel table?
- 6. If you sort table data from the most recent purchase date to the oldest purchase date, in what order have you sorted the data?
- 7. An Excel table of college students tracks each student’s first name, last name, major, and year of graduation. How can you order the table so that students graduating in the same year appear together in alphabetical order by the students’ last names?
- 8. An Excel table of sales data includes the Month field with the values Jan, Feb, Mar, ... Dec. How can you sort the data so that the sales data is sorted by Month in chronological order (Jan, Feb, Mar, ... Dec)?

## Session 5.2 Visual Overview:

Filtering is the process of displaying a subset of rows in an Excel table or a structured range of data that meets the criteria you specify. In this case, the table is filtered to show sales for Sales ID 2, 3 & 4.

If you want to change an Excel table back to a structured range of data, you click the Convert to Range button.

The filter button opens the Filter menu, which includes options to sort and filter the table based on the data in that column.

As a reminder, that the records are filtered, only the row numbers of the rows that match the filter appear (leaving gaps in the consecutive numbering) and are blue. Rows of records that do not match the filter are hidden.

The selection list displays the unique items in the selected column. You can select one item or multiple items from the list to filter the table by.

The Total row is used to calculate summary statistics (including sum, average, count, maximum, and minimum) for any column in an Excel table.

The status bar indicates that the table is filtered.

![](img/bfb362756a85d7209eea121a5a434438_310_0.png)

## Filtering Table Data

![](img/bfb362756a85d7209eea121a5a434438_311_0.png)

A slicer is an object used to filter data in an Excel table. It includes a button for each unique value in the field—in this case, Sales IDs 2, 3, 8, 4.

Selected buttons that match the color of the slicer style are included in the filter. Gray buttons are not selected.

To view different areas of a large worksheet, you can split the window into two or four resizable areas. Each area is called a pane.

Each pane has its own set of scroll bars for shifting different parts of the worksheet into view in that pane.

The split bar indicates the division between the panes. You can drag the split bar to resize the panes.

## Filtering Data

Victoria wants to analyze the sales data to determine if she could close Victoria's Veggies to individual customers one day during the week and use that time for buying and planning. She wants to see a list of all of the individual sales and then narrow that list to see only those days with sales less than or equal to $200. Although you could sort the sales by Business and Amount to group the records of interest to Victoria, the entire table would still be visible. A better solution is to display only the specific records you want. Filtering temporarily hides any records that do not meet the specified criteria. After data is filtered, you can sort, copy, format, chart, and print it.

### Filtering Using One Column

When you create an Excel table, a filter button appears in each column header. You can click a filter button to open the Filter menu for that field. You can use options on the Filter menu to create three types of filters. You can filter a column of data by its cell colors or font colors. You can filter a column of data by a specific text, number, or date filter, although the choices depend on the type of data in the column. Or, you can filter a column of data by selecting the exact values by which you want to filter in the column. After you filter a column, the Clear Filter command becomes available so you can remove the filter and redisplay all the records.

Victoria wants to see the sales for only individual customers. You’ll filter the JuneTbl table to show only those records with the value Individual in the Business column.

**TIP**
To show or hide filter buttons for an Excel table or a structured range of data, click the Filter button in the Sort & Filter group on the Data tab.

### To filter the JuneTbl table to show only individual business:

- 1. If you took a break after the previous session, make sure the June Sales Data workbook is open, the Sales Data worksheet is the active sheet, and the JuneTbl table is active.

- 2. Click the Business filter button [icon]. The Filter menu opens, as shown in Figure 5-15, listing the unique entries in the Business field—Group Home, Individual, Residential Care, and Restaurant. All of the items are selected, but you can set which items to use to filter the data. In this case, you want to select Individual.

**Figure 5-15** Filter menu for the Business column

![](img/bfb362756a85d7209eea121a5a434438_312_0.png)

use the Search box with large data sets to find the entered text

Items in the Business column

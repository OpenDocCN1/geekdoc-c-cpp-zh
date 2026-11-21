
- 10. Insert a slicer for Color, position the slicer so its upper-left corner is in cell G1, resize the slicer’s height to 1.8" and its width to 1.2", and then format the slicer with Slicer Style Dark 1.
- 11. Use the Color slicer to further filter the ShirtsTbl table to display only blue T-shirts and white T-shirts.
- 12. Filter the ShirtsTbl table so that it displays only blue and white T-shirts with a price greater than $10. Sort the filtered data in ascending order by Price and then in descending order by In Stock.
- 13. Make a copy of the Shirts worksheet, and then rename the copied worksheet as Subtotals. Convert the table to a range because the Subtotal command cannot be used with an Excel table. Sort the table in ascending order by Style. Use the Subtotal command to display the minimum In Stock for each Style.
- 14. Based on the ShirtsTbl table in the Shirts worksheet, insert a PivotTable in a new worksheet that calculates the total In Stock for each Style and Color. Display both Style and Color in rows. Use the Value Field Settings dialog box to rename Sum of In Stock as Total Inventory. Apply the PivotTable Style Medium 9 style to the PivotTable. Rename the worksheet as PivotTable by Style and Color.
- 15. In the PivotTable by Style and Color worksheet, insert a PivotChart with the Clustered Column chart subtype. Place the PivotChart to the right of the PivotTable. Remove the legend. Filter the PivotChart to exclude any white shirts. Change the chart title to Inventory by Style and Color.
- 16. Based on the ShirtsTbl table in the Shirts worksheet, insert a PivotTable in a new worksheet that displays the total In Stock and count of Item IDs by Style and Color. Place Style in the FILTERS area. Rename the worksheet as PivotTable by Style.
- 17. In the PivotTable by Style worksheet, format the PivotTable with Pivot Style Medium 2 style. In the Value Field Settings dialog box, rename the Count of Item ID as Number of Shirts and change the Number format to Number with no decimal places. Change the Number format of the Sum of In Stock to the Number format with no decimal places.
- 18. In the PivotTable, change the Style filter to show only jersey.
- 19. Save the workbook, and then close it.

## Case Problem 2

Data File needed for this Case Problem: Seminars.xlsx

**Collegiate Seminars** Phillip Cunningham is the new manager of Collegiate Seminars in McLean, Virginia. To help him better understand the current schedule, he created an Excel table that tracks the data he has collected about currently scheduled seminars, including topic, type, instructor, length, location, cost, and maximum enrollment. He asks you to analyze this data. Complete the following:

- 1. Open the Seminars workbook located in the Excel5 > Case2 folder included with your Data Files, and then save the workbook as Seminar Bookings in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name and the date.
- 3. In the Seminars worksheet, create an Excel table, and then name it SeminarsTbl. Format the Cost column with the Accounting format and no decimal places. Format the SeminarsTbl table with the table style of your choice.
- 4. Make a copy of the Seminars worksheet, and then rename the copied worksheet as Sort by Type. (*Hint:* Press the Ctrl key, and drag the Seminars sheet tab to the right of the Seminars sheet tab to make a copy of the worksheet.) Sort the SeminarsTbl table in ascending order by Type, then in descending order by Cost.
- 5. Use conditional formatting to highlight all Seminars with a cost greater than $950 with yellow fill with dark yellow text.
- 6. Make a copy of the Seminars worksheet, and then rename the copied worksheet as **Filter by Location**. Insert a slicer to filter by Location. Place the slicer to the right of the top of the SeminarsTbl table. Select a slicer style that matches the style you used to format the SeminarsTbl table. Resize the slicer's height and width to improve its appearance.
- 7. Use the slicer to filter the SeminarsTbl table to display only Seminars at the Downtown location.
- 8. Expand the filter to also display Beltway seminars in the SeminarsTbl table. Sort the filtered table in ascending order by cost.
- 9. Make a copy of the Seminars worksheet, and then rename the copied worksheet as **Filter Top 25%**. Filter the SeminarsTbl table to display Seminars whose Costs are in the top 25 percent. (*Hint:* Use the Top 10 number format.) Sort the data in descending order by Cost.
- 10. Use the Total row to include the average cost at the bottom of the table, and then change the Total row label to **Average**. Remove the entry in the Max column of the Total row.
- 11. Make a copy of the Seminars worksheet, and then rename the copied worksheet as **Subtotals**. Use the Subtotal command to display the total cost for each Topic in the Cost column. Make sure your table is sorted in the correct sequence for the required subtotals, and remember to convert the table to a range before subtotaling.
- 12. Based on the SeminarsTbl table in the Seminars worksheet, create a PivotTable in a new worksheet that totals cost by Type and Topic. Place the Type field in the COLUMNS area. Format the cost in the PivotTable with the Accounting format and no decimal places. Format the PivotTable with the style of your choice. Rename the worksheet as **PivotTable by Type**.
- 13. Insert a slicer to filter the PivotTable by Type. Resize the slicer object and buttons as needed, and then select a slicer style that matches the PivotTable. Use the slicer to filter the PivotTable to display totals for Graduate and Undergrad.
- 14. Based on the SeminarsTbl table in the Seminars worksheet, create a PivotTable in a new worksheet that calculates average Cost by Location and the count of Seminar IDs. Format the average cost to the Accounting format with no decimal places. Apply the same PivotTable style to this PivotTable. Rename the worksheet as **PivotTable for Average Cost**.
- 15. Save the workbook, and then close it.

## Case Problem 3

**Data File needed for this Case Problem: Food.xlsx**

**Food for All** Samuel Hamilton started Food for All in Lake Charles, Louisiana, three years ago in response to a growing number of residents who encountered unexpected challenges with being able to feed themselves and their families. The food bank has been very successful providing healthy food for the town residents. Samuel is considering expanding the food bank's reach to include several other towns in the area and needs to analyze current donations to see whether it can support the expansion. Samuel tracks donations in Excel. He has entered donation data for the first quarter of the year in a worksheet and wants you to analyze the data. Complete the following:

- 1. Open the **Food** workbook located in the Excel5 > Case3 folder included with your Data Files, and then save the workbook as **Food Bank** in the location specified by your instructor.
- 2. In the Documentation sheet, enter your name and the date.
- Troubleshoot 3. Samuel wants to view donations with values that are either less than $10 or greater than $100. He tried filtering the donations in the Donation Amount Filter worksheet, but it's not working as expected. Review the custom Number filter in the worksheet, and fix the problems.
- 4. In the Donations worksheet, create an Excel table, and then rename the table as DonationsTbl. Format the DonationsTbl table using the table style of your choice.
- 5. In the DonationsTbl table, format the Value column so that it is clear that this field contains dollars.
- 6. Find the record that has a year of 3018. Correct the year so that it is 2017.
- 7. Make a copy of the Donations worksheet, and then rename the copied worksheet as Sorted Donations. (*Hint:* Press the Ctrl key and drag the sheet tab to the right of the current sheet tab to make a copy of the worksheet.) In the Sorted Donations worksheet, sort the data in ascending order by Zip and then in ascending order by Date.
- 8. Using conditional formatting, highlight all of the records in the sorted table that are the type Food with the format of your choice.
- 9. Make a copy of the Donations worksheet, and then rename the copied worksheet as Filtered Donations. Filter the DonationsTbl table to display records that have not been sent a receipt. Sort the data by Zip in ascending order and then by Value in descending order.
- 10. Insert a Total row that calculates the total of the Value column for the filtered data and the count of the Receipt column. Remove any totals that appear for other columns. Make sure that the columns are wide enough to display the values.
- Troubleshoot 11. In the Donation Type Subtotal worksheet, Samuel is trying to include subtotals that show the total Value for each Donation Type. However, the subtotal for each type appears more than once. Fix this report so it shows only one subtotal for each type.
- 12. Based on the DonationsTbl table in the Donations worksheet, create a PivotTable in a new worksheet that displays the Count of Value and the average Value of the donations by Type. Place the Type field in the ROWS area of the PivotTable. Apply the PivotTable style that matches the DonationsTbl table style. Format the Average values using the Accounting format. Change the labels above the average donations to Average, and change the label above the count of donations to Number.
- 13. Insert a slicer to filter the PivotTable by Type, and then use the slicer to filter Food from the PivotTable. Format the slicer to match the PivotTable style. Resize and position the slicer appropriately. Rename the worksheet as PivotTable by Type.
- 14. Based on the DonationsTbl table in the Donations worksheet, create a PivotTable in a new worksheet that shows the Total Value by Zip. Format the Sum of Value so that it is more readable. Apply a PivotTable style to match the style of the DonationsTbl table. Rename the workbook as PivotTable Value by Zip.
- 15. Based on the PivotTable in the PivotTable Value by Zip worksheet, create a PivotChart using the Clustered column chart type. Move the PivotChart to row 3. Change the chart title to Donations by Zip. Change the fill color of the bars to a color that matches the style in the PivotTable. Remove the legend.
- 16. Filter the PivotChart to hide the donations in the ZIP code 70611.
- 17. Save the workbook, and then close it.

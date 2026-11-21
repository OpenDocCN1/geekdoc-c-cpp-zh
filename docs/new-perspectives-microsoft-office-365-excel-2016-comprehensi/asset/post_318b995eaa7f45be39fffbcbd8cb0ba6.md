
## Case Problem 1

Data Files needed for this Case Problem: Coronado.xlsx, Creamery Tables.accdb

**Coronado Creamery** George Brown is the owner of Coronado Creamery, an ice cream shop located near Coronado Beach outside of San Diego, California. He is considering expanding his successful business but wants to analyze sales data from the shop’s last four years of operation. He wants to explore how customer preferences for different dessert products have changed during that time and what factors influence the size of customer traffic. Complete the following:

- 1. Open the **Coronado** workbook located in the Excel11 > Case1 folder included with your Data Files, and then save the workbook as **Coronado Creamery** in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name and the date.
- 3. In the Monthly Sales worksheet, construct a query to retrieve data from the Daily Orders table in **Creamery Tables** Access database file located in the Excel11 > Case1 folder, and then do the following:
  - a. Remove all of the columns except for the Date and Orders columns.
  - b. Change the format of the Date column from Date/Time to Date.
  - c. Add a column containing the last day of each month from the dates in the Date column, and then rename the column as **Month**.
  - d. Group the data by the Month column, adding a new column named **Average Monthly Orders** that displays the average of the values in the Orders column.
  - e. Change the name of the query to **Average Monthly Orders** and then load the query data to an Excel table starting at cell A4 in the Monthly Sales worksheet.
  - f. Format the average monthly order values in the range B5:B52 to one decimal place.
- 4. Use the data in the range A4:B52 to create a forecast sheet that projects the average daily sales through 12/31/2018, assuming a 12-month seasonal pattern and a 90 percent confidence interval for the forecast. Name the worksheet **Forecasted Sales** and then resize the forecast chart to cover the range C2:E21. Move the Forecasted Sales worksheet after the Monthly Sales worksheet.
- 5. Construct queries to the Daily Orders, Products List, and Product Orders tables located in the **Creamery Tables** Access database file, only creating a connection to the data source and adding the data to the Data Model.
- 6. Go to the Data Model in Power Pivot, and link the Daily Orders table to the Product Orders table through the Date field. Link the Product Orders table to the Product List table through the ProductType field.
- 7. Insert the following PivotTable in cell A4 of the Daily Orders worksheet using the Data Model to show average customer orders by date and product type:
  - a. Place the Customer Orders field from the Product Orders table in the Values area of the table. Change the value field settings so that the average of the field is displayed using a number format with no decimal places.
  - b. Place the Date field from the Daily Orders in the Rows area. Excel generates the Date (Year), Date (Quarter) and Date (Month) fields, outlining the PivotTable.
  - c. Place the Product Name column from the Product List table in the Columns area.
  - d. Use the Grand Totals button in the Layout group on the PivotTable Tools Design tab to turn off grand totals for both rows and columns.
  - e. Expand the Date outline for each of the four years to show the quarterly sales averages.
- 8. George wants to examine how the average number of orders placed each day varies throughout the year and the week. Insert a Power View sheet with the title **Product Report** and then create the following data visualizations to explore how average sales change throughout the year and the week:
  - a. In the upper-left quarter of the sheet, create a line chart of the average of the Orders field from the Daily Orders table plotted against the Date (Month) field. Add a legend using the Date (Year) field so that separate lines are plotted for each year. *(Hint: Display the average customer order by selecting Average from the list of measures in the Values area.)*
  - b. Compare weekday and weekend sales by creating a stacked bar chart of the average of the Orders field with the Weekend field from the Daily Orders table as the chart axis. Show data labels on the chart. Place the chart in the upper-right quarter of the sheet.
  - c. George wants to examine how the average orders vary by product and year. In the bottom half of the sheet, create a column chart of the average of the Customer Orders field from the Product Orders table and the Product Name field from the Product List table in the chart axis. Show data labels on the chart. Show multiple copies of this chart by adding the Date (Year) field from the Daily Orders table to the Vertical Multiples area.
  - d. Print a copy of your Power View sheet scaled to a single page.
- 9. George wants to explore whether weather plays a role in sales. Insert a Power View sheet with the name and title **Weather Effects**, and then create the following visualizations:
  - a. In the lower-left corner of the sheet, construct a bar chart that displays the average of the Orders field against the Weather field from the Daily Orders table. Show data labels on the chart.
  - b. In the right half of the sheet, construct a scatter chart with the MaxTemp field from the Daily Orders table as the x-value, the Orders field as the y-value, the Date field in the Details area, and the Weather field in the Color area. (Because of the size of the dataset, Power View shows only a representative sample in the scatter chart.)
  - c. Print a copy of the Power View sheet scaled to a single page.
- 10. Print a copy of the Power View sheet scaled to a single page. Save the workbook, and then close it.

## Case Problem 2

Data Files needed for this Case Problem: Food.xlsx, Foodborne Illness.accdb

### Food Safety Monitors

Leah Simpson is a researcher at Food Safety Monitors, a nonprofit advocacy group to help prevent the spread of foodborne illness from tainted foods and inadequate preparation. She has asked your help in developing an Excel workbook that tracks incidents of food poisoning from the past seventeen years. Leah wants to explore the relationship between the type of foodborne illness, the food consumed, and the meal location. She also wants to compare the rate of foodborne illnesses between states during the 17-year period. Complete the following:

- 1. Open the **Food** workbook located in the Excel11 > Case2 folder included with your Data Files, and then save the workbook as **Food Safety Monitors** in the location specified by your instructor.
- 2. In the Documentation worksheet, enter your name and the date.
- 3. In the Annual Incidents worksheet, create the following query to extract the annual incidents of foodborne illnesses:
  - a. Connect to the **Foodborne Illness** Access database file located in the Excel11 > Case2 folder, and then select the Illness table.
  - b. Remove all of the columns from the query except the Date and Illnesses columns.
  - c. Add a column named **Year** containing the year value for each record. *(Hint: In the Add Column tab, click the Date button, and then select Year as the value to create.)*
  - d. Group the data by the Year column, creating a new column named Foodborne Illnesses that contains the sum of the Illnesses field.
  - e. Change the name of the query to Annual Illnesses.
  - f. Load the query data into an Excel table starting with cell A4 in the Annual Incidents worksheet.
  - g. In the range B5:B21, format the values to add a thousands separator and display no decimal places.
- 4. Create a scatter chart of Foodborne Illnesses vs. Year in the range C4:J21, and add a trendline to the chart with an exponential curve. Format the chart to make it easy to read and interpret.
- 5. Create queries to the contents of the following tables in the Foodborne Illness Access database: Food Lookup, Genus Species Lookup, Genus Subspecies Lookup, Illness, and Meal Location Lookup. Have each query create a connection to the data and load the data in the Data Model, but do not create Excel tables in the workbook. (Hint: To quickly load all five database tables, click the Select multiple items check box in the Navigator dialog box, and then select each table to load into the Data Model.)
- 6. In Power Pivot, use common fields to link the Illness table to the Genus Species Lookup, Genus Subspecies Lookup, Meal Location Lookup, and Food Lookup tables.
- 7. Leah wants detailed information on the annual incidents of different types of foodborne illnesses. In the Incidents by Year worksheet, insert a PivotTable at cell A4 displaying the sum of the Illnesses field from the Illness table broken down by the Genus Species field from the Genus Species Lookup table in the COLUMNS area and the Date field from the Illness table in the ROWS area. Format the Sum of Illnesses value using a thousands separator and no decimal places.
- 8. Leah also wants to know the food origin of these illnesses. In the Incidents by Food Group worksheet, create a PivotTable starting in cell A4 that displays the sum of the Illnesses field broken down by the Genus Species field in the COLUMNS area and the Food Group field in the ROWS area. Format the Sum of Illnesses value using a thousands separator with no decimal places.
- 9. Leah wants a breakdown of the illness by meal location. In the Incidents by Location worksheet, create a PivotTable that shows the sum of the Illnesses field broken down by the Genus Species field (COLUMNS area) and the Meal Location field (ROWS area). Format the Sum of Illnesses value using a thousands separator with no decimal places.
- 10. Insert a Power View sheet with the sheet name and title Foodborne Illnesses, and then add the following data visualizations:
  - a. In the top half of the sheet, create a column chart of the Illnesses field with the Genus Species and Genus Subspecies fields in the chart axis. Show data labels on chart.
  - b. In the lower-left corner, create a column chart of the Illnesses field plotted against the Food Group field. Show data labels on the chart.
  - c. In the lower-right corner, create column chart of the Illnesses field plotted against the Meal Location field. Show data labels on the chart.
- 11. Verify that you can filter the Power View sheet by any of the genus species, food groups, or meal locations. Also, verify that you can drill into the column chart of the genus species to view illness by the genus subspecies.
- 12. Leah wants to know which states have the highest annual average of foodborne illnesses. Create a Power Map selecting the Region visualization (the last visualization option in the first row of the Layout Pane). Place the State field in the Location box and the Illnesses field in the Value box. Change the summary measure of the Illnesses field from Sum to Average. States with higher averages of foodborne illness will appear in a dark shade on the map.
- 13. Save the workbook, and then close it.


## Session 11.3 Visual Overview:

Power View sheets are organized around data visualizations, which are the tables, charts, and maps that present data in a visual way.

Power View is an add-in that visualizes data, looking for patterns within the data.

Tables and fields from the Data Model are accessible to Power View.

![](img/bfb362756a85d7209eea121a5a434438_732_0.png)

By double-clicking a chart marker, you can drill down the hierarchy of fields.

In Power View, selecting a chart marker filters all of the chart on the sheet. In this case, the sheet shows data for the Brooklyn store.

A hierarchy is an organization of fields that start with the most general and go down to the most specific.

## Power View and Power Map

Power Map is an add-in that presents data geographically on a virtual 3-D globe.

The height of each column is based on the value of the ItemQty field.

Power Map data is placed in layers, which are superimposed on the map.

Power Map uses fields containing location data to map data points.

![](img/bfb362756a85d7209eea121a5a434438_733_0.png)

Rotational controls are used to rotate the map in three dimensions.

Zoom controls are used to zoom into the map.

You can add a date field to play a movie of changing values over time.

Data from different cities is displayed different colors.

## Drilling Down into Data

At the end of the previous session, you used a timeline slicer to summarize data across selected time intervals. Another way to perform such an analysis is by drilling down into data, which means going from a general overview of all of the data values to a more specific view with finer and finer detail. Date fields are often used for drilling down because the data can be viewed at ever smaller time intervals—from yearly summaries down to reports covering spans of days or even hours.

Gabriel wants you to create a second PivotTable in which he can track product sales by date with date intervals displayed in the PivotTable row and the product category displayed as the PivotTable column. You’ll add this PivotTable to the Products Sold by Date worksheet and then drill down into the data.

To create the PivotTable of product sales by date:

- 1. If you took a break at the end of the previous session, make sure the Product Report workbook is open.
- 2. Go to the Products Sold by Date worksheet, and then verify that cell A4 is the active cell.
- 3. On the ribbon, click the **Insert** tab, and then in the Tables group, click the **PivotTable** button. The Create PivotTable dialog box opens.
- 4. Verify that the **Use this workbook's Data Model** option button is selected, the **Existing Worksheet** option button is selected, and **'Products Sold by Date'!$A$4** appears in the Location box, and then click the **OK** button.
- 5. Expand the **Items Purchased** table to display its fields, and then drag the **ItemQty** field into the **VALUES** box.
- 6. On the PivotTable Tools **Analyze** tab, in the Active Field group, click the **Field Settings** button. The Value Field Settings dialog box opens.
- 7. In the Custom Name box, change the value to **Item Quantity**, and then click the **Number Format** button. The Format Cells box opens.
- 8. In the Category box, click **Number**, change the decimal places to **0**, click the **Use 1000 Separator** check box, and then click the **OK** button in each dialog box.
- 9. Expand the **Products** table, and then drag the **Category** field into the **COLUMNS** box.
- 10. Expand the **Customer Orders** table, and then drag the **OrderDate** field to the **ROWS** box.
- 11. Drag the left border of the PivotTable Fields pane to the left until you can view the name of the fields in the **ROWS** box.
- 12. In the fields section, click the **Customer Orders** table to display its fields. See Figure 11-25.

### Figure 11-25 PivotTable sales by year and product category

![](img/bfb362756a85d7209eea121a5a434438_735_0.png)

## Outlining a PivotTable with a Date Field

When you add a date field to a PivotTable, Excel automatically generates three new fields containing the date’s year, month, and quarter values. In this case, Excel added three new fields to the Customer Orders table named OrderDate (Month), OrderDate (Quarter), OrderDate (Year) containing the month, quarter, and year values for each customer order. The ROWS area now contains four fields—the three new fields and the OrderDate field—arranged in order from the most general (years) down to the most specific (dates). Finally, the order dates in the PivotTable row labels are displayed in outline view so you can view totals for individual years, quarters, months, and dates. Gabriel asks you to expand the outline to view the sales on January 2, 2016.

### To expand the outline for order dates:

- 1. Click the Expand Outline icon next to the 2016 row label to show the sales for each of the four quarters in that year.

- 2. Click the Expand Outline icon next to the Qtr1 label, and then click the Expand Outline icon next to the Jan label to drill the outline down to the individual January dates. The company sold 2,343 items in the first quarter of 2016 of which 889 were sold on January 2 and specifically 41 were sold on January 21. Of those 41 items, 21 were drums, 11 were hand percussion instruments, and 9 were sound effect instruments. See Figure 11-26.

### Figure 11-26 Expanded outline of the order dates

![](img/bfb362756a85d7209eea121a5a434438_736_0.png)

- 3. Click the Collapse Outline icon next to the 2016 label to collapse the outline to individual years.

Outline view is helpful but a bit unwieldy, displaying subcategories that may not be of interest. For example, if Gabriel wants to see only the 2016 first-quarter sales, the PivotTable does not need to show sales for other years or other quarters. To display only specific categories, you can create a hierarchy.

## Creating a Hierarchy of Fields

A hierarchy is an organization of fields that start with the most general and go down to the most specific. A Year, Month, and Date field is one example of a hierarchy. Another example is a hierarchy of products that range from a general classification down to individual product names. You define hierarchies within Power Pivot in Diagram view.

- * View the Data Model in Diagram view in the Power Pivot window.
- * Click the Create Hierarchy button in the table box to create a hierarchy for the table.
- * Specify a name for the hierarchy.
- * Drag fields into the hierarchy, arranged in order from the most general down to the most specific.

Gabriel wants you to create a hierarchy for the newly created OrderDate fields that were generated for the PivotTable and that are not part of the Data Model. You'll also create a hierarchy of fields relating to each product's category, subcategory, and description.

### To create hierarchies of the new date fields and the product fields:

- 1. On the ribbon, click the **Power Pivot** tab, and then in the Data Model group, click the **Manage** button to return to Power Pivot.
- 2. On the Home tab, in the View group, click the **Diagram View** button, if necessary, to switch to the Data Model to Diagram view.
- 3. Point to the **Customer Orders** table box, and then click the **Create Hierarchy** button in the upper-right corner of the table box. Excel creates a new entry in the Customer Orders field list named *Hierarchy1*.
- 4. With the name still selected, type **Date** as the new hierarchy name, and then press the **Enter** key. The Date is created. You will add fields to the hierarchy, starting with the most general field and ending with the most specific.
- 5. Drag the **OrderDate (Year)** field down and on top of the Date hierarchy entry. When you release the mouse button, the OrderDate (Year) field drops into the hierarchy.
- 6. Drag the **OrderDate (Quarter)** field below the OrderDate (Year) field in the hierarchy.
- 7. Drag the **OrderDate (Month)** field below the OrderDate (Quarter) field in the hierarchy.
- 8. Scroll up and drag the **OrderDate** field to the bottom of the hierarchy. The fields in the Date hierarchy start with the most general and end with the most specific. See Figure 11-27.

### Figure 11-27 Fields added to the Date hierarchy

Create Hierarchy button

Date hierarchy

hierarchy of date fields

![](img/bfb362756a85d7209eea121a5a434438_737_0.png)

Next, you'll create a hierarchy for each product's category, subcategory, and description.

### To create the Product hierarchy:

- 1. Select the **Products** table box, click the **Create Hierarchy** button, type **Product** as the new hierarchy name, and then press the **Enter** key.
- 2. Drag the following fields into the hierarchy in the order listed: **Category**, **Subcategory**, and **Description**.


### Figure 11-37 Multiple pie charts in Power View

![](img/bfb362756a85d7209eea121a5a434438_748_0.png)

Excel lays out the charts vertically, filling each column in the allotted space and then going to the next column for the next set of charts. You can define a different chart grid by clicking the LAYOUT tab and selecting the grid layout from the Grid Height and Grid Width buttons in the Multiples group.

Gabriel notes that the breakdown of the product sales at the five stores is very similar with the Washington, DC, store perhaps selling a higher percentage of drums. He asks you to explore whether the breakdown of products is consistent from one year to the next.

### To drill down and filter a column chart showing sales by year:

- 1. Click an empty area of the canvas to deselect the multiple pie chart visualization. The FIELDS box in the Power View Fields pane is empty, confirming you deselected the chart.
- 2. Click the **OrderDate (Year)** field in the Customer Orders table, and then click the **ItemQty** field in the Items Purchased table. The table of values added to the canvas is selected.
- 3. On the DESIGN tab, in the Switch Visualization group, click the **Column Chart** button, and then click **Stacked Column**.
- 4. Move the column to the bottom-right corner of the canvas, and then resize it so that you can easily view the columns and values.
- Next, you will drill down into the pie charts to display the breakdown of bongo drum sales by year and store.
- 5. In any of the five pie charts, double-click the slice representing **Drums** to display pie charts for drum categories.
- 6. In any of the five pie charts, double-click the slice representing **Bongos** (in the upper-right corner of each pie chart) to display pie charts for different categories of Bongo drums.
- 7. In the column chart, click the **2017** column to filter the charts to display only that year's data. Within each pie slice, the portion of the slice from 2017 sales is highlighted while the portion resulting from 2016 sales is grayed out. See Figure 11-38.

### Figure 11-38 Filtered pie charts

![](img/bfb362756a85d7209eea121a5a434438_749_0.png)

The filtered pie charts provide useful information to Gabriel about how the sales percentages per store have changed from 2016 to 2017. With filtered pie charts, the size of a slice increases relative to other slices if its percentage goes up while the slice decreases as the percentage goes down. For example, the percentage of Compact Bongo drums sold at the Indianapolis store increased during 2017, as indicated by the larger area given to it relative to area of the 2016 portion. On the other hand, sales of Natural Style bongos decreased in Indianapolis during 2017 relative to the 2016 levels.

## Written Communication: Data Visualization Best Practices

Data Visualization with Power View is an important tool for research and discovering trends and relationships. When choosing a data visualization for your audience, you want your pictures to tell a story, but be careful not to let the picture distort the data. Always consider what information the reader needs. Choose the visualization that presents the information readers need without cluttering a chart with secondary details. Successful data visualizations will give readers an aha moment as they intuitively grasp an important facet of your data and its implications. Your primary goal is to ensure that what readers take away from a Power View sheet is clear, accurate, and meaningful.

You have completed your work with Power View. Before you continue, you'll save the workbook.

### To close the Power View sheet and save the workbook:

- 1. Click the **Documentation** sheet tab to go to the Documentation sheet, closing the Power View sheet.
- 2. Save the workbook, but leave it open.

Note that Power View sheets are purely for interactive analysis. Excel does not retain any filtering or drawing you do with the data visualizations for the next time you open the workbook. If you want to preserve data explorations for later study, you can print your Power View sheets using the Print command on the File tab.

If you do not want to work with Power View in the future, you can restore the ribbon to its default arrangement, removing the Power View group and button from the Insert tab.

### To restore the Insert tab on the ribbon to its default arrangement:

- 1. If you want to remove the Power View group and button, right-click an empty spot on the ribbon, click **Customize the Ribbon** on the shortcut menu. The Excel Options dialog box opens.
- 2. Make sure **Insert** is selected in the Main tabs list, click the **Reset** button, and then click **Reset only selected Ribbon Tab**.
- 3. Click the **OK** button to confirm that you want to change of the Insert tab to its default state.

The final Power BI tool you'll apply to the World Rhythm data is Power Map.

## Visualizing Data with Power Map

**Power Map** is a 3-D visualization tool for charting data against a virtual globe. Using Power Map, you can often discover insights into data that might be hidden in other charts and diagrams. Like Power View, Power Map is an add-in that was installed when you activated PowerPivot.

A Power Map is not displayed as sheet within the workbook. Instead, it opens within a new window containing its own ribbon and menu commands. However, like the Data Model, a Power Map is attached within the workbook and can be accessed at any time using the Power Map tools.

The Power Map window is organized into four sections: The Tour Editor contains the list of maps in the Power Map window, each of which is called a **tour**. The Map pane displays the map of the data and includes controls to rotate and zoom in or out of the map. The Field Lists window contains the list of tables and fields that can be applied to the map. The Layer pane contains the fields used to construct a layout of graphic objects over the map. A single map can contain multiple layers.

Gabriel wants to see a map showing the location of the customers who purchased products from World Rhythm over the past two years. You will create a 3-D map using Power Map to display customer zip codes, which are stored in the CustZipCode field in the Customer Orders table.

### To use Power Map to display customer locations by zip codes:

- 1. On the ribbon, click the Insert tab, and then in the Tours group, click the 3D Map button. The Power Map window opens, showing a world map and a list of tables and fields in the Data Model.

- 2. In the Field List box, drag the CustZipCode field from the Customer Orders table into the Location box in the Layer pane. Power Map begins to populate the map with a marker for each location of a World Rhythm customer. See Figure 11-39. Note that your map might differ slightly from the map shown in the figure.

### Figure 11-39 Map of World Rhythm customers

![](img/bfb362756a85d7209eea121a5a434438_751_0.png)

Gabriel asks you change the markers representing each customer to columns whose heights represents the total number of items ordered by customers at each zip code.

- 3. Drag the ItemQty field from the Items Purchased table into the Height box in the layer pane.

- 4. Drag the StoreCity field from the Stores table into the Category box in the Layer pane to display the stores handling the customer orders in different colors.

- 5. Click the Zoom in button to zoom into the map.

**TIP** To view the map in a full screen, click the Play Tour button in the Tour group on the Home tab.

- 6. Use the rotational controls to rotate the map view in three dimensions, moving the viewpoint to above the Eastern seaboard of the United States, looking toward the northwest and use the zoom controls to zoom into the map.

- 7. Resize the Layer 1 box so that you can view more of the map, and then click the Tour Editor and Field List buttons in the View group on the HOME tab to close both the Tour Editor pane and the Field List box. See Figure 11-40.

### Figure 11-40 Customer locations for the five World Rhythm stores

![](img/bfb362756a85d7209eea121a5a434438_752_0.png)

- 8. On the ribbon, click the FILE tab, and then click Close to return to the Product Report workbook.

- 9. Save the Product Report workbook, and then close it.

Trouble? If Excel reports an error trying to save the workbook, close Excel and then restart it. Repeat Steps 1 through 9 to create and save the Power Map map.

# # Filtering Charts in a Power View Sheet

You could have easily created the bar and line charts using the usual Excel charting tools. However, the charts you created in Power View are linked, so that every marker on one chart acts as a filter for every other chart or map on the canvas. Gabriel wants you to filter the line chart values based on the store selected in the bar chart.

**TIP**
You can also drop a category field into the Filters area and then select the category of values to view in the charts.

+   **To filter the line chart:**
+   
+   1. In the bar chart, click the top bar to select the Brooklyn bar and gray out the other bars. The line chart is filtered to show only the sales in Brooklyn store. Except for July, the Brooklyn store showed a significant increase in sales from 2016 to 2017.
+   
+   2. Click each of the bars representing the Chicago, Philadelphia, and Washington stores to select that store and deselect the others.
+   
+   3. Click the **Indianapolis** bar. The Indianapolis store constantly underperformed in 2017, with its December sales significantly lagging. See Figure 11-35.

# Figure 11-35 Line chart filtered

![](bbox=[0.3, 0.42, 0.93, 0.72])

+   4. Click the **Indianapolis** bar to remove the filter from the Power View sheet and show the sales from all five stores.

Another way to filter the charts in a Power View sheet is to drill down into a chart. You can drill down into charts when the chart element contains a hierarchy of fields. Drilling down does not affect the other charts on the canvas—they will still display the total sales for all products. Only filtering modifies the other charts and maps. Gabriel wants you to add a stacked column chart of sales broken down by the hierarchy of product fields and then drill down the product fields.
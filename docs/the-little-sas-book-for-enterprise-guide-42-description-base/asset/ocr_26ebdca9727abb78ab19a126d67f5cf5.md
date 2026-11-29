After choosing an operator, choose a value or values for your filter condition. You can type the values in the **Values** box or let SAS Enterprise Guide help you select the values. Click the down-arrow next to the **Values** box. In the window that opens, click **Get Values** and you will see a list of all possible values for the column you selected. Note that if you have large data tables, or lots of possible values, it can take a very long time to retrieve the values. Highlight one or more values by holding down the control (CTRL) key as you select values. In this example, select NA and SA, and then click **OK**. The values will be inserted into the **Values** box of the New Filter wizard. If you want to compare the value of the column being filtered to the value in a different column, then you can click the **Columns** tab to get a list of available columns and insert the column into the filter. This is not an option for the **In a list** operator.

![](bbox=[0.441, 0.127, 0.853, 0.386])

![](bbox=[0.624, 0.273, 0.812, 0.427])

Once you have set the filter condition, click **Next** to see a summary of your filter in the second window (not shown), then click **Finish**. The filter will appear on the **Filter Data** tab of the Query Builder window. In this case, the filter selects all rows from the Volcanoes table (t1) where Region has the value of NA or SA. Click **Run** to run the query.

![](bbox=[0.571, 0.441, 0.853, 0.627])

| Volcano | Country | Region | Height | Activity |
|---|---|---|---|---|
| Etna | Italy | NA | 3357 | Extinct |
| Cotopaxi | Ecuador | SA | 5897 | Extinct |
| Illimani | Bolivia | SA | 6468 | Extinct |
| Lassen | USA | NA | 3187 | Active |
| Poas | Costa Rica | NA | 2708 | Active |
| Popocatepetl | Mexico | NA | 5426 | Active |
| Reventador | Ecuador | SA | 3562 | Active |
| Sabancaya | Peru | SA | 5976 | Active |
| Shishaldin | USA | NA | 2857 | Active |
| St Helens | USA | NA | 2549 | Active |
| Villarrica | Chile | SA | 2847 | Active |

**Results** Here is the data table produced by the query. Only the volcanoes from North and South America are included.
The Items Purchased table has three fields. The OrderID field identifies in which order the product was purchased, the ItemID field identifies the product, and the ItemQty provides the quantity of the product purchased on that order. Though not shown in the dialog box, this table has 21,418 records—one for each product purchase from the World Rhythm stores over the past two years. Gabriel wants you to load this large table into the Data Model.

# Exploring the Data Model

The Data Model is a database attached to an Excel workbook that provides many of the tools found in database programs such as Microsoft Access. Because the Data Model is part of the workbook, its contents are immediately available to PivotTables, PivotCharts, and other Excel tools. Data stored in the Data Model is compressed, resulting in a smaller file than if the data were stored in an Excel table. Compressing the data also means that queries run faster and PivotTables load more quickly. However, the Data Model contents are not visible in the workbook. To view them, you must use Power Pivot, an Excel add-in for managing database tables and defining table relationships. You use the Query Editor to establish a connection between the data source and the Data Model.

Gabriel wants you to connect the Items Purchased table in the World Rhythm database to the Data Model.

+   To load Items Purchased table into the Data Model:
+   1. In the Navigator dialog box, click the Load button arrow, and then click Load To. The Load To dialog box opens.
+   2. Click the Only Create Connection option button. This creates a connection to the Items Purchased table but does not load that data into an Excel table in the workbook.
+   3. Click the Add this data to the Data Model check box. See Figure 11-17.

![](bbox=[0.18, 0.58, 0.94, 0.9])
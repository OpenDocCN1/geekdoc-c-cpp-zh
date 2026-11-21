# Figure 11-22 Create PivotTable dialog box

![](bbox=[0.43, 0.14, 0.8, 0.38])

Data Model selected as the data source for the PivotTable

PivotTable will be inserted in cell A4 of the Products Sold by Store worksheet

+   4. Click the OK button to insert the PivotTable. The four tables from the Data Model are listed in the PivotTable Fields pane.

# Working with Fields from Multiple Tables

The PivotTable Fields pane lists all of the tables in the Data Model in the fields section. To view the fields within each table, you click the table name. To add a field to the PivotTable, you drag the field name from any of the tables to the FILTERS, COLUMNS, ROWS, or VALUES boxes in the PivotTable Fields pane. Because you established table relationships, fields from one table will be automatically matched to corresponding records in another table.

Gabriel wants the PivotTable to show the sum of the quantity of products sold at each store. To do this, you will add the following to the PivotTable: the ItemQty field from the Items Purchased table, the StoreCity field from the Stores table, and the Category field from the Products table.

# To create a PivotTable of the products sold by store:

+   1. In the PivotTable Fields pane, click Items Purchased to display the table’s field list.

+   2. In the field list, drag the ItemQty field to the VALUES box. The PivotTable displays the Sum of ItemQty field, showing that 29,979 items were sold during the two-year period.

+   3. On the PivotTable Tools Analyze tab, in the Active Field group, click the Field Settings button. The Value Field Settings dialog box opens so you can format the Sum of ItemQty field value.

+   4. In the Custom Name box, enter Quantity Sold.

+   5. Click the Number Format button to open the Format Cells dialog box, click Number in the Category box, reduce the number of decimal places to 0, click the Use 1000 Separator(,) check box, and then click the OK button in each dialog box. The PivotTable shows the formatted value.
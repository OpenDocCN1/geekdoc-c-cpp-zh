```
ForeColor="#333333" GridLines="None">
<!- - Inner content removed for clarity - ->
</asp:GridView>
```

Each of the columns from the Customers table of the Northwind database is defined in the control through the use of the `<asp:BoundField>` control, a subcontrol of the `GridView`. The `BoundField` control enables you to specify the header text of the column through the use of the `HeaderText` attribute. The `DataField` attribute actually ties the values displayed in this column to a particular value from the Customers table, and the `SortExpression` attribute should use the same values for sorting — unless you are sorting on a different value than what is being displayed.

Ultimately, when you run your page it should look similar to what is shown in Figure 21-18.

![](bbox=[0.1, 0.29, 0.7, 0.6])

FIGURE 21-18

Now let's expand upon the previous example by allowing for the editing and deletion of records that are displayed in the gridView. If you are using the Visual Studio SqlDataSource Configuration Wizard to accomplish these tasks, then you need to take some extra steps beyond what was shown in the preceding `GridView` example.

You can continue working the page created earlier. The sample project contains a new page, Demo02-SqlWithUpdate.aspx, with the code and markup you are about to add.

Go back to the `SqlDataSource` control on the design surface of your page and pull up the control's smart tag. Select the Configure Data Source option to reconfigure the `SqlDataSource` control to enable the editing and deletion of data from the Customers table of the Northwind database.

To do this, go through the wizard again, but when you get to the Configure the Select Statement screen click the Advanced button. This will pull up the Advanced SQL Generation Options dialog, shown in Figure 21-19.

![](bbox=[0.5, 0.73, 0.9, 0.93])

FIGURE 21-19
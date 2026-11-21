
## The first page of the Configure Data Source wizard

![](img/5851b0288f4f8850a77a096ee3768af3_156_0.png)

## How to create an SQL data source

- 1. In the Web Forms Designer, open the Data group of the Toolbox and drag the SqlDataSource control to the form in either Design or Source view.
- 2. Select Configure Data Source from the smart tag menu for the data source, which displays the Configure Data Source dialog box shown above.
- 3. From the drop-down list, select the database file or connection string that you want to use, and click Next.
- 4. If this is the first time you're connecting to the database file, a dialog box asks whether you want to save the connection to the application configuration file. Then, leave the Yes box checked, enter a name for the connection, and click Next.
- 5. Complete the Configure Data Source wizard as described in the next figure.

## Description

- * Before you create a *data source* for a local database file, you must add the database file to the App_Data folder.
- * Data source controls are visible in the Designer, but don't show when the web site runs.

## How to configure an SQL data source

The previous figure showed you how to complete the first page of the Configure Data Source wizard by selecting the SQL database file to use. Figure 4-10 shows you how to complete the rest of the Configure Data Source wizard. The second page of the wizard, shown in this figure, lets you specify the query that retrieves data from the database.

To create a query, you can code an SQL Select statement. Or, you can choose columns from a single table or view and let the wizard generate the Select statement for you. For now, we’ll use the second technique.

To select columns from a table, use the Name drop-down list to select the table you want to select the columns from. Then, check each of the columns you want to retrieve in the Columns list. In this figure, I chose the Products table and selected six of its columns. As you check the columns, the wizard creates an SQL Select statement that’s shown in the text box at the bottom of the dialog box.

The first two buttons to the right of the Columns list let you specify additional options for selecting data. If you want to select just the rows that meet certain criteria, click the WHERE button and specify the criteria you want. Or, if you want to specify a sort order, click the ORDER BY button and choose the columns you want the data sorted by. In this figure, I used the ORDER BY button to specify that the data should be sorted on the Name column, so the Select statement includes an Order By clause.

When you finish specifying the data you want the data source to retrieve, click Next. This takes you to the last page of the wizard, which includes a Test Query button. If you then click this button, the wizard retrieves the data that you have specified. You can then look over this data to make sure it’s what you expected. If it isn’t, click the Previous button and adjust the query. If it is, click Finish.

## The second page of the Configure Data Source wizard

![](img/5851b0288f4f8850a77a096ee3768af3_158_0.png)

## The aspx code for an SQL data source control

```
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
    SelectCommand="SELECT [ProductID], [Name], [ShortDescription],
    [LongDescription], [ImageFile], [UnitPrice]
    FROM [Products] ORDER BY [Name]">
</asp:SqlDataSource>
```

## Description

- The Configure Data Source wizard lets you create a query using SQL. You can enter the Select statement for the query directly, or you can let the wizard construct the Select statement from your selections.
- You can click the WHERE button to specify one or more conditions that will be used to select the records.
- You can click the ORDER BY button to specify a sort order for the records.
- You can click the Advanced button to include Insert, Update, and Delete statements for the data source.
- When you click the Next button, you are asked whether you want to preview the data that's going to be returned by the data source. To do that, click Test Query.

## How to bind a drop-down list to a data source

Once you've created a data source, you can _bind_ it to a drop-down list, as shown in figure 4-11. To start, select the Choose Data Source command from the smart tag menu for the drop-down list. Then, when the Data Source Configuration Wizard is displayed, choose the data source in the first drop-down list. In this figure, I chose SqlDataSource1, the data source that was created in the previous figures.

Next, select the column that provides the data you want displayed in the drop-down list. The column that you select here is used for the drop-down list's DataTextField property. In this figure, I chose the Name column so the drop-down list displays the name of each product in the data source.

Finally, select the column that you want to use as the value of the item selected by the user. The column you select here is used for the list's DataValueField property, and the value of that column can be retrieved by using the list's SelectedValue property. In this figure, I selected the ProductID column. As a result, the program can use the SelectedValue property to get the ID of the product selected by the user.

## The Data Source Configuration Wizard dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_160_0.png)

## The aspx code for a drop-down list that's bound to a data source

```
<asp:DropDownList ID="ddlProducts" runat="server" AutoPostBack="True" DataSourceID="SqlDataSource1" DataTextField="Name" DataValueField="ProductID"> </asp:DropDownList>
```

## Attributes for binding a drop-down list

| Attribute | Description |
|---|---|
| DataSourceID | The ID of the data source that the drop-down list should be bound to. |
| DataTextField | The name of the data source field that should be displayed in the drop-down list. |
| DataValueField | The name of the data source field whose value should be returned by the SelectedValue property of the drop-down list. |

## Description

- * You can bind a drop-down list to a data source so the list automatically displays data retrieved by the data source.
- * You can use the Data Source Configuration Wizard dialog box to configure the data binding for a drop-down list. To display this dialog box, select the Choose Data Source command from the list's smart tag menu.
- * Alternatively, you can use the Properties window or edit the aspx code directly to set the data binding attributes for a drop-down list.

## How to use C# code to get data from a data source

For the Shopping Cart application to work, it must retrieve the data for the product selected by the user from the drop-down list. Although there are several ways to do that, none of them are easy.

One way is to create a second data source that queries the database again to retrieve the data for the selected product, and then use a special type of ASP.NET server control called a DetailsView control that is bound to this second data source. You’ll learn how to do that in section 3.

Another way is to write code that retrieves the product data from the existing SQL data source. That’s the technique that the Shopping Cart application uses. However, to make this work, you must use the classes, methods, and properties that are summarized in figure 4-12.

The example in this figure shows how to retrieve data from a row that matches the ProductID value returned by the SelectedValue property of the drop-down list. First, you use the Select method of the SqlDataSource class with the Empty argument to retrieve all of the rows specified by the data source from the underlying SQL database. Then, because the return type of this method is IEnumerable, you must cast the returned object to a DataView object so you can use the methods of that class.

Once you have the rows in a DataView object, you can use the RowFilter property to filter the rows so only the row selected by the user is available. To do that, you build a filter expression that lists the column name and value. For example, ProductID=jar01 filters the data view so only the row whose ProductID column contains jar01 is included. The second statement in this figure creates a filter expression for the ID of the product the user selected.

Once you’ve filtered the DataView object so only the selected row is available, you can use two indexes to retrieve the data for a column. The first index identifies the only row that has been selected, so its value is 0, and this row is returned as a DataRowView object. Then, you can specify the index of the column you want to retrieve from the row, either as a string that provides the column name or as the index position of the column. In this example, column names are used for the columns that need to be retrieved. (Although using an index value is a little more efficient, specifying the column name makes the code more understandable.)

Once you establish the row and column index for each value, all that remains is to cast this value to the appropriate type. In this example, all of the columns except the UnitPrice column are cast to strings using their ToString methods, and the UnitPrice column is cast to a decimal type.

In this example, the values that are retrieved from the data source are stored in local variables. Later in this chapter, though, you will see similar code that retrieves these values and stores them in a Product object.

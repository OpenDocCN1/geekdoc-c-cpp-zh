```
35\tprivate void sortByPriceButton_Click(object sender, EventArgs e)\n36\t{\n37\t\tthis.productTableAdapter.FillByPrice(this.productDataSet.Product);\n38\t}\n39\n40\tprivate void unitsGreater100Button_Click(object sender, EventArgs e)\n41\t{\n42\t\tthis.productTableAdapter.FillByUnits(this.productDataSet.Product);\n43\t}\n44\n45\tprivate void averagePriceButton_Click(object sender, EventArgs e)\n46\t{\n47\t\t// Declare a variable to hold the average price.\n48\t\tdecimal averagePrice;\n49\n50\t\t// Get the average price.\n51\t\taveragePrice = (decimal) this.productTableAdapter.AveragePrice();\n52\n53\t\t// Display the average price.\n54\t\tMessageBox.Show("Average price of all items: " +\n55\t\t\taveragePrice.ToString("C"));\n56\t}\n57\n58\t}
```

# Query Parameters

SQL queries can accept arguments. Just as with regular methods, arguments are passed into parameter variables. In an SQL statement, a parameter variable begins with the @ symbol. The following statement shows an example:

```
Select * From Product Where Price < @priceValue
```

This statement retrieves all the rows in which the Price column is less than the value of the priceValue parameter. Here is another example:

```
Select * From Product\nWhere Price < @priceValue And Units_On_Hand < @unitsValue
```

This statement retrieves all the rows in which the Price column is less than the value of the @priceValue parameter and the Units_On_Hand column is less than the value of the @unitsValue parameter.

When you call the table adapter method for an SQL query, you have to pass arguments for any parameters that are used in the query. In Tutorial 11-8, you create an application that gets a value from the user and passes that value as an argument to an SQL query.

# Tutorial 11-8:\nCreating the Product Search Application

In this tutorial, you create an application that displays the Product table from the ProductDB.mdf database in a DataGridView control. The user will be able to enter a value into a text box and search for all items that contain that value in their description.

+   Step 1: Start Visual Studio. Create a new Windows Forms Application project named Product Search.

![](bbox=[0.142, 0.843, 0.182, 0.882])

Tutorial 11-8:\nCreating the\nProduct\nSearch\nApplication
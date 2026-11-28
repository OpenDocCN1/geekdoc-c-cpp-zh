# SQL Math Functions

SQL provides several functions for performing calculations. For example, the Avg function calculates the average value in a particular column. Here is an example Select statement using the Avg function:

```
Select Avg(Price) From Product
```

This statement produces a single value: the average of all the values in the Price column. Because we did not use a Where clause, it uses all the rows in the Product table in the calculation. Here is an example that calculates the average price of all the items having a product number that begins with "20":

```
Select Avg(Price) From Product Where Product_Number LIKE '20%'
```

Another of the mathematical functions is Sum, which calculates the sum of a column's values. The following statement, which is probably not very useful, calculates the sum of the values in the Price column:

```
Select Sum(Price) From Product
```

The Min and Max functions determine the minimum and maximum values found in a column. The following statement gives the minimum value in the Price column:

```
Select Min(Price) From Product
```

The following statement gives the maximum value in the Price column:

```
Select Max(Price) From Product
```

The Count function can be used to determine the number of rows in a table, as demonstrated by the following statement:

```
Select Count(*) From Product
```

The * simply indicates that you want to count entire rows. Here is another example, which gives the number of items with a price greater than 50.0:

```
Select Count(*) From Product Where Price > 50.0;
```

In Tutorial 11-7, you will add another query to the table adapter in the Product Queries application. The new query will display average price of all the items in the database.

VideoNote Tutorial 11-7: Creating the Product Queries Application

# Tutorial 11-7: Creating the Product Queries Application

In this tutorial, you add a query to the Product Queries application that returns the average price of all the items in the Product table. You also add a button to the application's form that executes the query and displays its result.

Step 1: Make sure the Product Queries project is open in Visual Studio from the previous tutorial.

Step 2: In the Solution Explorer, double-click the ProduceDataSet.xsd entry. This opens the dataset schema description. Right-click the area that reads ProductTableAdapter. In the pop-up menu, select Add and then click Query... (Or, if you see Add Query... on the pop-up menu, select it.)

Step 3: The TableAdapter Query Configuration Wizard appears next. Make sure Use SQL Statements is selected and then click Next >.
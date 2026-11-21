# ## How to work with parameterized queries

In the last chapter, you learned how the Data Source Configuration Wizard uses parameters in the SQL statements it generates. A query like this that contains parameters is called a parameterized query. In the topics that follow, you’ll learn one way to create parameterized queries for your forms.

# ## How to create a parameterized query

For some applications, such as the Product Maintenance application presented in the previous chapter, it’s acceptable (or even preferable) to fill the table in the dataset with every row in the database table. However, if a database table contains many columns and rows, this can have a negative impact on the performance of your application. In addition, for some types of applications, you will only want to allow the user to retrieve certain rows from a table. In either case, the solution is to use a parameterized query.

Fortunately, Visual Studio provides an easy way to create a parameterized query, as shown in figure 19-4. When you use this technique, Visual Studio generates a toolbar that lets the user enter the parameters for the query. It also generates the code that fills the table in the dataset with the results of the query.

To create a parameterized query, you can begin by displaying the smart tag menu for any control that’s bound to the data source. Then, you can select the Add Query command from this menu. When you do, Visual Studio will display a Search Criteria Builder dialog box like the one shown here. This dialog box lets you enter the name and parameters for the query.

By default, a query is named FillBy, but you can change it to anything you want. I recommend that you name a query based on the function it performs. In this figure, for example, the query has been named FillByCustomerID because it will be used to retrieve a customer row based on the customer ID.

After you enter the query name, you can modify the Where clause of the query so it includes one or more parameters. In SQL Server, you specify a parameter by coding an @ sign in front of the parameter name. In this figure, for example, the query will return all rows where the value in the CustomerID column equals the value of the @CustomerID parameter.

When you finish specifying the query in the Search Criteria Builder dialog box, Visual Studio automatically adds a toolbar to your form. This toolbar contains one or more text boxes that let the user enter the parameters that are needed by the query and a button that lets the user execute the query. You can see this toolbar in the Customer Maintenance form shown in this figure.

Using this toolbar, the user can retrieve a single row that contains the customer data by entering the ID for the customer and then clicking the FillByCustomerID button. In this figure, for example, the user has displayed the row for the customer with an ID of 35. That’s why the binding navigator toolbar shows that only one row exists in the Customers data table.
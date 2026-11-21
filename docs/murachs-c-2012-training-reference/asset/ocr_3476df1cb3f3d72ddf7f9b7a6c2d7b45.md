# # How to use the Dataset Designer

The Dataset Designer lets you work with a dataset schema using a graphic interface. In the topics that follow, you'll learn some basic skills for working with the Dataset Designer.

# ## How to view the schema for a dataset

To learn more about a dataset, you can display its schema in the Dataset Designer. In figure 18-16, for example, you can see the schema for the MMABooks dataset used by the Customer Maintenance application. For this simple application, this dataset contains just the Customers table since this is the only table used by the application. The key icon in this table indicates that the CustomerID column is the primary key for the table.

For each table, the dataset schema also includes a table adapter that lists the queries that can be used with that table. Each table adapter includes at least a main query named Fill that determines the columns that are used when you drag the table from the Data Sources window. This query is also used to generate the Insert, Update, and Delete statements for the table. In addition, the table adapter includes any other queries you’ve defined for the table. You’ll learn more about defining additional queries in the next chapter.

If you click on a table adapter in the Dataset Designer, you’ll see that its properties in the Properties window include the ADO.NET objects that the table adapter defines. That includes a Connection object, as well as SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand objects. If you expand any of these command objects, you can look at the CommandText property that defines the SQL statement it executes. In this figure, for example, you can see the beginning of the Select statement for the SelectCommand object that’s used by the Fill query of the table adapter for the Customers table. If you click on the ellipsis button for this property, you can work with the query using the Query Builder as shown in the next figure.

Note that the Dataset Designer also makes it easy to set the properties for a column in a table that’s in the dataset. To do that, just select a column and use the Properties window. For instance, you can use this technique to set the DefaultValue property for a column in the dataset, which is something that you often have to do.
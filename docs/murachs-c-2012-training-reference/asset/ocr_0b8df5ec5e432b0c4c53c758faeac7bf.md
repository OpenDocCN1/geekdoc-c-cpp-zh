# The schema displayed in the Dataset Designer

![](bbox=[0.117, 0.112, 0.843, 0.506])

# Description

+   - To view the schema for the dataset of a data source, double-click on the schema file for the dataset (.xsd) in the Solution Explorer, or select the schema file and then use the View>Designer command. The schema is displayed in the Dataset Designer.
+   - To view the properties for a table adapter in the Properties window, select the table adapter in the Dataset Designer. These properties include the Connection object that's used to connect to the database, and the SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand objects that are used to work with the data in the database.
+   - To view the properties for a query, select the query in the Dataset Designer.
+   - For each table adapter, the query named Fill is the main query. This query determines the columns that are used when you drag a table from the Data Sources window onto a form. The Insert, Update, and Delete statements for the table are also based on this query.
+   - To work with the SQL statement in a CommandText property, you can click on the ellipsis button that appears when that property is selected. This displays the statement in the Query Builder, which you'll learn about in the next figure.
+   - To view and set the properties for a column in a table, select the column. This is an easy way to set the DefaultValue property for a column.
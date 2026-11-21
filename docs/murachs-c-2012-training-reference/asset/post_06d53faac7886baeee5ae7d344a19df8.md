
## How to save a connection string in the app.config file

default when you select a data source will be the one you want to use. If you select the Microsoft SQL Server or Microsoft SQL Server Database File data source, for example, the data provider will default to .NET Framework Data Provider for SQL Server.

You can also check the Always Use This Selection option if you want to use the selected data provider by default. Then, if you ever need to create a connection for a different type of database, you can click the Change button in the Add Connection dialog box to display the Change Data Source dialog box again. If you want to create a connection for an Access database, for example, you can select the Microsoft Access Database File data source to use the OLE DB data provider.

After you select or create a data connection, the fourth step of the Data Source Configuration Wizard is displayed. This step, shown in figure 18-5, asks whether you want to save the connection string in the application configuration file (app.config). In most cases, that’s what you’ll want to do. Then, any table adapter that uses the connection can refer to the connection string by name. That way, if the connection information changes, you only need to change it in the app.config file. Otherwise, the connection string is stored in each table adapter that uses the connection, and you’ll have to change each table adapter if the connection information changes.

This figure also shows how the connection string is stored in the app.config file. Although this file contains XML data, you should be able to understand it even if you don’t know XML. Here, for example, you can see that the connectionStrings element contains an add element that contains three attributes. The first attribute, name, specifies the name of the connection string, in this case, MMABooksConnectionString. The second attribute, connectionString, contains the actual connection string. And the third attribute, providerName, identifies the data provider, in this case, SqlClient. Note that, in this example, the database file has been added to the project, so the connection string refers to the file in the data directory for the project.

## The fourth step of the Data Source Configuration Wizard

![](img/02fb839fef7d0d6dbcc9389ed7c298da_572_0.png)

## The information that's stored in the app.config file

```
<connectionStrings>
    <add name="ProductMaintenance.Properties.Settings.MMABooksConnectionString"
         connectionString="Data Source=(LocalDB)\v11.0;
         AttachDbFilename=|DataDirectory|\MMABooks.mdf;
         Integrated Security=True;
         Connect Timeout=30"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

## Description

- By default, the connection string is saved in the application configuration file (app.config). If that's not what you want, you can remove the check mark from the Yes option in the fourth step of the Data Source Configuration Wizard shown above.
- If you don't save the connection string in the app.config file, the string is specified for the connection of each table adapter you create from the data source. Because of that, we recommend you always save the connection string in the app.config file. Then, only the name of the connection string is stored in the connection for each table adapter.
- You can also enter the name you want to use for the connection string in this dialog box. By default, the connection string is given a name that consists of the database name appended with “ConnectionString”.

## How to choose database objects for a data source

Figure 18-6 shows how you can use the last step of the Data Source Configuration Wizard to choose the database objects for a data source. This step lets you choose any tables, views, stored procedures, or functions that are available from the database. In some cases, you can just select the table you need from the list of tables that are available from the database. Then, all of the columns in the table are included in the dataset.

If you want to include selected columns from a table, you can expand the node for the table and select just the columns you want. In this figure, for example, the node for the Products table has been expanded and the three columns that will be used by the Product Maintenance application in this chapter are selected. Note that although this application will allow data to be added to the Products table, the OnHandQuantity column can be omitted because it’s defined with a default value in the database. So when a new row is added to the database, the database will set this column to its default value.

If you include a column with a default value in a dataset, you need to realize that this value isn’t assigned to the column in the dataset, even though the dataset enforces the constraints for that column. For instance, the OnHandQuantity column in the MMABooks database has a default value of zero and doesn’t allow nulls. But if you include this column in the dataset, its definition will have a default value of null and won’t allow nulls. As a result, an exception will be thrown whenever a new row is added to the dataset with a null value for the OnHandQuantity column.

This means that the application must provide an acceptable value for the OnHandQuantity column. One way to do that is to provide a way for the user to enter a value for the column. Another way is to use the Dataset Designer to set the DefaultValue property for this column as described in this figure. You’ll learn more about working with the Dataset Designer later in this chapter.

In a larger project, you might want to include several tables in the dataset. Then, the dataset will maintain the relationships between those tables whenever that’s appropriate. Or, you might want to use views, stored procedures, or functions to work with the data in the database. If you have experience working with views, stored procedures, and functions, you shouldn’t have any trouble understanding how this works. Otherwise, you can get another book such as Murach’s SQL Server 2012 for Developers to learn more about working with these types of objects.

## The last step of the Data Source Configuration Wizard

![](img/02fb839fef7d0d6dbcc9389ed7c298da_574_0.png)

## Description

- In the last step of the Data Source Configuration Wizard, you can choose the database objects that you want to include in the dataset for your project.
- In this step, you can choose from any tables, views, stored procedures, or functions that are available from the database. In addition, you can expand the node for any table, view, stored procedure, or function and choose just the columns you want to include in the data source.
- You can also enter the name you want to use for the dataset in this dialog box. By default, the name is the name of the database appended with “DataSet”.

## How to work with columns that have default values

- If a column in a database has a default value, that value isn’t included in the column definition in the dataset. Because of that, you may want to omit columns with default values from the dataset unless they’re needed by the application. Then, when a row is added to the table, the default value is taken from the database.
- If you include a column that’s defined with a default value, you must provide a value for that column whenever a row is added to the dataset. One way to do that is to let the user enter a value. Another way is to display the Dataset Designer as described in figure 18-16, click on the column, and use the Properties window to set the DefaultValue property.

## The schema file created by the Data Source Configuration Wizard

After you complete the Data Source Configuration Wizard, the new data source is displayed in the Data Sources window you saw in figure 18-1. In addition to this data source, Visual Studio generates a file that contains the schema for the DataSet class. This file defines the structure of the dataset, including the tables it contains, the columns that are included in each table, the data types of each column, and the constraints that are defined for each table. It is listed in the Solution Explorer window and is given the same name you specified for the dataset in the last step of the Data Source Configuration Wizard with a file extension of .xsd. In figure 18-7, for example, you can see the schema file named MMABooksDataSet.xsd. As you'll learn later in this chapter, you can view a graphic representation of this schema by double-clicking on this file.

Beneath the schema file, the Solution Explorer displays the file that contains the generated code for the DataSet class. In this figure, this code is stored in the MMABooksDataSet.Designer.cs file. When you create bound controls from the data source as shown in this chapter, the code in this class is used to define the DataSet object that the controls are bound to. Although you may want to view this code to see how it works, you shouldn't change it. If you do, the dataset may not work correctly.

By the way, you should know that a dataset that's created from a dataset class like the one shown here is called a typed dataset. The code in the dataset class makes it possible for you to refer to the tables, rows, and columns in the typed dataset using the simplified syntax you'll see in this chapter and the next chapter. In contrast, when you use an untyped dataset, you have to refer to the tables, columns, and rows through the collections that contain them. In this book, you'll learn only how to create and work with typed datasets.

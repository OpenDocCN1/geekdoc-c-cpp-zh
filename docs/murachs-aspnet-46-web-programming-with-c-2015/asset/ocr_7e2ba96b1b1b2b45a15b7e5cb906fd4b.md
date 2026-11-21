# How to create and use data sources

To connect to a database and work with its data, you can use an ASP.NET control called a _data source_. To illustrate how this works, the following topics show you how to work with a data source control called SqlDataSource. This control can be used to retrieve data from a SQL database file, such as a Microsoft SQL Server LocalDB database file.

# How to create a SQL data source

ASP.NET provides several data source controls in the Data group of the Toolbox, including the SqlDataSource control. Figure 4-8 shows how to create this type of data source.

If you are going to use the SQL data source to connect to a local database file, you must first create a database and add it to the App_Data folder of the web application. For example, the Shopping Cart application for this chapter has a SQL Server database file named Halloween.mdf in the App_Data folder.

Since the data source isn't displayed on the page when the application is run, it doesn't matter where you place it on the page. However, if the data source is going to be bound to a control, it makes sense to place it near that control.

After you add the SQL data source to the page, its smart tag menu is displayed. Then, you can choose the Configure Data Source command to bring up the first page of the Configure Data Source wizard, which is shown in this figure. From this dialog box, you select the database file you want to use for the data source.

Once you've selected the data source, you must configure the data source as described in the next figure. Then, you can bind it to a control such as a drop-down list as described in the figure after that.
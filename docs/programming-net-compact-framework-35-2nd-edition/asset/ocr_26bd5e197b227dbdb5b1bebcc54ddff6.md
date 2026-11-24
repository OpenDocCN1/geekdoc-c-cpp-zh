database while transferring data. Do not confuse this meaning of the term *connected* with being connected to a network. Throughout this chapter, when we use the term *connected*, we mean connected to the data source, such as a SQL Server or SQL Server CE database.

In a three-layer approach, you bring the data into a memory-resident data set, perhaps manipulate the data as it resides in the data set, and then bind some or all of the data to controls on its form. Changes that the user makes to the data in the form are automatically propagated back to the data set; class methods then propagate changes from the data set to the database (see Figure 6.2). This is often referred to as the *disconnected approach*, meaning that the application is not connected to the database while it is accessing the data in the data set.

# 6.1.2 The ADO.NET Classes

Table 6.3 presents an overview of the classes you can use to access SQL Server CE databases. We discuss many of these classes in detail later in this chapter. They fall into four general categories:

+   1. File system classes
+   2. Provider-specific ADO.NET classes
+   3. Provider-independent ADO.NET classes
+   4. Data-bindable control classes

# TABLE 6.3: Classes for Accessing, Maintaining, and Displaying Data

| Category | Class | Purpose and Comments |
| :--- | :--- | :--- |
| File system classes* | Directory | To create, delete, move, and detect directories |
| | File | To create, delete, move, copy, and detect files |
| Provider-specific classes for SQL Server CE and SQL Server* | SqlCeEngine | To create and compact a SQL Server CE database |
| | SqlCeConnection, SqlConnection | To open a connection to a database. Only one open connection per SQL Server CE database is allowed at a time |
| | SqlCeCommand, SqlCommand | To submit a SQL statement to the database. Contains the connection object |
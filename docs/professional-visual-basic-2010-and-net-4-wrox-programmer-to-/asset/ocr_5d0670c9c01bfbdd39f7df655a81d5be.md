![](bbox=[0.145, 0.085, 0.795, 0.385])

# FIGURE 10-1

The DataSet is the core component of the disconnected architecture of ADO.NET. It is explicitly designed for data access independent of any data source. As a result, it can be used with multiple and differing data sources, with XML data, or even to manage data local to an application such as an in-memory data cache. The DataSet contains a collection of one or more DataTable objects made up of rows and columns of data, as well as primary key, foreign key, constraint, and relation information about the data in the DataTable objects. It is basically an in-memory database, but what sets it apart is that it doesn’t care whether its data is obtained from a database, an XML file, a combination of the two, or somewhere else. You can apply inserts, updates, and deletes to the DataSet and then push the changes back to the data source, no matter where the data source lives! This chapter offers an in-depth look at the DataSet object family.

The other core element of the ADO.NET architecture is the .NET data provider, whose components are designed for data manipulation (as opposed to data access with the DataSet). These components are listed in Table 10-2.

The DataAdapter uses Command objects to execute SQL commands at the data source, both to load the DataSet with data and to reconcile changes made to the data in the DataSet with the data source. You will take a closer look at this later in the detailed discussion of the DataAdapter object.

> .NET data providers can be written for any data source, though this is a topic beyond the scope of this chapter.

# TABLE 10-2: .NET Data Provider Components

| OBJECT | ACTIVITY |
| :--- | :--- |
| Connection | Provides connectivity to a data source |
| Command | Enables access to database commands to return and modify data, run stored procedures, and send or retrieve parameter information |
| DataReader | Provides a high-performance, read-only stream of data from the data source |
| DataAdapter | Provides the bridge between the DataSet object and the data source |
You can use the try ... catch block to handle those Exceptions in your applications to avoid an unnecessary debug process as your project runs.

# 3.4.6 DataSet Component

The DataSet, which is an in-memory cache of data retrieved from a database, is a major component of the ADO.NET architecture. The DataSet consists of a collection of DataTable objects that you can relate to each other with DataRelation objects. In other words, a DataSet object can be considered as a table-collector that contains a set of data tables with the DataRelation as a bridge to relate all tables together. The relationship between a DataTable and a set of DataTable objects can be defined as follows:

+   - A DataSet class holds a data table collection, which contains a set of data tables or DataTable objects, and the Relations collection, which contains a set of DataRelation objects. This Relations collection sets up all relationships among those DataTable objects.
+   - A DataTable class holds the Rows collection, which contains a set of data rows or DataRow objects, and the Columns collection, which contains a set of data columns or DataColumn objects. The Rows collection contains all data rows in the data table and the Columns collection contains the actual schema of the data table.

The definition of the DataSet class is a generic idea, which means that it is not tied to any specific type of database. Data can be loaded into a DataSet by using a TableAdapter from many different databases such as Microsoft Access, Microsoft SQL Server, Oracle, Microsoft Exchange, Microsoft Active Directory, or any OLE DB or ODBC-compliant database.

Although not tied to any specific database, the DataSet class is designed to contain relational tabular data as one would find in a relational database. Each table included in the DataSet is represented in the DataSet as a DataTable.

The DataTable can be considered as a direct mapping to the real table in the database. For example, the Login table, LoginDataTable, is a data table component or DataTable that can mapped to the real table Login in the CSE_DEPT database. The relationship between any tables is realized in the DataSet as a DataRelation object. The DataRelation object provides the information that relates a child table to a parent table via a foreign key. A DataSet can hold any number of tables with any number of relationships defined between tables. From this point of view, a DataSet can be considered as a mini-database engine, so it can contain all information of tables it holds such as the column name and data type, all relationships between tables, and more important, it contains most management functionalities of the tables such as browse, select, insert, update, and delete data from tables.

A DataSet is a container and it keeps its data or tables in memory as XML files. In Visual Studio.NET 2003, when one wants to edit the structure of a DataSet, one must do that by editing an XML Schema or XSD file. Although there is a visual designer, the terminology and user interface are not consistent with a DataSet and its constituent objects.

With the Visual Studio.NET 2008, one can easily edit the structure of a DataSet and make any changes to the structure of that DataSet by using the DataSet Designer in the Data Source window. More important, one can graphically manipulate the tables and
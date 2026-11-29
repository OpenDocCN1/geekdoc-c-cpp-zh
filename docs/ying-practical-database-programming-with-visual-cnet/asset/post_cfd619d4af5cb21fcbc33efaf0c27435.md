
### Table 3.11 Popular Properties of the SqlDataReader Class

| Property Name | Value Type | Functionality |
| :--- | :--- | :--- |
| FieldCount | Integer | Gets the number of columns in the current row. |
| HasRows | Boolean | Gets a value that indicates whether the **SqlDataReader** contains one or more rows. |
| IsClosed | Boolean | Retrieves a Boolean value that indicates whether the specified **SqlDataReader** instance has been closed. |
| Item(Int32) | Native | Gets the value of the specified column in its native format given the column ordinal. |
| Item(String) | Native | Gets the value of the specified column in its native format given the column name. |
| RecordsAffected | Integer | Gets the number of rows changed, inserted, or deleted by execution of the Transact-SQL statement. |
| VisibleFieldCount | Integer | Gets the number of fields in the **SqlDataReader** that are not hidden. |

### Table 3.12 Popular Methods of the SqlDataReader Class

| Method Name | Functionality |
| :--- | :--- |
| Close | Closes the opened SqlDataReader object. |
| Dispose | Releases the resources used by the DbDataReader. |
| GetByte | Gets the value of the specified column as a byte. |
| GetName | Gets the name of the specified column. |
| GetString | Gets the value of the specified column as a string. |
| GetValue | Gets the value of the specified column in its native format. |
| IsDBNull | Gets a value that indicates whether the column contains nonexistent or missing values. |
| NextResult | Advances the data reader to the next result, when reading the results of batch Transact-SQL statements. |
| Read | Advances the **SqlDataReader** to the next record. |
| ToString | Returns a String that represents the current **Object**. |

The DataReader provides the most efficient ways to read data from the database, and you should use this object whenever you just want to read the data from the database from start to finish to populate a list on a form or to populate an array or collection. It can also be used to populate a DataSet or a DataTable.

Figure 3.14 shows an example coding of using the SqlDataReader object to continuously retrieve all records (rows) from the Faculty data table supposing a Connection object SqlConnection has been created.

The functionality of this piece of coding is explained below. Starting from section A, a new SqlCommand and an SqlDataReader object is created with a SQL SELECT statement string object. The Command object is initialized in section B. In section C, the ExecuteReader() method is called to retrieve the data row from the Faculty data table and assign the resulting row to the SqlDataReader object.

```
string cmdString = "SELECT name, office, title, college FROM Faculty";
SqlCommand sqlCommand = new SqlCommand();
SqlDataReader sqlDataReader;

SqlCommand.Connection = sqlConnection;
sqlCommand.CommandType = CommandType.Text;
sqlCommand.CommandText = cmdString;

sqlDataReader = sqlCommand.ExecuteReader();
if (sqlDataReader.HasRows == true)
{
    while (FacultyReader.Read())
    {
        for (int intIndex = 0; intIndex <= FacultyReader.FieldCount - 1; intIndex++)
        FacultyLabel[intIndex].Text = FacultyReader.GetString(intIndex);
    }
}
else
MessageBox.Show("No matched faculty found!");

sqlDataReader.Close();
sqlCommand.Dispose();
```

Figure 3.14 Example coding of using the SqlDataReader object.

### Table 3.13 Popular Exceptions of the DataReader Class

| Exception Name | Functionality |
| :--- | :--- |
| IndexOutOfRangeException | If an index does not exist within the range, array, or collection, this exception occurs. |
| InvalidCastException | If you try to convert a database value using one of the Get methods to convert a column value to a specific data type, this exception occurs. |
| InvalidOperationException | If you perform an invalid operation, either a property or a method, this exception occurs. |
| NotSupportedException | If you try to use any property or method on a DataReader object that has not been opened or connected, this exception occurs. |

By checking the HasRows property (refer to Table 3.11), one can determine whether a valid row has been collected or not. If a valid row has been retrieved, a while and a for loop is utilized to sequentially read out all rows one by one using the Read() method (refer to Table 3.12). The GetString() method (refer to Table 3.12) is used to populate the retrieved row to a Label control collection object. The FieldCount property (refer to Table 3.11) is used as the termination condition for the for loop, and its termination value is FieldCount - 1 since the loop starts from 0, not 1. If the HasRows property returns false, which means that no row has been retrieved from the Faculty table, an error message will be displayed in section D. Finally, before we can finish this data query job, we need to clean up the sources we used. In section E, the Close() and Dispose() (refer to Table 3.12) methods are utilized to finish this cleaning job.

Before we can finish this section and move to the next one, we need to discuss one more item, which is the DataReader Exceptions. Table 3.13 lists often used Exceptions. You can use the try ... catch block to handle those Exceptions in your applications to avoid an unnecessary debug process as your project runs.

## 3.4.6 DataSet Component

The DataSet, which is an in-memory cache of data retrieved from a database, is a major component of the ADO.NET architecture. The DataSet consists of a collection of DataTable objects that you can relate to each other with DataRelation objects. In other words, a DataSet object can be considered as a table-collector that contains a set of data tables with the DataRelation as a bridge to relate all tables together. The relationship between a DataTable and a set of DataTable objects can be defined as follows:

- A DataSet class holds a data table collection, which contains a set of data tables or DataTable objects, and the Relations collection, which contains a set of DataRelation objects. This Relations collection sets up all relationships among those DataTable objects.
- A DataTable class holds the Rows collection, which contains a set of data rows or DataRow objects, and the Columns collection, which contains a set of data columns or DataColumn objects. The Rows collection contains all data rows in the data table and the Columns collection contains the actual schema of the data table.

The definition of the DataSet class is a generic idea, which means that it is not tied to any specific type of database. Data can be loaded into a DataSet by using a TableAdapter from many different databases such as Microsoft Access, Microsoft SQL Server, Oracle, Microsoft Exchange, Microsoft Active Directory, or any OLE DB or ODBC-compliant database.

Although not tied to any specific database, the DataSet class is designed to contain relational tabular data as one would find in a relational database. Each table included in the DataSet is represented in the DataSet as a DataTable.

The DataTable can be considered as a direct mapping to the real table in the database. For example, the Login table, LoginDataTable, is a data table component or DataTable that can mapped to the real table Login in the CSE_DEPT database. The relationship between any tables is realized in the DataSet as a DataRelation object. The DataRelation object provides the information that relates a child table to a parent table via a foreign key. A DataSet can hold any number of tables with any number of relationships defined between tables. From this point of view, a DataSet can be considered as a mini-database engine, so it can contain all information of tables it holds such as the column name and data type, all relationships between tables, and more important, it contains most management functionalities of the tables such as browse, select, insert, update, and delete data from tables.

A DataSet is a container and it keeps its data or tables in memory as XML files. In Visual Studio.NET 2003, when one wants to edit the structure of a DataSet, one must do that by editing an XML Schema or XSD file. Although there is a visual designer, the terminology and user interface are not consistent with a DataSet and its constituent objects.

With the Visual Studio.NET 2008, one can easily edit the structure of a DataSet and make any changes to the structure of that DataSet by using the DataSet Designer in the Data Source window. More important, one can graphically manipulate the tables and

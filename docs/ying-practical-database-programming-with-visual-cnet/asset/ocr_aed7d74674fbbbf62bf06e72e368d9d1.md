# Table 3.11 Popular Properties of the SqlDataReader Class

| Property Name | Value Type | Functionality |
| :--- | :--- | :--- |
| FieldCount | Integer | Gets the number of columns in the current row. |
| HasRows | Boolean | Gets a value that indicates whether the **SqlDataReader** contains one or more rows. |
| IsClosed | Boolean | Retrieves a Boolean value that indicates whether the specified **SqlDataReader** instance has been closed. |
| Item(Int32) | Native | Gets the value of the specified column in its native format given the column ordinal. |
| Item(String) | Native | Gets the value of the specified column in its native format given the column name. |
| RecordsAffected | Integer | Gets the number of rows changed, inserted, or deleted by execution of the Transact-SQL statement. |
| VisibleFieldCount | Integer | Gets the number of fields in the **SqlDataReader** that are not hidden. |

# Table 3.12 Popular Methods of the SqlDataReader Class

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

The functionality of this piece of coding is explained below. Starting from section A, a new SqlCommand and an SqlDataReader object is created with a SQL SELECT statement string object. The Command object is initialized in section B. In section C, the ExecuteReader() method is called to retrieve the data row from the Faculty data table and assign the resulting row to the SqlDataReader object. By checking the HasRows
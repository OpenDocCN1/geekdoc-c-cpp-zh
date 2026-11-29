| Events | Descriptions |
| :--- | :--- |
| Disposed | Occurs when the component is disposed of by a call to the Dispose method. |
| FillError | Returned when an error occurs during a fill operation. |

```
string cmdString = "SELECT name, office, title, college FROM Faculty";
SqlCommand sqlCommand = new SqlCommand();
SqlDataAdapter sqlDataAdapter;
DataSet sqlDataSet;
sqlCommand.Connection = sqlConnection;
sqlCommand.CommandType = CommandType.Text;
sqlCommand.CommandText = cmdString;
sqlDataAdapter = new SqlDataAdapter(cmdString, sqlConnection);
sqlDataAdapter.SelectCommand = sqlCommand;
sqlDataAdapter.Fill(sqlDataSet);
sqlDataSet.Clear();
int intValue = sqlDataAdapter.Fill(sqlDataSet);
if (intValue == 0)
MessageBox.Show("No valid faculty found!");
sqlDataAdapter.Dispose();
sqlCommand.Dispose();
sqlDataAdapter.Dispose();
```

Figure 3.13 Example of using the SqlDataAdapter to fill the DataSet.

Update() method should be used if you want to perform some data manipulations such as Insert, Update, and Delete with the database and the DataSet.

# 3.4.4.4 Events of DataAdapter Class

Two popular events are widely used in the DataAdapter class, and these events are listed in Table 3.10.

Before we can complete this section, an example coding is provided to show readers how to use the DataAdapter to perform some data access and data actions between your DataSet and your database. Figure 3.13 shows an example of using an SQL Server DataAdapter (assuming that a Connection object sqlConnection has been created).

Starting from step A, an SQL SELECT statement string is created with some other new object declarations, such as a new instance of SqlCommand class, a new object of SqlDataAdapter class, and a new instance of the DataSet class. The DataSet class will be discussed in the following section, and it is used as a table container to hold a collection of data tables. The Fill() method of the DataAdapter class can be used to populate the data tables embedded in the DataSet later.

In step B, the SqlCommand object is initialized with the Connection object, CommandType, and the command string. The instance of the SqlDataAdapter, sqlDataAdapter, is initialized with the command string and the SqlConnection object in step C.
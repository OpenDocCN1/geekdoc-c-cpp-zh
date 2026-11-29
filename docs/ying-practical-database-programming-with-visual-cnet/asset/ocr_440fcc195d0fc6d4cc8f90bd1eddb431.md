| Method Name | Functionality |
| :--- | :--- |
| ExecuteReader() | Executes commands that return rows, such as a SQL SELECT statement. The returned rows are located in an OdbcDataReader, an OleDbDataReader, a SqlDataReader, or an OracleDataReader, depending on which Data Provider you are using. |
| ExecuteScalar() | Retrieves a single value from the database. |
| ExecuteNonQuery() | Executes a nonquery command such as SQL INSERT, DELETE, UPDATE, and SET statements. |
| ExecuteXmlReader (SqlCommand only) | Similar to the ExecuteReader method, but the returned rows must be expressed using XML. This method is only available for the SQL Server Data Provider. |

```
string cmdString = "SELECT user_name, pass, word FROM Login ";
SqlCommand sqlCommand = new SqlCommand();
sqlCommand.Connection = sqlConnection;
sqlCommand.CommandType = CommandType.Text;
sqlCommand.CommandText = cmdString;
sqlDataReader = sqlCommand.ExecuteReader();
```

Figure 3.10 Example coding of running of ExecuteReader method.

objects to that Command object. Those steps are prerequisite to execute a Command object. The actual execution of a Command object is to run one of methods of the Command class to perform the associated data queries or data actions. Four popular methods are widely utilized for most data-driven applications and Table 3.6 lists these methods.

As we mentioned in the last section, the Command object is a Data Provider-dependent object, so four different versions of the Command object are developed, and each version is determined by the Data Provider the user selected and used in application, such as the OleDbCommand, OdbcCommand, SqlCommand, and an OracleCommand. Although each Command object is dependent on the Data Provider, all methods of the Command object are similar in functionality and have the same roles in a data-driven application.

# 3.4.3.6.1 ExecuteReader Method

The ExecuteReader() method is a data query method and it can only be used to execute a readout operation from a database. The most popular matched operation is to execute an SQL SELECT statement to return rows to a DataReader by using this method. Depending on which Data Provider you are using, the different DataReader objects should be utilized as the data receiver to hold the returned rows. Remember, the DataReader class is a read-only class and it can only be used as a data holder. You cannot perform any data updating by using the DataReader. The example coding shown in Figure 3.10 can be used to execute an SQL SELECT statement.
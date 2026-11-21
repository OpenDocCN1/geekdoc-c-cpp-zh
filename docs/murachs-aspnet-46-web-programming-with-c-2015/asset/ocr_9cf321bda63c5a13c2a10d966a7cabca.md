# How to create and work with ADO.NET classes

To code the data access classes that you use with object data sources and the 3-layer architecture, you can use ADO.NET (Active Data Objects). Figure 17-2 presents the ADO.NET classes and members that are used by the applications in this chapter. Although there are other classes and members, these are the ones you’ll use most often.

Before you can access the data in a database, you have to create a connection object that defines the connection to the database. On the constructor for this object, you can include a connection string that provides the information that’s needed to connect to a database. That means it includes information such as the name of the database and the database server. It can also contain authentication information such as a user ID and password.

The two methods of this class that are shown in this figure let you open and close the connection. In general, you should leave a connection open only while data is being retrieved or updated. Later in this chapter you’ll see some ways to close a connection without explicitly calling the Close method.

To execute a SQL statement against a SQL Server database, you create a SqlCommand object that contains the statement. Notice that the constructor for the object shown here accepts a string that contains the SQL statement to be executed, along with the SqlConnection object that will be used to connect to the database.

To execute a command object, you can use the two Execute methods shown in this figure. To execute a SELECT statement, for example, you use the ExecuteReader method. Then, the results are returned as a SqlDataReader object.

When you code the ExecuteReader method, you can include an argument that is a member of the CommandBehavior enumeration. One member that’s used frequently is CloseConnection. This member causes the connection to be closed when the data reader is closed.

To execute an INSERT, UPDATE, or DELETE statement, you use the ExecuteNonQuery method. This method returns an integer value that indicates the number of rows that were affected by the command. If, for example, the command deletes a single row, the ExecuteNonQuery method returns 1.

If the SQL statement you’re executing includes one or more parameters, you can use the Parameters property of the SqlCommand object to work with the parameters of this object. This property returns a SqlParameterCollection object. Then, you can use the AddWithValue method of the SqlParameterCollection class to add parameters to the collection.

To work with the data reader that’s returned by the ExecuteReader method of a command object, you can use the members of the SqlDataReader class. To start, you can use the Read method to read the next row of data. Then, you can use the indexer shown here to access individual columns in the current row by name. Finally, when you’re done using the data reader, you can use the Close method to close it.
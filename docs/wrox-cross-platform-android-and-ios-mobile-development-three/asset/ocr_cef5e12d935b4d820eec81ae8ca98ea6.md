# # Using SQL Statements

Creating, altering, and dropping database objects is interesting. However, CRUD (create, read, update, delete) is the lifeblood of database applications. The ability to select, insert, update, and delete data through SQL is at the core of an application.

# ## Using Read/Select to Read Data

Reading data is a very important operation for an application. Reading data out of a database table is the operation that is done 95+ percent of the time in an application. The .NET Framework provides us with datareaders, connections, and a series of objects that allow us to access database tables. MonoTouch provides an implementation of these .NET methods for the iPhone. Listing 5-2 shows some code that shows how to read data out of a table:

```
LISTING 5-2: Reading data from a table

string documents = Environment.GetFolderPath (Environment.SpecialFolder.Personal);
string db = Path.Combine (documents, DatabaseName);
string strSql = "select Max(TweetDate) as MaxTweetDate, Count(Status) " +
    "as StatusCount from TwitterData";
string output = String.Empty;
var conn = new SqliteConnection("Data Source=" + db);
SqliteDataReader dr;
var cmd = new SqliteCommand(strSql, conn);
conn.Open();
dr = cmd.ExecuteReader();
if ( dr.HasRows == true ) {
    while(dr.Read())
    {
        output = "Number of records: " + Convert.ToString(dr["StatusCount"]) +
            " Most recent post date: " + Convert.ToString(dr["MaxTweetDate"]);
    }
} else {
    output = "No records found.";
}
conn.Close();
Status.Text = output;

Found in the Sqlite/Main.cs file of the download
```

As you can see, it's possible to use objects that you know and understand. You can create a connection object, SqliteConnection, and then create a datareader. With the datareader, you can iterate through the records returned and use the records just like in a .NET application.

> At the time of this writing, there is a bug in the SqliteDataAdapter when calling .Fill() and DataTable. This bug has been documented and submitted to the MonoTouch bugzilla system, but no ETA has been determined for this bug to be fixed.
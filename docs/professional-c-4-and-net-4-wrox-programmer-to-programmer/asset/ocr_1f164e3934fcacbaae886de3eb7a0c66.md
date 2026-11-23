ToString() invokes the ToString() method of the SqlCoordinate class to display the coordinate value in a string format:

```
// UdTClient
using System;
using System.Data;
using System.Data.SqlClient;
using Microsoft.SqlServer;

class Program
{
    static void Main()
    {
        string connectionString =
            @"server=(local);database=ProCSharp;trusted_connection=true";
        var connection = new SqlConnection(connectionString);
        var command = connection.CreateCommand();
        command.CommandText = "SELECT Name, Location FROM Cities";
        connection.Open();

        SqlDataReader reader =
            command.ExecuteReader(CommandBehavior.CloseConnection);
        while (reader.Read())
        {
            Console.WriteLine("{0,-10} {1}", reader[1].ToString(),
                reader[2].ToString());
        }
        reader.Close();
    }
}
```

Of course, it is also possible to cast the returned object from the SqlDataReader to a SqlCoordinate type for using any other implemented methods of the Coordinate type:

```
SqlCoordinate coordinate = (SqlCoordinate)reader[2];
```

Running the application produces the following output:

+   Vienna 50°10'0"N, 16°20'0"E
+   Paris 48°52'0"N, 2°20'0"E
+   Seattle 47°36'35"N, 122°19'59"W
+   Copenhagen 55°41'0"N, 12°34'0"E
+   Oslo 59°55'0"N, 10°45'0"E
+   Moscow 55°46'0"N, 37°40'0"E
+   Sydney 33°51'0"S, 151°12'0"E

> With all the great functionality of UDTs, you have to be aware of an important restriction. Before deploying a new version of a UDT, the existing version must be dropped. This is possible only if all columns using the type are removed. Don't plan on using UDTs for types that you change frequently.

# USER-DEFINED AGGREGATES

An aggregate is a function that returns a single value based on multiple rows. Examples of built-in aggregates are COUNT, AVG, and SUM
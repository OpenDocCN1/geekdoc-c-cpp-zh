You should note that the ExecuteReader method of the SqlCommand class, which creates a SqlDataReader, is overloaded. You can specify a System.Data.CommandBehavior parameter that automatically closes the connection used by the SqlDataReader when the SqlDataReader is closed, like this:

SqlDataReader dataReader =
dataCommand.ExecuteReader(System.Data.CommandBehavior.CloseConnection);

When you read the data from the SqlDataReader object, you should check that the data you are reading is not null. You'll see how to do this next.

# Handle null database values

+   1. In the Main method of the Report class, change the code in the body of the while loop to contain an if ... else block, as shown here in bold:
+   
+   while (dataReader.Read())
+   {
+       int orderId = dataReader.GetInt32(0);
+       if (dataReader.IsDBNull(2))
+       {
+           Console.WriteLine("Order {0} not yet shipped\n", orderId);
+       }
+       else
+       {
+           DateTime orderDate = dataReader.GetDateTime(1);
+           DateTime shipDate = dataReader.GetDateTime(2);
+           string shipName = dataReader.GetString(3);
+           string shipAddress = dataReader.GetString(4);
+           string shipCity = dataReader.GetString(5);
+           string shipCountry = dataReader.GetString(6);
+           Console.WriteLine("Order {0}:\n{1}\n{2}\n{3}\n{4}\n{5}\n{6}\n", orderId,
+           "To Address {3}(n{4}(n{5}(n{6}\n", orderId, orderDate,
+           shipDate, shipName, shipAddress, shipCity, shipCountry);
+       }
+   }

The if statement uses the IsDBNull method to determine whether the ShippedDate column (column 2 in the table) is null. If it is null, no attempt is made to fetch it (or any of the other columns, which should also be null if there is no ShippedDate value); otherwise, the columns are read and printed as before.

+   2. Build and run the application again.

+   3. Type BONAP for the customer ID when prompted.

This time you do not get any errors, but you receive a list that includes orders that have not yet been shipped.

+   4. When the application finishes, press Enter and return to Visual Studio 2010.
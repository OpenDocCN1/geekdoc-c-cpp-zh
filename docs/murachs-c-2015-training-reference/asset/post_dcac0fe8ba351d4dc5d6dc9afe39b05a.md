
## The Customer Maintenance form

![](img/71238040e6ebdb807ff663de9d2d2b61_678_0.png)

## The Add/Modify Customer form

![](img/71238040e6ebdb807ff663de9d2d2b61_678_1.png)

## The dialog box that's displayed to confirm a delete operation

![](img/71238040e6ebdb807ff663de9d2d2b61_678_2.png)

## Description

- To add a customer, the user clicks the Add button on the Customer Maintenance form to display a blank Add Customer form. Then, the user enters the data for the new customer and clicks the Accept button to return to the Customer Maintenance form.
- To modify the data for an existing customer, the user enters the customer ID and clicks the Get Customer button to display the information for that customer. Then, the user clicks the Modify button to display the Modify Customer form, makes the appropriate modifications, and clicks the Accept button to return to the Customer Maintenance form.
- To delete a customer, the user enters the customer ID and clicks the Get Customer button to display the information for that customer. Then, the user clicks the Delete button and responds to the dialog box that’s displayed to confirm the delete operation.

Figure 20-8 The user interface for the Customer Maintenance application

## The class diagram for the business and database classes

Figure 20-9 presents a class diagram for the Customer Maintenance project. This diagram shows the business and database classes that are used by the Customer Maintenance application.

The Customer and State classes define the business objects that are used by this application. Each of these classes contains auto-implement properties that can be used to store the values of the columns in the associated table. In addition, each class is defined with a constructor that doesn’t accept any parameters.

The CustomerDB and StateDB classes provide methods for working with the tables in the MMABooks database. The StateDB class contains a method for getting a list of State objects. This list is then used to populate the State combo box.

The CustomerDB class contains four methods. The GetCustomer method returns a Customer object for the customer with a specified ID. And the AddCustomer, UpdateCustomer, and DeleteCustomer methods do just what their names imply.

Finally, the MMABooksDB class contains a single method that returns a connection to the MMABooks database. This method is used by the methods in the CustomerDB and StateDB classes.

## The class diagram

![](img/71238040e6ebdb807ff663de9d2d2b61_680_0.png)

## Description

- The Customer Maintenance project contains the classes that define the business objects used by the Customer Maintenance application and the database classes that are used to work with the MMABooks database.
- The business objects are defined by the Customer and State classes. These objects will hold data from the associated tables in the MMABooks database.
- The classes that end with DB, including CustomerDB, StateDB, and MMABooksDB, are the database classes. These classes provide static methods for working with the MMABooks database.
- The StateDB class provides a public method for getting a list of states from the States table. The CustomerDB class provides public methods for getting the data for a customer and for adding, updating, and deleting a customer. And the MMABooksDB class provides a public method for getting a connection to the MMABooks database.

## The code for the CustomerDB class

Figure 20-10 shows the code for the CustomerDB class. To start, the GetCustomer method returns a Customer object that contains the data for the customer row specified by the customer ID that's passed to it. This method creates a SqlCommand object with a parameterized query that contains a placeholder for the customer ID. Then, it creates the parameter, sets its value to the customerID that was passed to the method, and adds the parameter to the Parameters collection of the command.

After the command and parameter are created, the connection is opened and the ExecuteReader method is used to execute the command and create a data reader object. Notice that the ExecuteReader method specifies the SingleRow command behavior because the query will return just one row. Then, the Read method of the data reader is used to retrieve that row, the values of that row are assigned to a new Customer object, and the Customer object is returned to the calling method. If the reader doesn't contain a row, however, a null value is returned to indicate that the customer wasn't found. In either case, the connection is closed, which also closes the data reader.

Notice that the statements that open the connection and data reader and process the rows in the data reader are coded within a try-catch statement. Then, if a SqlException occurs, the catch block throws the exception to the calling method. Because of that, the method that calls this method should catch this exception. Whether or not an exception occurs, the statement that closes the connection is coded within the finally block. That way, if the statement that opens the connection is successful but the statement that executes the command isn't, the connection is still closed.

The AddCustomer method adds a new row to the Customers table. This method receives a Customer object that contains the data for the new row. Then, a command object that contains an Insert statement with a parameter for each column in the row is created. After the command is created, the parameters are created and added to the Parameters collection of the command.

## The code for the CustomerDB class

```csharp
public static class CustomerDB
{
    public static Customer GetCustomer(int customerID)
    {
        SqlConnection connection = MMABooksDB.GetConnection();
        string selectStatement
            = "SELECT CustomerID, Name, Address, City, State, ZipCode "
            + "FROM Customers "
            + "WHERE CustomerID = @CustomerID";
        SqlCommand selectCommand =
            new SqlCommand(selectStatement, connection);
        selectCommand.Parameters.AddWithValue("@CustomerID", customerID);
        try
        {
            connection.Open();
            SqlDataReader custReader =
                selectCommand.ExecuteReader(CommandBehavior.SingleRow);
            if (custReader.Read())
            {
                Customer customer = new Customer();
                customer.CustomerID = (int)custReader["CustomerID"];
                customer.Name = custReader["Name"].ToString();
                customer.Address = custReader["Address"].ToString();
                customer.City = custReader["City"].ToString();
                customer.State = custReader["State"].ToString();
                customer.ZipCode = custReader["ZipCode"].ToString();
                return customer;
            }
            else
            {
                return null;
            }
        }
        catch (SqlException ex)
        {
            throw ex;
        }
        finally
        {
            connection.Close();
        }
    }

    public static int AddCustomer(Customer customer)
    {
        SqlConnection connection = MMABooksDB.GetConnection();
        string insertStatement =
            "INSERT Customers " +
            "(Name, Address, City, State, ZipCode) " +
            "VALUES (@Name, @Address, @City, @State, @ZipCode)";
        SqlCommand insertCommand =
            new SqlCommand(insertStatement, connection);
        insertCommand.Parameters.AddWithValue("@Name", customer.Name);
        insertCommand.Parameters.AddWithValue("@Address", customer.Address);
        insertCommand.Parameters.AddWithValue("@City", customer.City);
}
```

Next, the connection is opened and the ExecuteNonQuery method of the command object is executed within a try-catch statement that catches SQL Server exceptions. Then, if an exception occurs, this method throws the exception so it can be handled by the calling method. Otherwise, another command object that contains a Select statement that retrieves the ID of the customer that was just added is created, and this command is executed using the ExecuteScalar method. The customer ID that's returned by this statement is then returned to the calling method.

The UpdateCustomer method receives two arguments: a Customer object named oldCustomer that contains the original data for the customer row to be updated, and another Customer object named newCustomer that supplies the updated values for the customer. The properties of these objects are used to set the values of the parameters defined by the Update statement associated with the command object. Notice that the properties of the oldCustomer object are assigned to parameters in the Where clause of the Update statement. That way, the Update statement will update the row only if none of the customer columns have been changed since the customer was retrieved.


Client programs execute the stored procedure by submitting the following SQL statement, for example, to the SQL Server. The sample statement shown here changes the name and price of product 18 to “Carnavon Tigers” and $987.65, respectively.

```
EXEC procModifyProductInfo 18, 'Carnavon Tigers', 987.65
```

To submit this SQL statement to the server, your application could set the statement into the CommandText property of a command object and then call the ExecuteNonQuery method. But there is a better way, one that makes it easier to repetitively reexecute the same procedure with new parameter values each time and to access the return value. In your application, perform the following steps.

- 1. Create the connection and command objects.
- 2. Set the command object's CommandType property to CommandType.StoredProcedure.
- 3. Set the command object's CommandText property to the name of the stored procedure.
- 4. To the command object's Parameters collection, add parameter objects for each parameter and for the return value.
- 5. Set the input value for each parameter.
- 6. Use the appropriate Execute method to cause the execution of the procedure at the server.
- 7. Repeat steps 5 and 6 for each execution of the stored procedure.

Step 4 is the most difficult of these steps. Once again, if your development environment can connect to a development SQL Server, Visual Studio .NET can generate the code for you, with some help from you in the form of a few drag-and-drop operations, as follows.

Once you have created a stored procedure on the development server, open a Windows Application project in Visual Studio .NET and navigate the Server Explorer window to your development SQL Server. Expand the server until you have reached the stored procedure; then drag and drop the stored procedure onto the form, as shown in Figure 6.19.

The resulting command object is added below the form, where you can select it and view its properties. When viewing the properties, you may note that the command object has a Parameters collection that displays itself graphically as shown in Figure 6.20.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_339_0.png)

FIGURE 6.19: Adding a Stored Procedure Command to a Project

![](img/bf92d391bea708e23aaa0fb3cdafba5b_339_1.png)

FIGURE 6.20: Graphic Representation of a Parameters Collection

Getting back to our example, we do not want the graphical representation of the command; instead, we want the underlying code. So, we set a few final properties for the command object in the Properties window, such as the name (in this case cmdnDB) and the connection, and then switch to Code View and expand the Windows Form Designer generated code region. As we proceed through the code, we come upon the generated code for our command, shown in Listing 6.13.

### Listing 6.13: Designer-Generated Code to Create a Command Object

```
SqlCommand cmdnDB = new SqlCommand();
//
// cmdnDB
//
this.cmdnDB.CommandText = "ModifyProductInfo";
this.cmdnDB.CommandType = CommandType.StoredProcedure;
this.cmdnDB.Connection = this.connNorthwind;
this.cmdnDB.Parameters.Add(
    new SqlClient.SqlParameter(
        "@RETURN_VALUE", SqlDbType.Int, 4,
        ParameterDirection.ReturnValue, false,
        ((System.Byte)(0)), ((System.Byte)(0)),
        "", DataRowVersion.Current, null));
this.cmdnDB.Parameters.Add(
    new SqlClient.SqlParameter(
        "@ProductID", SqlDbType.Int, 4));
this.cmdnDB.Parameters.Add(
    new SqlClient.SqlParameter(
        "@ProductName", SqlDbType.NVarChar, 40));
this.cmdnDB.Parameters.Add(
    new SqlClient.SqlParameter(
        "@UnitPrice", SqlDbType.Money, 4));
```

This is exactly what we did not want to write. So, we cut and paste this code to move it from the Windows Application project into our Smart Device Application project, pasting it into the UpdateSelectedRow routine. We remove some of the code that was in the previous version of our application, change all occurrences of SqlCe to Sql, and add code to move values from the controls into the parameters and to execute the command. Along the way we remove a few superfluous references to this and add some minimal error handling. Listing 6.14 shows the resulting code.

### Listing 6.14: Stored Procedure Version of the UpdateSelectedRow Routine

```
public void UpdateSelectedRow(int intProductID,
    string strProductName)
{
    // A connection and a command
    SqlConnection connDB = new SqlConnection(strConn);
    SqlCommand cmdDB = new SqlCommand();

    try
    {
        // Open the connection.
        connDB.Open();

        // Initialize the command (including
        // creating the parameters).
        cmdDB.CommandText = "procModifyProductInfo";
        cmdDB.CommandType = CommandType.StoredProcedure;
        cmdDB.Connection = connDB;
        cmdDB.Parameters.Add(
            new SqlParameter(
                "@RETURN_VALUE", SqlDbType.Int, 4,
                ParameterDirection.ReturnValue, false,
                ((System.Byte)(0)), ((System.Byte)(0)),
                "", DataRowVersion.Current, null));
        cmdDB.Parameters.Add(
            new SqlParameter(
                "@ProductID", SqlDbType.Int, 4));
        cmdDB.Parameters.Add(
            new SqlParameter(
                "@ProductName", SqlDbType.NVarChar, 48));
        cmdDB.Parameters.Add(
            new SqlParameter(
                "@UnitPrice", SqlDbType.Money, 4));

        // Assign values to the parameters.
        cmdDB.Parameters["@ProductID"].Value =
            int.Parse(comboKeys.SelectedItem.ToString());
        cmdDB.Parameters["@ProductName"].Value =
            textProductName.Text;
        cmdDB.Parameters["@UnitPrice"].Value = 123.45;

        // Execute the stored procedure.
        cmdDB.ExecuteNonQuery();

        // Check the SQL Server return value.
        if ((int)cmdDB.Parameters["@RETURN_VALUE"].Value != 0)
        {
            MessageBox.Show(
                "You should have already caught a SqlException."
            );
        }
    }
    catch (SqlException exSQL)
    {
        foreach (SqlError errSQL in exSQL.Errors)
        {
            MessageBox.Show(errSQL.Message);
        }
    }
    finally
    {
        // Close the connection.
        connDB.Close();
    }
}
```

We placed all the code in one routine to make it more readable. In reality, we would move any code that needed to be executed only once, such as initializing the command and creating the parameters, into a separate routine. What would remain is the code that had to be executed every time, such as assigning values to the parameters, executing the procedure, and examining the return value.

## 6.4.4 Using Stored Procedures with DataSet Objects

Stored procedures can be specified in the CommandText property of the command objects that reside within a data adapter; that is, the SELECT, INSERT, UPDATE, and DELETE commands. The command builder object, used earlier in this chapter to generate commands for the data adapter, does not generate commands that use stored procedures. If you want the adapter to use stored procedures, you must create the commands yourself.

The purpose of the data adapter is to move data between the database and the data set, and stored procedures are an excellent way to retrieve and update data (sometimes the only way, as when the updating requirements are very complex or access to the database is channeled through stored procedures for security reasons). Thus, it is beneficial to know how to use command objects based on stored procedures with the data adapter.

Using a stored procedure in a SELECT command is quite simple; any command object based on a stored procedure that consists of a single SELECT statement can be used as the data adapter's SelectCommand property. As long as you have permission to execute the procedure and set the parameter values before calling the adapter's Fill method, the procedure can be used to select the rows that are then loaded into the receiving data table.

Using a command object based on a stored procedure for the adapter's INSERT, UPDATE, and DELETE commands requires an additional piece of information and an extra step. The extra information is required during the creation of each parameter because the value of each parameter must now come from a field in the data table whose data is being updated to the server. Because the data adapter updates one row at a time, the values from each row are loaded into the parameters, the procedure is executed, and then the process continues with the next row. You must specify which column goes with which parameter.

The extra step comes from the fact that the values assigned to the parameters come from the “new” version of the row, which is what you would expect and want. But the parameter(s) that comprise the primary key of the row, which are the values to be used to specify the database row(s) to be updated, must come from the “old” version of the rows. Because primary key values should not be modified, this is, hopefully, a moot point. However, you need to specify it just in case.

For example, earlier in this chapter we added a form to our DataReader sample program that allows a user to change data in bound controls. The changes in the bound control data are automatically propagated to the underlying data table. We discussed the added code necessary for the data

![](img/bf92d391bea708e23aaa0fb3cdafba5b_343_0.png)

### Figure 6.21: The Category Modification Form (Repeated)


## The Default.aspx.cs file

```
public partial class Default : System.Web.UI.Page
{
    protected void ObjectDataSource1_GetAffectedRows(object sender,
        ObjectDataSourceStatusEventArgs e)
    {
        e.AffectedRows = Convert.ToInt32(e.ReturnValue);
    }

    protected void GridView1_RowUpdated(object sender, GridViewUpdatedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
            e.KeepInEditMode = true;
        }
        else if (e.AffectedRows == 0)
            lblError.Text = ConcurrencyErrorMessage();
    }

    protected void GridView1_RowDeleted(object sender, GridViewDeletedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
        }
        else if (e.AffectedRows == 0)
            lblError.Text = ConcurrencyErrorMessage();
    }

    protected void DetailsView1_ItemInserted(object sender,
        DetailsViewInsertedEventArgs e)
    {
        if (e.Exception != null) {
            lblError.Text = DatabaseErrorMessage(e.Exception);
            e.ExceptionHandled = true;
        }
    }

    private string DatabaseErrorMessage(Exception ex)
    {
        string msg = $"<b>A database error has occurred:</b> {ex.Message}";
        if (ex.InnerException != null)
            msg += $"<br />Message: {ex.InnerException.Message}";
        return msg;
    }

    private string ConcurrencyErrorMessage() {
        return "Another user may have updated that category. Please try again";
    }
}
```

## The Category.cs file

```
public class Category
{
    public string CategoryID { get; set; }
    public string ShortName { get; set; }
    public string LongName { get; set; }
}
```

## The CategoryDB class

The two parts of figure 17-15 present the CategoryDB class that’s used as the data access class for this application. This class uses the DataObject and DataObjectMethod attributes to mark the class as a data object class and to mark the methods as data object methods.

The four public methods in this class provide for the select, insert, delete, and update operations performed by this application. These methods use standard ADO.NET code to access the database.

The GetCategories method retrieves all of the rows and columns from the Categories table in the Halloween database. Like the method you saw in figure 17-9, this data is stored in a List<Category> object. Then, this object is returned to the object data source, which uses it to populate the GridView control. Note that because List<Category> is a strongly-typed collection, bound fields are automatically generated for the properties in the Category class. If a strongly-typed collection wasn’t returned by the method, the AutoGenerateColumns property of the GridView control would be set to True by default, and the bound fields wouldn’t be generated until runtime. To change that, you’d have to set the AutoGenerateColumns property to False and then use the Fields dialog box to create the bound fields manually. You’ll get a chance to do that in the exercise at the end of this chapter.

To get a connection to the Halloween database, the GetCategories method calls the private GetConnectionString method. This method gets the connection string from the Web.config file. The GetConnectionString method is also called by the other public methods in this class.

When the user clicks the Insert button in the DetailsView control, the object data source executes the InsertCategory method. This method is declared with a single parameter for a Category object. When the object data source executes this method, it passes the values that the user entered into the DetailsView control to this object. Then, the method assigns the CategoryID, ShortName, and LongName properties of that object to the parameters that are defined in the VALUES clause of the INSERT statement. When the INSERT statement is executed, a new row with these values is inserted into the Categories table.

One thing you should know is that, if you run an application that uses an object data source with debugging and an unhandled exception occurs, Visual Studio will enter break mode. That’s true even if the code-behind file checks for database errors as shown in figure 17-14. When this happens, you can simply click the Continue button to execute the code in the code-behind file.

## The CategoryDB.cs file

```
...
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using System.ComponentModel;

[DataObject(true)]
public static class CategoryDB
{
    [DataObjectMethod(DataObjectMethodType.Select)]
    public static List<Category> GetCategories()
    {
        List<Category> categoryList = new List<Category>();
        string sql = "SELECT CategoryID, ShortName, LongName "
            + "FROM Categories ORDER BY LongName";
        using (SqlConnection con = new SqlConnection(GetConnectionString())) {
            using (SqlCommand cmd = new SqlCommand(sql, con)) {
                con.Open();
                SqlDataReader dr = cmd.ExecuteReader();
                Category category;
                while (dr.Read()) {
                    category = new Category();
                    category.CategoryID = dr["CategoryID"].ToString();
                    category.ShortName = dr["ShortName"].ToString();
                    category.LongName = dr["LongName"].ToString();
                    categoryList.Add(category);
                }
                dr.Close();
            }
        }
        return categoryList;
    }

    private static string GetConnectionString()
    {
        return ConfigurationManager.ConnectionStrings
            ["HalloweenConnection"].ConnectionString;
    }

    [DataObjectMethod(DataObjectMethodType.Insert)]
    public static void InsertCategory(Category category)
    {
        string sql = "INSERT INTO Categories "
            + "(CategoryID, ShortName, LongName) "
            + "VALUES (@CategoryID, @ShortName, @LongName)";
        using (SqlConnection con = new SqlConnection(GetConnectionString())) {
            using (SqlCommand cmd = new SqlCommand(sql, con)) {
                cmd.Parameters.AddWithValue("CategoryID", category.CategoryID);
                cmd.Parameters.AddWithValue("ShortName", category.ShortName);
                cmd.Parameters.AddWithValue("LongName", category.LongName);
                con.Open();
                cmd.ExecuteNonQuery();
            }
        }
    }
}
```

Figure 17-15 The CategoryDB class for the Category Maintenance application (part 1 of 2)

When the user clicks the Delete button in the GridView control, the object data source executes the DeleteCategory method. This method also accepts a single parameter for a Category object. This object contains the values that were originally retrieved from the Categories table. The CategoryID, ShortName, and LongName properties of this object are assigned to the parameters that are defined in the WHERE clause of the DELETE statement.

Notice that this method returns an integer value. Then, when the command that contains the DELETE statement is executed, the result is stored in an integer variable, which is returned to the object data source. Because this value indicates the number of rows that were deleted, it can be used as shown in figure 17-14 to check for a concurrency error.

Note that you don't have to store the value that's returned by the ExecuteNonQuery method in a variable. Instead, you can just return this value directly to the object data source. You saw an example of that in figure 17-10. If you use a variable as shown here, though, your code can be easier to read.

The last method, UpdateCategory, is executed when the user clicks the Update button in the GridView control. It accepts two parameters for Category objects. The first one contains the values that were originally retrieved from the Categories table, and the second one contains the new values for the row. The CategoryID, ShortName, and LongName properties of the first object are assigned to the parameters that are defined in the WHERE clause of the UPDATE statement, and the ShortName and LongName properties of the second object are assigned to the properties that are defined in the SET clause of the UPDATE statement.

Like the DeleteCategory method, the UpdateCategory method returns an integer value that indicates the number of rows that were affected by the update operation. Then, this value can be used to check for a concurrency error.

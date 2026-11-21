# A typical update method

```
public static int UpdateCategory(Category original_Category,
Category category)
{
string sql = "UPDATE Categories "
+ "SET ShortName = @ShortName, "
+ "LongName = @LongName "
+ "WHERE CategoryID = @Original_CategoryID "
+ "AND ShortName = @Original_ShortName "
+ "AND LongName = @Original_LongName";
using (SqlConnection con = new SqlConnection(GetConnectionString())) {
using (SqlCommand cmd = new SqlCommand(sql, con)) {
cmd.Parameters.AddWithValue("ShortName", category.ShortName);
cmd.Parameters.AddWithValue("LongName", category.LongName);
cmd.Parameters.AddWithValue("original_CategoryID",
original_Category.CategoryID);
cmd.Parameters.AddWithValue("original_ShortName",
original_Category.ShortName);
cmd.Parameters.AddWithValue("original_LongName",
original_Category.LongName);
con.Open();
return cmd.ExecuteNonQuery();
}
}
}
```

# How parameters are generated

+   - When the insert or delete method is called, one parameter of the business class type
+   is generated and passed to the method. The parameter that's declared in the method
+   can have any name you choose.
+   - One parameter of the business class type is also generated and passed to the update
+   method when this method is called if optimistic concurrency isn't used. The
+   parameter that's declared in the method can have any name you choose.
+   - If optimistic concurrency is specified, two parameters are generated and passed
+   to the update method. One contains the original values, and the other contains the
+   new values. The name of the parameter that contains the original values must be the
+   same as the name of the parameter that contains the new values, preceded by the
+   string that's specified by the OldValuesParameterFormatString property.

# Requirements for the business class

+   - The class must provide a parameterless constructor.
+   - The class must have public properties with names that match the names of the
+   bound fields that are passed to the object data source from the bound control.
+   - The public properties must have both get and set accessors.

# Description

+   - To properly design an update, delete, or insert method, you must be aware of how
+   the ObjectDataSource control generates the parameters passed to these methods.
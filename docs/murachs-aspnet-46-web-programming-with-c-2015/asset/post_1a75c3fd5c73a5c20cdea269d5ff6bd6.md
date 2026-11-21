
## A typical update method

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

## How parameters are generated

- When the insert or delete method is called, one parameter of the business class type is generated and passed to the method. The parameter that's declared in the method can have any name you choose.
- One parameter of the business class type is also generated and passed to the update method when this method is called if optimistic concurrency isn't used. The parameter that's declared in the method can have any name you choose.
- If optimistic concurrency is specified, two parameters are generated and passed to the update method. One contains the original values, and the other contains the new values. The name of the parameter that contains the original values must be the same as the name of the parameter that contains the new values, preceded by the string that's specified by the OldValuesParameterFormatString property.

## Requirements for the business class

- The class must provide a parameterless constructor.
- The class must have public properties with names that match the names of the bound fields that are passed to the object data source from the bound control.
- The public properties must have both get and set accessors.

## Description

- To properly design an update, delete, or insert method, you must be aware of how the ObjectDataSource control generates the parameters passed to these methods.

Third, the property for each bound field must include both get and set accessors. The object data source uses the set accessors to set the values of the properties based on the values passed to it from the bound control. And the insert, update, and delete methods in the data access class use the get accessors to assign the values of the properties to parameters of command objects.

Once the ObjectDataSource control has determined what parameters need to be passed, it uses reflection to determine whether the data access class has a method that accepts the required parameters. If so, the method is called using these parameters. If not, an exception is thrown.

You should know that you don't have to use business objects as the parameters of insert, update, and delete methods. Instead, you can use a parameter for each bound field that's required by a method. This technique can be cumbersome, though, if more than just a few fields are required. In addition, it's more difficult to determine what parameters the object data source will generate. It's also more difficult to work with bound controls like the GridView control because you have to manually enter the name of each field you want to bind. That's because the fields are defined in the data access class and not directly in the data source. (When you use business objects, the business class is identified in the data source, and the properties of that class are made available to bound controls.) For these reasons, it's a best practice to use business objects whenever possible.

## How to use attributes to mark a data access class

Figure 17-11 shows how you can use C# attributes to identify a data access class and its methods. In case you haven't worked with attributes before, they are simply a way to provide declarative information for classes, methods, properties, and so on. Although some of these attributes have meaning at runtime, the attributes in this figure are used at design time. In particular, the Configure Data Source wizard uses these attributes to determine which classes in the Models folder are data access classes and which methods in the data access class are select, insert, update, and delete methods.

Note, however, that you don't need to use these attributes. The only reason to use them is to help the Configure Data Source wizard recognize the data access classes and methods. If you haven't marked your data access classes with these attributes, you can still access them from the wizard by clearing the Show Only Data Components check box in the Choose a Business Object step of the wizard (see figure 17-4).

Whether or not you use the attributes shown here, you should know that the data access class and its attributes may not appear correctly in the Configure Data Source wizard. That's true if you just created the class or if you've made changes to it. In that case, you can build the solution as described in figure 17-4 so the class and methods will appear properly.

## Attributes for marking data access classes

| To mark an element as... | Use this attribute... |
| :--- | :--- |
| A data object class | [DataObject(true)] |
| A Select method | [DataObjectMethod(DataObjectMethodType.Select)] |
| An Insert method | [DataObjectMethod(DataObjectMethodType.Insert)] |
| An Update method | [DataObjectMethod(DataObjectMethodType.Update)] |
| A Delete method | [DataObjectMethod(DataObjectMethodType.Delete)] |

## A marked data access class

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
}
```

## Description

- You can use DataObject and DataObjectMethod attributes to mark data access classes and methods. Visual Studio uses these attributes to determine which classes and methods to list in the drop-down lists of the Configure Data Source wizard.
- The DataObject and DataObjectMethod attributes are stored in the System.ComponentModel namespace.

## A Category Maintenance application

To give you a better idea of how you can use an object data source to update, delete, and insert data, the following topics present an application that maintains the Categories table in the Halloween database. This application is a variation of the Category Maintenance application that was presented in chapter 14.

## The design

Figure 17-12 presents the design for this version of the Category Maintenance application. It uses a GridView control to let the user update and delete category rows and a DetailsView control to insert new category rows. Both the GridView and DetailsView controls are bound to a single ObjectDataSource control. But the DetailsView control is used only in Insert mode, so it isn't used to display, update, or delete existing category rows.

The table in this figure shows the public methods that are provided by the CategoryDB class. These four methods provide the select, update, delete, and insert functions. Since all of these methods are defined as static, an instance of the CategoryDB class doesn't have to be created to access the database.

## The aspx file

The two parts of figure 17-13 show the Default.aspx file for this application. In part 1, you can see the aspx code for the GridView control that displays the category rows. Its Columns collection includes three BoundField columns, named CategoryID, ShortName, and LongName.

In part 2, you can see the aspx code for the ObjectDataSource control. It names CategoryDB as the data access class and Category as the business class. It also provides the names of the select, insert, update, and delete methods that will be used to access the data. Notice that the ConflictDetection property is set to CompareAllValues so optimistic concurrency will be used. You'll see one way to implement optimistic concurrency with an object data source when you see the C# code for this application. Also notice that the OnUpdated and OnDeleted properties both point to the same method. You'll see what this method does when you see the C# code too.

As you can see, parameters are included only for the update method. These parameters are included because the update method requires two parameters: an object that contains the original values and an object that contains the new values. Because these parameters must be given appropriate names as explained earlier, the object data source must include parameters that specify these names. In contrast, the names of the parameters in the insert and delete methods can be anything you like, so they don't have to be defined by the object data source.

You can also see the aspx code for the DetailsView control in part 2. Here, the DefaultMode property is set to Insert so this control is always displayed in Insert mode.

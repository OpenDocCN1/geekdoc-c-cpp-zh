# Attributes for marking data access classes

| To mark an element as... | Use this attribute... |
| :--- | :--- |
| A data object class | [DataObject(true)] |
| A Select method | [DataObjectMethod(DataObjectMethodType.Select)] |
| An Insert method | [DataObjectMethod(DataObjectMethodType.Insert)] |
| An Update method | [DataObjectMethod(DataObjectMethodType.Update)] |
| A Delete method | [DataObjectMethod(DataObjectMethodType.Delete)] |

# A marked data access class

```
using System.Data;
using System.Collections.Generic;
using System.Data.SqlClient;
using System.Configuration;
using System.ComponentModel;

[DataObject(true)]
public static class CategoryDB
{
    [DataObjectMethod(DataObjectMethodType.Select)]
    public static List<Category> GetCategories()
    {
        List<Category> categoryList = new List<Category>();
        string sel = "SELECT CategoryID, ShortName, LongName "
            + "FROM Categories ORDER BY ShortName";
        SqlConnection con = new SqlConnection(GetConnectionString());
        SqlCommand cmd = new SqlCommand(sel, con);
        con.Open();
        SqlDataReader dr = cmd.ExecuteReader();
        while (dr.Read())
        {
            category = new Category();
            category.CategoryID = dr["CategoryID"].ToString();
            category.ShortName = dr["ShortName"].ToString();
            category.LongName = dr["LongName"].ToString();
            categoryList.Add(category);
        }
        dr.Close();
        con.Close();
        return categoryList;
    }
}
```

# Description

+   * You can use DataObject and DataObjectMethod attributes to mark data access classes and methods. Visual Studio uses these attributes to determine which classes and methods to list in the drop-down lists of the Configure Data Source wizard.
+   * The DataObject and DataObjectMethod attributes are stored in the System.ComponentModel namespace.
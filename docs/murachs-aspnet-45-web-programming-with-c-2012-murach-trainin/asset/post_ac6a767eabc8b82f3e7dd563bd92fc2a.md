
## The aspx code for the GridView and ObjectDataSource controls

```
<asp:GridView ID="grdProducts" runat="server"
    AutoGenerateColumns="False" DataKeyNames="ProductID"
    DataSourceID="ObjectDataSource1" AllowPaging="True" PageSize="8"
    AllowSorting="True" OnSorting="grdProducts_Sorting">
    <Columns>
        <asp:BoundField DataField="ProductID" HeaderText="ID"
            ReadOnly="True" SortExpression="ProductID">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="75px" />
        </asp:BoundField>
        <asp:BoundField DataField="Name" HeaderText="Name"
            SortExpression="Name">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="200px" />
        </asp:BoundField>
        <asp:BoundField DataField="CategoryID" HeaderText="Category"
            SortExpression="CategoryID" />
        <asp:BoundField DataField="UnitPrice" HeaderText="Price"
            DataFormatString="{0:c}"
            ItemStyle HorizontalAlign="Right" />
        <asp:BoundField DataField="OnHand" HeaderText="On Hand"
            ItemStyle HorizontalAlign="Right" />
    </Columns>
</asp:GridView>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    SelectMethod="GetProducts" TypeName="ProductDB">
    EnablePaging="True" StartRowIndexParameterName="startIndex"
    SelectCountMethod="SelectCount" MaximumRowsParameterName="maxRows"
    SortParameterName="sortOrder" />
</asp:ObjectDataSource>
```

## The Default.aspx.cs file

```
public partial class Default_aspx : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
            ViewState["InitialSort"] = true;
    }

    protected void grdProducts_Sorting(object sender, GridViewSortEventArgs e)
    {
        if (ViewState["InitialSort"] == null)
        {
            ViewState.Remove("InitialSort");
            if (e.SortExpression == ProductDB.DefaultSortColumn)
                e.SortDirection = SortDirection.Descending;
        }
    }
}
```

## How to create a data access class that provides for paging and sorting

Figure 17-19 shows the code for a data access class that’s used by the object data source you saw in the last figure. This class includes three methods, GetProduct is a select method that returns the products for the requested page in the requested sequence. The method named LoadProductList, which isn’t shown here, uses standard ADO.NET code to get all the products from the database and store them in the List<Product> object named productList that’s declared at the class level. This method uses caching so the products only have to be retrieved from the database once. After that, they’re retrieved from the cache. (Because the select method doesn’t return a dataset, this can’t be accomplished using the caching attributes of the object data source.) Finally, the method named SelectCount returns a count of the products in the product list.

Before I go on, you should notice the public constant that’s coded at the class level. This is the constant that’s used by the code-behind file that you saw in the last figure. It indicates that, by default, the products are sorted by the Name column in ascending sequence.

The body of the select method starts by calling the LoadProductList method. Then, it uses a switch statement to determine how the products should be sorted. To do that, the parameter that contains the sort expression, sortOrder, is used as the switch expression. Then, the case labels implement the six possible sort sequences: ascending and descending for each of the three sort columns.

Each case label uses LINQ extension methods to sort the products and return the products for the requested page. For example, if the user clicks the ID header in the GridView control when the web page is first displayed, the statement in the second case label is executed. This statement uses the OrderBy method to sort the products by the ProductID column. Then, it uses the Skip method to skip to the product that’s specified by the startIndex parameter, and it uses the Take method to retrieve up to the number of products specified by the maxRows parameter. Finally, it uses the ToList method to convert the resulting IEnumerable object to a List<Product> object, and it returns the list to the object data source.

Note that the first time the select method is called, no value is passed to the sortOrder parameter. Because of that, the statement in the default label is executed, which sorts the products by name in ascending sequence.

Now, take a look at the statements for the fourth and fifth case labels, which are executed when the user clicks the Category header in the GridView control. The first time this header is clicked, the statement in the fourth label sorts the products by category ID in ascending sequence, then by product name in ascending sequence. The second time it’s clicked, the statement in the fifth label sorts the products by category ID in ascending sequence, then by product name in descending sequence.

Note that if the application didn’t provide for sorting, the switch statement wouldn’t be needed. Instead, you could provide for paging using a single statement like this that returns the rows for the requested page:

```
return productList.Skip(startIndex).Take(maxRows).ToList();
```

## The data access class used by the object data source

```
using System;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Data.SqlClient;
using System.ComponentModel;
using System.Collections.Generic;

[DataObject(true)]
public static class ProductDB
{
    public const string DefaultSortColumn = "Name";
    private static List<Product> productList;

    [DataObjectMethodAttribute(DataObjectMethodType.Select)]
    public static List<Product> GetProducts(int startIndex, int maxRows,
        string sortOrder)
    {
        LoadProductList();
        switch (sortOrder)
        {
            case "Name DESC":
                return productList.OrderByDescending(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "ProductID":
                return productList.OrderBy(p => p.ProductID)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "ProductID DESC":
                return productList.OrderByDescending(p => p.ProductID)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "CategoryID, Name":
                return productList.OrderBy(p => p.CategoryID)
                    .ThenBy(p => p.Name).Take(maxRows).ToList();
            case "CategoryID, Name DESC":
                return productList.OrderBy(p => p.CategoryID)
                    .ThenByDescending(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
            default:
                return productList.OrderBy(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
        }
    }

    public static int SelectCount()
    {
        return productList.Count;
    }
    .
    .
    .
}
```

Figure 17-19 A data access class that provides for paging and sorting

## Perspective

In this chapter, you've learned how to use object data sources to build 3-layer web applications. As you've seen, object data sources take advantage of the data binding features of ASP.NET but still separate the presentation code from the data access code. Because of that, you may want to use object data sources instead of SQL data sources and thus build 3-layer applications.

If you decide that you do want to use object data sources in your applications, you will want to learn more about using ADO.NET code. For that, we recommend our ADO.NET book for C# programmers, which provides a complete course in ADO.NET database programming. When you finish it, you'll be able to use ADO.NET with or without data sources.

## Terms

| 3-layer architecture | data object class |
| presentation layer | data access class |
| middle layer | business object |
| business rules | data object |
| database layer | data component |
| object data source | reflection |
| ADO.NET (Active Data Objects) | C# attribute |
| business object class | |

## Summary

- In a 3-layer architecture, the presentation layer consists of the web pages that define the user interface. The middle layer consists of the classes that implement the business rules for the application and manage the data access for the web pages. And the database layer consists of the database itself.
- One way to build 3-layer applications is to use object data sources. With this approach, you use the classes and members of ADO.NET to develop the data access classes that enforce the business rules and work with the database.
- Three of the ADO.NET classes that you can use with object data sources are the SqlConnection, SqlCommand, and the SqlDataReader classes.
- The ObjectDataSource control specifies the name of the data access class and the names of the methods in the class that select, update, delete, and insert data. This control also determines the parameters that are passed to the methods.
- Reflection is a .NET feature that provides information about the compiled classes and methods at runtime.
- You can use the DataObject and DataObjectMethod attributes in the C# code for your data access classes to identify the classes and methods. These attributes determine what's in the drop-down lists in the Configure Data Source wizard.

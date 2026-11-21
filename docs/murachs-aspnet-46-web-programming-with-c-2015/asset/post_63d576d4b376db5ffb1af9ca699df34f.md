
## Attributes in the System.Web.ModelBinding namespace

| Attribute | Description |
| :--- | :--- |
| Control | The value is provided by a control. |
| Cookie | The value is provided by a cookie. |
| Form | The value is provided by an HTML form field. |
| Querystring | The value is provided by a query string in the URL used to request the page. |
| RouteData | The value is provided by the route used to request the page. |
| Session | The value is provided by an item in session state. |
| ViewState | The value is provided by an item in view state. |

## A select method that accepts a value from a drop-down list

```csharp
public IQueryable<Product> grdProducts_GetData([Control] string ddlCategory)
{
    HalloweenEntities db = new HalloweenEntities();
    if (ddlCategory == null) return db.Products;
    else
        return from p in db.Products
               where p.CategoryID == ddlCategory
               select p;
}
```

## A select method that sets a default value

```csharp
public IQueryable<Product> grdProducts_GetData([Control] string ddlCategory)
{
    HalloweenEntities db = new HalloweenEntities();
    if (ddlCategory == null)
        ddlCategory = db.Categories.FirstOrDefault().CategoryID;

    return from p in db.Products
           where p.CategoryID == ddlCategory
           select p;
}
```

## A method declaration that uses a custom name for the parameter

```csharp
public IQueryable<Product> grdProducts_GetData(
    [Control("ddlCategory")] string catID)
```

## Description

- To filter the data that's returned by a select method, you add a parameter to the method's signature and decorate the parameter with a model binding attribute that indicates the source of its value.
- A select method that receives a parameter should provide for a null parameter. For example, it can return an entity collection or set a default value.
- You can give the parameter the same name as the source of the parameter's value, or you can give it a different name and then include the source name on the model binding attribute.

Figure 18-9 How to filter data

## How to provide for sorting and paging

The technique you use to provide for sorting and paging when you use model binding depends on the return type of the select method that's used by the data control. If the select method returns an IQueryable type, for example, you can provide for paging and sorting using the standard techniques that you learned about in chapters 14, 15, and 16. This is illustrated in the first two examples in figure 18-10.

In the first example, you can see that the select method returns an IQueryable type that retrieves all of the products in the Products table, sorted by product name. It's important to note here that the query that's defined by this method isn't executed by the method. Instead, the query itself is returned by the method. Because of that, the data control that uses this method can further refine the query before executing it against the database. For instance, the GridView control in the second example in this figure refines this query by applying paging using the AllowPaging and PageSize properties and by applying sorting using the AllowSorting and SortExpression properties. These are the same properties that you learned about in chapter 14 for providing paging and sorting for a GridView control.

The third example in this figure shows a select method that returns an IEnumerable type instead of an IQueryable type. Because an IEnumerable type returns the collection of objects that's specified by the query rather than the query itself, the data control can't modify the query before it's executed. In that case, the select method must provide for the paging and sorting that's specified by the data control. To do that, it must include the maximumRows, startRowIndex, and totalRowCount parameters for paging and the sortExpression parameter for sorting as indicated by the comment that's generated for the select method. Then, it must include code similar to the code you use to implement paging and sorting with an object data source control. Since it's not usually necessary to use this technique, it's not presented in this book.

## A select method with an IQueryable return type

```csharp
public IQueryable<Product> grdProducts_GetData() {
    return from p in db.Products orderby p.Name select p;
}
```

## A GridView control that provides for sorting and paging

```aspx
<asp:GridView ID="grdProducts" runat="server"
AutoGenerateColumns="False" DataKeyNames="ProductID"
AllowSorting="True" AllowPaging="True" PageSize="4"
ItemType="Ch18ProductList.Models.Product"
SelectMethod="grdProducts_GetData">
<Columns>
<asp:BoundField DataField="ProductID"
HeaderText="ID" /> </asp:BoundField>
<asp:BoundField HeaderText="Name" DataField="Name"
SortExpression="Name" </asp:BoundField>
<asp:BoundField HeaderText="Unit Price" DataField="UnitPrice"
SortExpression="UnitPrice" DataFormatString="{0:C}" >
</asp:BoundField>
<asp:BoundField HeaderText="On Hand" DataField="OnHand"
SortExpression="OnHand" >
</asp:BoundField>
</Columns>
<PagerStyle CssClass="pagerStyle" />
</asp:GridView>
```

## A select method with an IEnumerable return type

```csharp
public IEnumerable<Product> grdProducts_GetData() {
    return (from p in db.Products orderby p.Name select p).ToList();
}
```

## Description

- If a select method returns an IQueryable object, a data control that uses the select method can refine the query before it's executed against the database.
- To add paging to a data control that uses a select method with an IQueryable return type, you add the AllowPaging property. To add sorting, you add the AllowSorting property and then add a SortExpression property to each field that you want the user to be able to use for sorting.
- A select method with an IEnumerable return type returns the results of a query, so a data control can't refine the query before it's executed against the database. Because of that, the select method must provide for sorting and paging using the parameters listed in the comment that's generated for the method, as shown in figure 18-8. For more information on how to use these parameters, see the MSDN documentation.
- If you use a DynamicField control rather than a BoundField control, you don't need to set the SortExpression properties of the fields. To learn more about the DynamicField control, please see the MSDN documentation.

## A Product List application

To illustrate the basics of working with EF and model binding, figure 18-11 presents a Product List application. This application is similar in appearance to the Product List applications that you saw in chapters 13 and 17. However, instead of using SqlDataSource controls or ObjectDataSource controls to retrieve the data, it uses classes generated by EF and it binds the data directly to the drop-down list and GridView control.

This application shows how to filter data in a GridView control based on the value of a drop-down list. It also shows how to provide for sorting and paging when you use model binding. Finally, it shows how to work with related data in a strongly typed GridView control.

## The Product List application

![](img/5cb033197cf93d63092d2de16fc45438_682_0.png)

## Description

- The Category drop-down list uses EF and model binding to retrieve and display a list of categories from the Categories table.
- The Products GridView control uses EF and model binding to retrieve and display a list of products from the Products table.
- The select method for the GridView control has a parameter with a Control attribute to filter the product data based on the value of the Category drop-down list.
- The select method for the GridView control has an IQueryable return type, so the control can provide for sorting and paging.
- The GridView control is strongly typed, so it can use the properties of the Product type in a templated field that shows a calculated inventory value.

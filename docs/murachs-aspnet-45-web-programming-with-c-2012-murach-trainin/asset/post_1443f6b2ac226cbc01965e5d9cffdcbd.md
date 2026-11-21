
## The dialog boxes for configuring a data source

![](img/5851b0288f4f8850a77a096ee3768af3_580_0.png)

## Description

- You can use the Configure Data Source dialog boxes to configure an ObjectDataSource control by choosing Configure Data Source from its smart tag menu.
- The Choose a Business Object step lets you select the data access class you want to use.
- The Define Data Methods step includes tabs that let you choose the methods you want to use for select, update, insert, and delete operations.
- If you choose a method that requires parameters, a Define Parameters step will appear. This step will let you choose the source of each parameter required by the method. For example, you can specify that a drop-down list should be used as the source for a parameter.
- If you create a new data source from a bound control, the Data Source Configuration Wizard asks you to choose a data source type. To create an object data source, select the Object option. Then, when you click the Next button, the first dialog box shown above is displayed.

## A Product List application

To illustrate the basics of working with the ObjectDataSource control, figure 17-5 presents a Product List application. This application is identical in appearance to the Product List application that was presented in chapter 13. However, instead of using SqlDataSource controls to retrieve the data, it uses ObjectDataSource controls.

This figure also lists the methods that are provided by the data access class named ProductDB that is used by this application. The first method, GetAllCategories, returns an IEnumerable object (actually, a data reader) that contains the data for all of the categories in the Categories table. This data includes just the category ID and long name for each category.

The second method, GetProductsByCategory, returns an IEnumerable object (again, a data reader) that includes all of the products in the Products table that have the category ID that is supplied by a parameter. This parameter will be bound to the SelectedValue property of the drop-down list. As a result, the ID of the category selected by the user will be passed to the GetProductsByCategory method.

This application illustrates how the use of object data sources lets you separate the presentation code from the data access code. As you will see, all of the presentation code is in the aspx file. And all of the data access code is in the data access class that's named ProductDB.

## The Product List application

![](img/5851b0288f4f8850a77a096ee3768af3_582_0.png)

## Methods of the ProductDB class

| Method | Description |
|---|---|
| `GetAllCategories()` | Returns an IEnumerable object with the ID and long name of all the categories in the Categories table. |
| `GetProductsByCategory(categoryID)` | Returns an IEnumerable object with the ID, name, unit price, and on-hand quantity for all products in the Products table for the specified category. |

## Description

- The Category drop-down list is bound to an ObjectDataSource control that retrieves a list of categories from the Categories table.
- The DataList control is bound to a second ObjectDataSource control that uses a parameterized query to retrieve the products for a selected category. The CategoryID for the parameter is taken from the SelectedValue property of the drop-down list.
- Both ObjectDataSource controls use a data access class named ProductDB that contains the static methods that return a list of categories and the products for a specific category.

## The aspx file

Figure 17-6 shows the section element of the Default.aspx page for the Product List application. If you compare this listing with the listing shown in figure 13-17, you’ll discover that the only difference is that the SqlDataSource elements have been replaced by ObjectDataSource elements. In other words, the code for the drop-down list and DataList controls is identical whether the application uses a SQL data source or an object data source. (For this application, the formatting attributes for the data list have been stored in a skin, so you don’t see them here.)

In the first ObjectDataSource control, the TypeName attribute specifies ProductDB, and the SelectMethod attribute specifies GetAllCategories. As a result, the GetAllCategories method in the ProductDB data access class will be called to retrieve the category data when the drop-down list is bound.

The TypeName attribute for the second ObjectDataSource control also specifies ProductDB, and the SelectMethod attribute specifies GetProductsByCategory. Then, a ControlParameter element within the SelectParameters element is used to declare the CategoryID parameter that’s passed to the GetProductsByCategory method. This parameter is bound to the SelectedValue property of the drop-down list.

Because the data binding for this application is defined entirely in the aspx file, there is no code-behind file for this page. As a result, the only C# code for this application is in the ProductDB class, which is presented in the next figure.

## The section element of the Default.aspx file

```
<section>
<form id="form1" runat="server">
    <label>Choose a category:</asp:Label>
    <asp:DropDownList ID="ddlCategory" runat="server"
        DataSourceID="ObjectDataSource1" DataTextField="LongName"
        DataValueField="CategoryID" AutoPostBack="True">
    </asp:DropDownList><br />
    <asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
        SelectMethod="GetAllCategories" TypeName="ProductDB">
    </asp:ObjectDataSource>
    <asp:DataList ID="dlProducts" runat="server" DataKeyField="ProductID"
        DataSourceID="ObjectDataSource2">
        <HeaderTemplate>
        <table>
            <tr>
                <td class="col1">ID</td>
                <td class="col2">Product</td>
                <td class="col3">Unit Price</td>
                <td class="col4">On Hand</td>
            </tr>
        </table>
        </HeaderTemplate>
        <ItemTemplate>
        <table>
            <tr>
                <td class="col1">
                    <asp:Label ID="lblID" runat="server"
                        Text='<%# Eval("ProductID") %>' />
                </td>
                <td class="col2">
                    <asp:Label ID="lblName" runat="server"
                        Text='<%# Eval("Name") %>' />
                </td>
                <td class="col3">
                    <asp:Label ID="lblUnitPrice" runat="server"
                        Text='<%# Eval("UnitPrice", "{0:C}") %>' />
                </td>
                <td class="col4">
                    <asp:Label ID="lblOnHand" runat="server"
                        Text='<%# Eval("OnHand") %>' />
                </td>
            </tr>
        </table>
        </ItemTemplate>
    </asp:DataList>
    <asp:ObjectDataSource ID="ObjectDataSource2" runat="server"
        SelectMethod="GetProductsByCategory" TypeName="ProductDB">
        <SelectParameters>
            <asp:ControlParameter ControlID="ddlCategory" Name="CategoryID"
                PropertyName="SelectedValue" Type="String" />
        </SelectParameters>
    </asp:ObjectDataSource>
</form>
</section>
```

### Figure 17-6 The aspx file for the Product List application

## The ProductDB class

Figure 17-7 presents the C# code for the ProductDB class. To create this class, I used the Website > Add New Item command to add a class file to the App_Code folder. Then, I added the code for the public GetAllCategories and GetProductsByCategory methods. I also created a private method named GetConnectionString. This method is used by both of the public methods to retrieve the connection string for the Halloween database.

Before I explain the details of how these methods work, I want to point out the DataObject and DataObjectMethod attributes that appear in this class. These attributes are used to identify the class and methods as data objects, and you'll learn how to use them in figure 17-11. For now, just realize that they're used by the Configure Data Source wizard to determine which classes and methods to display when you configure an object data source.

The GetAllCategories method starts by creating a connection to the Halloween database. To get the connection for this database, it calls the GetConnectionString method. Next, this method creates a string variable that contains the Select statement that will be used to retrieve data from the Halloween database:

```sql
SELECT CategoryID, LongName
FROM Categories
ORDER BY LongName
```

Then, a SqlCommand object is created using the string variable that contains the Select statement and the connection object as parameters. Finally, the connection is opened, the ExecuteReader method of the command object is called to create a data reader object that contains the requested data, and the data reader is returned to the object data source.

The GetProductsByCategory method is slightly more complicated because it uses a parameter in its Select statement:

```sql
SELECT ProductID, Name, UnitPrice, OnHand
FROM Products
WHERE CategoryID = @CategoryID
ORDER BY ProductID
```

Here again, a SqlCommand object is created using this Select statement and the connection object. Then, a parameter named CategoryID is added to the command's Parameters collection before the connection is opened. This parameter is assigned the value of the CategoryID parameter that's passed to the method. Finally, the command is executed so it returns a data reader with the requested data.

The GetConnectionString method uses the ConfigurationManager class to retrieve the connection string named "HalloweenConnectionString" from the web.config file. As a result, the connection string for the Halloween database must be included in this file. Unlike when you configure a SQL data source, though, you can't save the connection string in the web.config file when you create an object data source. Instead, you have to manually add this connection string to the web.config file. To refresh your memory about the syntax of a connection string in this file, please refer to figure 13-4 in chapter 13.

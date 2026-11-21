
## A strongly typed GridView control that uses model binding

| ID | Short Name | Long Name | Product Count |
|---|---|---|---|
| costumes | Costumes | Costumes | 6 |
| masks | Masks | Masks | 3 |
| props | Props | Props | 8 |
| fx | FX | Special Effects | 6 |

## The aspx code

```
<asp:GridView ID="grdCategories" runat="server"
    AutoGenerateColumns="false" DataKeyNames="CategoryID"
    CssClass="table table-bordered table-striped table-condensed"
    OnPreRender="grdCategories_PreRender"
    ItemType="Ch18CategoryList.Models.Category"
    SelectMethod="grdCategories_GetData">
    <Columns>
        <asp:BoundField DataField="CategoryID" HeaderText="ID" />
        <asp:BoundField DataField="ShortName" HeaderText="Short Name" />
        <asp:BoundField DataField="LongName" HeaderText="Long Name" />
        <asp:TemplateField HeaderText="Product Count">
            <ItemTemplate>
                <asp:Label ID="Label1" runat="server"
                    Text='<%# Item.Products.Count %>'></asp:Label>
            </ItemTemplate>
        </asp:TemplateField>
    </Columns>
</asp:GridView>
```

## The code in the code-behind file that retrieves the data

```
using Ch18CategoryList.Models;
public IQueryable<Category> grdCategories_GetData()
{
    HalloweenEntities db = new HalloweenEntities();
    return from c in db.Categories.Include("Products")
           orderby c.LongName
           select c;
}
```

## Description

- ASP.NET model binding allows you to bind data directly to a data control rather than to a data source control like a SqlDataSource or ObjectDataSource control. To do that, you set the control's SelectMethod property to the name of a method that returns data.
- You can make a data control strongly typed by setting its ItemType property to the type returned by the select method. Then, you can use the Item and BindItem keywords to refer to the properties of that type, including its related objects, in templated fields.
- Like the Eval and Bind methods, the Item keyword is for one-way binding, while the BindItem keyword is for two-way binding. Figure 13-15 has more information about this.

When you use model binding, you should know that the names of the properties in the entity objects aren't available from the designer for a data control, even if the control is strongly typed. Because of that, you have to enter the names of the properties manually. If you use the Fields dialog box to create the bound fields shown in the GridView control in figure 18-7, for example, you have to enter a name for the DataField and HeaderText properties shown here. If you use sorting as described later in this chapter, you'll also have to enter the name of the property to use for each sort expression. In addition, you have to enter the appropriate property or properties for the DataKeyNames property of the control.

## How to use IntelliSense to work with model binding

Figure 18-8 presents three of the IntelliSense features that Visual Studio provides to make it easier to work with model binding. First, IntelliSense helps you select a value for the ItemType property of a data control. You can see how this works in the first example in this figure. Here, the Category and Product types that are included in the Entity Data Model, as well as the HalloweenEntities type that defines the object context, are included in the list.

Note that if you've just added or updated the edmx file, you may not see the types you want in this list. In that case, you'll need to build the solution first. Then, the types you need should be listed.

Next, Visual Studio provides IntelliSense to help you select a value for the SelectMethod property of the control as well as the UpdateMethod, InsertMethod, and DeleteMethod properties that you'll see later. If the code-behind file for the page already contains one or more methods that have the appropriate signature, those methods are included in the list that's displayed. This is illustrated in the second example in this figure. Here, a method named grdCategories_GetData is included in the list. As you saw in the previous figure, this method returns an IQueryable<Category> object.

The list that's displayed for the SelectMethod, UpdateMethod, InsertMethod, and DeleteMethod properties also include a <Create New Method> option. You can use this option to generate the starting code for the method, sometimes called a method stub. The starting code that Visual Studio generates for a select method is shown in this figure. Notice that this code uses fully qualified names by default, but you can add a using directive for the Models folder as shown in the previous figure to simplify these names. Also notice the comment at the beginning of this code. You'll learn more about what these comments are referring to shortly.

It's important to know that the order in which you select an item type and generate a method stub affects the code that's generated for the stub. If you select the item type first as shown here, the method stub will return a generic IQueryable object of the selected type. If you generate the method stub first, though, the method stub will return a non-generic IQueryable object. Then, if you don't change the return type to a generic object, the data control won't be strongly-typed, which means that you won't be able to work with its properties as shown in the previous figure. Because of that, you should always select an item type before generating a method stub.

## How to set the ItemType property to an entity class

![](img/5cb033197cf93d63092d2de16fc45438_676_0.png)

## How to generate a method stub for the SelectMethod property

![](img/5cb033197cf93d63092d2de16fc45438_676_1.png)

## How to work with the properties of a type in a template

![](img/5cb033197cf93d63092d2de16fc45438_676_2.png)

## The starting code that's generated for a select method

```
// The return type can be changed to IEnumerable, however to support
// paging and sorting, the following parameters must be added:
//     int maximumRows
//     int startRowIndex
//     out int totalRowCount
//     string sortByExpression
public IQueryable<Ch18CategoryList.Models.Category> grdCategories_GetData()
{
    return null;
}
```

## Description

- You can use IntelliSense to set the ItemType property to one of the entity classes created by EF. If these classes don't appear, you may need to build the solution.
- Once the ItemType property is set, you can use IntelliSense in templated fields to work with that type's properties.
- You can use IntelliSense to generate a method stub for the SelectMethod property in the code-behind file. You can also do this for a control's InsertMethod, UpdateMethod, and DeleteMethod properties.
- If you set the ItemType property before you set the SelectMethod property, the method stub that's generated by Visual Studio has a return type of an IQueryable object of that type. Otherwise, it has a return type of a non-generic IQueryable object.

Visual Studio also provides IntelliSense for working with the Item and BindItem keywords in templated fields. If you enter the Item keyword followed by the dot operator, for example, a list that includes the members of the underlying object is displayed. In the third example in figure 18-8, for instance, the Products navigation property of the Category object was selected. Then, after another dot operator was entered, the members of the Products collection were displayed. Note that for this to work, the ItemType property of the control must be set.

## How to filter data

Just as you can with data source controls, you can use a value from sources like cookies, query strings, routes, or other controls to filter the data that’s displayed in a data control that uses model binding. Instead of using parameter elements, however, you use the model binding attributes that are found in the System.Web.ModelBinding namespace. Some of these attributes are listed in the table in figure 18-9.

To do this kind of filtering with model binding, you add a parameter to the select method as shown in the first example in this figure. Then, you decorate that parameter with the appropriate attribute. In this case, a GridView control is filtered using the value of a drop-down list named ddlCategory. Because of that, the Control attribute is used, which tells the model binding framework that the source of the parameter’s value is another control on the page. Notice that the parameter that’s used has the same name as the control.

When you create a select method that accepts a parameter for filtering, it should provide for situations where the value of the parameter is null. In the first example shown here, for instance, the code returns all the products in the Products collection if the parameter is null. Otherwise, it uses the parameter to filter the products by category ID. In contrast, the select method in the second example assigns a default value to the parameter. In this case, the ID of the first category is assigned to the parameter. Then, that value is used to filter the products by category ID.

The third example in this figure shows the declaration for a method that uses a parameter name that’s different from the name of the drop-down list. Here, the name of the control is coded on the Control attribute. This can make it clearer that you’re referring to the value of the control rather than the control itself.

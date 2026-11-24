
Table 10-12 lists the main properties shared by all column types.

## TABLE 10-12 Common Properties of GridView Columns

| Property | Description |
|---|---|
| AccessibleHeaderText | The text that represents abbreviated text read by screen readers of Assistive Technology devices. |
| FooterStyle | Gets the style object for the column's footer. |
| FooterText | Gets and sets the text for the column's footer. |
| HeaderImageUrl | Gets and sets the URL of the image to place in the column's header. |
| HeaderStyle | Gets the style object for the column's header. |
| HeaderText | Gets and sets the text for the column's header. |
| InsertVisible | Indicates whether the field is visible when its parent data-bound control is in insert mode. This property does not apply to GridView controls. |
| ItemStyle | Gets the style object for the various columns' cells. |
| ShowHeader | Indicates whether the column's header is rendered. |
| SortExpression | Gets and sets the expression used to sort the grid contents when the column's header is clicked. Typically, this string property is set to the name of the bound data field. |

The properties listed in the table represent a subset of the properties that each column type actually provides. In particular, each type of column defines a tailor-made set of properties to define and configure the bound field.

## Bound Fields

The BoundField class represents a field that is displayed as plain text in a data-bound control such as GridView or DetailsView. To specify the field to display, you set the DataField property to the field's name. You can apply a custom formatting string to the displayed value by setting the DataFormatString property. The NullDisplayText property lets you specify alternative text to display should the value be null. Finally, by setting the ConvertEmptyStringToNull property to true, you force the class to consider empty strings as null values.

A BoundField can be programmatically hidden from view through the Visible property, while the ReadOnly property prevents the displayed value from being modified in edit mode. To display a caption in the header or footer sections, set the HeaderText and FooterText properties, respectively. You can also choose to display an image in the header instead of text. In this case, you set the HeaderImageUrl property.

## Button Fields

A button field is useful to put a clickable element in a grid's column. You typically use a button field to trigger an action against the current row. A button field represents any action that you want to handle through a server-side event. When the button is clicked, the page posts back and fires a RowCommand event. Figure 10-6 shows a sample.

| Product | Packaging | Price |
|---|---|---|
| Chai | 10 boxes x 20 bags | $18.00 |
| Chang | 24 - 12 ounce bottles | $19.00 |
| Aniseed Syrup | 12 - 550 ml bottles | $10.00 |
| Chef Anton's Cajun Seasoning | 48 - 6 oz jars | $22.00 |
| Chef Anton's Gumbo Mix | 36 boxes | $21.35 |
| Grandma's Boysenberry Spread | 12 - 8 oz jars | $25.00 |
| Uncle Bob's Organic Dried Pears | 12 - 1 lb pkgs. | $30.00 |
| Northwoods Cranberry Sauce | 12 - 12 oz jars | $40.00 |
| Mishi Kobe Niku | 18 - 500 g pkgs. | $97.00 |
| Ikura | 12 - 200 ml jars | $31.00 |

## Your Shopping Cart

| Quantity | Product | Total |
|---|---|---|
| 1 | Grandma's Boysenberry Spread | 25.0000 |
| 1 | Aniseed Syrup | 10.0000 |
| 1 | Tofu | 31.0000 |
| 1 | Chai | 19.0000 |

FIGURE 10-6 Button fields in a GridView control.

The following listing shows the markup code behind the grid in the figure:

```
<asp:GridView ID="GridView1" runat="server" DataSourceID="ObjectDataSource1"
    AutoGenerateColumns="False" AllowPaging="True"
    OnRowCommand="GridView1_RowCommand">
    <PagerSettings Mode="NextPreviousFirstLast" />
    <Columns>
        <asp:BoundField datafield="ProductName"
            headertext="Product" />
        <asp:BoundField datafield="QuantityPerUnit"
            headertext="Packaging" />
        <asp:BoundField datafield="UnitPrice"
            headertext="Price"
            htmlencode="False"
            dataformatstring="{0:C}">
            <itemstyle horizontalalign="right" />
        </asp:BoundField>
        <asp:ButtonField buttonType="Button" text="Add" CommandName="Add" />
    </Columns>
</asp:GridView>
```

Product information is displayed using a few BoundField objects. The sample button column allows you to add the product to the shopping cart. When users click the button, the RowCommand server event is fired. In case multiple button columns are available, the CommandName attribute lets you figure out which button was clicked. The value you assign to CommandName is any unique string that the code-behind class can understand. Here's an example:

```
void GridView1_RowCommand(object sender, GridViewCommandEventArgs e)
{
    if (e.CommandName.Equals("Add"))
    {
        // Get the index of the clicked row
        int index = Convert.ToInt32(e.CommandArgument);

        // Create a new shopping item and add it to the cart
        AddToShoppingCart(index);
    }
}
```

In the sample, the button column shows fixed text for all data items. You get this by setting the Text property on the ButtonField class. If you want to bind the button text to a particular field on the current data item, you set the DataTextField property to the name of that field.

You can choose different styles for the button—push, link, or image. To render the button as an image, do as follows:

```
<asp:buttonfield buttontype="Image" CommandName="Add"
ImageUrl="images/cart.gif" />
```

To add a ToolTip to the button (or the image), you need to handle the RowCreated event. (I'll discuss this in more detail later in the chapter.)

> Note The DataFormatString property of the BoundField class doesn't work properly without the additional attribute HtmlEncode="false". The reason is because ASP.NET first HTML-encodes the value of bound field and then applies the formatting. But at that point, the bound value is no longer affected by the specified format string. Enabling HTML-encoding earlier in the cycle is a security measure aimed at preventing cross-site scripting attacks.

## Hyperlink Fields

Hyperlink columns point the user to a different URL, optionally displayed in an inner frame. Both the text and URL of the link can be obtained from the bound source. In particular, the URL can be set in either of two ways: through a direct binding to a data source field or by using a hard-coded URL with a customized query string. You choose the direct binding if the URL is stored in one of the data source fields. In this case, you set the DataNavigateUrlFields property to the name of the column. In some situations, though, the URL to access is application specific and is not stored in the data source. In this case, you can set the DataNavigateUrlFormatString property with a hard-coded URL and with an array of parameters in the query string, as follows:

```
<asp:HyperLinkField DataTextField="productname"
HeaderText="Product"
DataNavigateUrlFields="productid"
DataNavigateUrlFormatString="productinfo.aspx?id={0}"
Target="_ProductView" />
```

When the user clicks, the browser fills the specified frame window with the contents of the productinfo.aspx?id=xxx URL, where xxx comes from the productid field. The URL can include multiple parameters. To include more data-bound values, just set the DataNavigateUrlFields property to a comma-separated list of field names. This behavior extends that of the DataGrid's hyperlink column in that it supports multiple parameters.

The text of the hyperlink can be formatted too. The DataTextFormatString property can contain any valid markup and uses the {0} placeholder to reserve space for the data-bound value. (See Figure 10-7)

| Product | Packaging | Price |
|---|---|---|
| Chai | 10 boxes x 20 bags | $18.00 |
| Chang | 24 - 12 oz bottles | $19.00 |
| Aniseed Syrup | 12 - 550 ml bottles | $10.00 |
| Chef Anton's Cajun Seasoning | 48 - 6 oz jars | $22.00 |
| Chef Anton's Gumbo Mix | 36 boxes | $21.35 |
| Grandma's Boysenberry Spread | 12 - 8 oz jars | $25.00 |
| Uncle Bob's Organic Dried Pears | 12 - 14 oz pkgs. | $30.00 |
| Northwoods Cranberry Sauce | 12 - 12 oz jars | $40.00 |
| Northwoods Cranberry Sauce | 12 - 12 oz jars | $40.00 |
| Queso Cabrales | 1 kg pkg. | $21.00 |
| Queso Manchego La Pastora | 500 g pkg. | $38.00 |

## FIGURE 10-7 Hyperlink fields in a GridView control.

## Check Box Fields

The CheckBoxField column is a relatively simple bound column that displays a check box. You can bind it only to a data field that contains Boolean values. A valid Boolean value is a value taken from a column of type Bit in a SQL Server table (and analogous types in other databases) or a property of type bool in the control is bound to a custom collection. Any other form of binding will result in a parsing exception. In particular, you get an exception if you bind a CheckBoxField column to an integer property, thus implicitly assuming that 0 is false and a nonzero value is true.

## Image Fields

The ImageField column type represents a field that is displayed as an image in a data-bound control. The cell contains an  element, so the underlying field must reference a valid URL. You can compose the URL at will, though. For example, you can use the DataImageUrlField to perform a direct binding where the content of the field fills the Src

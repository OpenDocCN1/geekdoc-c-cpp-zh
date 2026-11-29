
Table 17-6 describes the 18 field templates provided by Dynamic Data.

## TABLE 17-6: Field Templates

| FILE | DESCRIPTION |
| :--- | :--- |
| Boolean.ascx | Uses a CheckBox control to display Boolean data. |
| Boolean_Edit.ascx | Uses a CheckBox control to enable users to edit a Boolean value. |
| Children.ascx | Uses a HyperLink control to display the fields that have a one-to-many relationship, and offers a redirection to the relation entity detailed view. |
| Children_Insert.ascx | This control has the functionality to prevent the insertion of a child field value while the field is being added. |
| DateTime.ascx | Uses a Literal control to display DateTime data. |
| DateTime_Edit.ascx | Uses a TextBox control to enable users to edit a DateTime value. It supports the Regex class. |
| Decimal_Edit.ascx | Uses a TextBox control to enable users to edit decimal and numeric values. It supports the Regex class. |
| Enumeration.ascx | Displays enumeration values. |
| Enumeration_Edit.ascx | Uses a DropDownList control to enable users to select from a list of enumeration values in a combo box. |
| ForeignKey.ascx | Uses a HyperLink control to display the fields that have a many-to-one relationship and offers a redirection to the relation entity detailed view. |
| ForeignKey_Edit.ascx | Uses a DropDownList control to enable users to edit fields that have a many-to-one relationship, selecting from a list of related values in a combo box. |
| Integer_Edit.ascx | Uses a TextBox control to enable users to edit integer values. It supports the Regex class. |
| Multiline_Edit.ascx | Uses a TextBox control (with its MultiLine property set to true) to enable users to edit a text block. It also renders a RegularExpressionValidator control when the data model defines a RegularExpression attribute. |
| ManyToMany.ascx | Displays many-to-many fields, when the table is a pure join one and the application's data model is based on ADO.NET Entity Framework. LINQ to SQL doesn't support many-to-many relationships. |
| ManyToMany_Edit.ascx | Enables users to edit fields that have a many-to-many relationship in a pure join table and the application's data model is based on ADO.NET Entity Framework. LINQ to SQL doesn't support many-to-many relationships. |
| Text.ascx | Uses a Literal control to display string and many numeric data types. |
| Text_Edit.ascx | Uses a TextBox control (with its TextMode property set to SingleLine) to enable users to edit single-line text. It also renders a RegularExpressionValidator control when the data model defines a RegularExpression attribute. The MaxLength property for the TextBox control is enforced according to the maximum length defined in the field in the data model. |
| Url.ascx | Uses a HyperLink control to display URLs. |

By default, Dynamic Data uses the edit-mode field templates for the insert mode when doesn't find a user control defined with the _Insert.ascx suffix.

## Working with Entity Templates

Entity templates are user controls that allow you to customize the layout for a table. They are user controls derived from the EntityTemplateUserControl class (System.Web.DynamicData.EntityTemplateUserControl). The default entity templates display the fields in a two-column table — one column for the field names, and the other for the field values.

Dynamic Data provides three entity templates, found in the DynamicData/EntityTemplates folder. They are included in the page templates that define the different operations, as shown in Table 17-7.

## TABLE 17-7: Entity Templates

| FILE | INCLUDED IN THE PAGE TEMPLATE |
| :--- | :--- |
| Default.ascx | Details.aspx |
| Default_Edit.ascx | Update.aspx |
| Default_Insert.ascx | Insert.aspx |

The combined-page mode ListDetails.aspx page template will also use the three entity templates.

The entity templates use the previously explained field templates to display the fields. The page templates display the corresponding entity template using the DynamicEntity control and replacing it with the appropriate entity template at run-time.

If you want to display the fields with a different organization, you can define a new entity template for the desired table. Follow these steps to create a new customized entity template for the Game table:

- 1. Right-click on the EntityTemplates sub-folder located in the DynamicData folder, and select Add New Item in the context menu that appears. A template selection dialog box will appear.
- 2. Select “Web User Control for Visual C#” under Installed Templates and activate the “Place code in separate file” checkbox.
- 3. Enter the name for the entity set representing the table (Games.ascx), and click Add.

> By default, the entity set representing the table will have a plural form because both LINQ to SQL and ADO.NET Entity Framework pluralize the generated object names. For example, Games represents the Game table. However, it is always convenient to check the data model for the name of the entity set representing the table.

- 4. Enter the markup shown in Listing 17-5 in the Games.ascx file. This markup creates a new layout of the Game table displaying its field names and values.
- 5. Open the class file for the page (Games.aspx.cs) and replace the base class from UserControl to System.Web.DynamicData.EntityTemplateUserControl, as shown in the following definition:

```
public partial class DynamicData_EntityTemplates_Games :
System.Web.DynamicData.EntityTemplateUserControl
```

## LISTING 17-5: A Customized Entity Template, Games.aspx.

```
<%@ Control Language="C#" AutoEventWireup="true" CodeFile="Games.ascx.cs" Inherits="DynamicData_EntityTemplates_Games" %>
<tr>
<td class="DDLightHeader">
<asp:Label ID="Label1" runat="server" Text="Name" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl1" runat="server" DataField="Name" />
</td>
</tr>
<tr class="DDLightHeader">
<asp:Label ID="Label3" runat="server" Text="Game's category" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl4" runat="server"
DataField="GameCategory" />
</td>
</tr>
<tr>
<td class="DDLightHeader">
<asp:Label ID="Label2" runat="server" Text="Release date" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl3" runat="server" DataField="ReleaseDate" />
</td>
</tr>
<tr>
<td class="DDLightHeader">
<asp:Label ID="Label4" runat="server" Text="Was it played?" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl5" runat="server" DataField="Played" />
</td>
</tr>
```

Code file (RetroGamesWeb2/DynamicData/EntityTemplates/Games.aspx) available for download at Wrox.com

Now, when you select a record from the Games entity for its detailed view at the bottom of the grid will be as shown in Figure 17-30 because it will use the previously defined Games.aspx entity template to display its field names and values.

![](img/82380937858cf194794c233587bd3c1e_784_0.png)

### FIGURE 17-30: New layout in detailed view

The markup code shown in Listing 17-5 is very easy to understand. It defines a Label control for each field and a DynamicControl control to render the field using the corresponding field template at run-time.

The following lines defined the label and the dynamic control for the Played field. In this case, the label displays the text Was it played? instead of the default field name:

```
<td class="DDLightHeader">
<asp:Label ID="Label4" runat="server" Text="Was it played?" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl5" runat="server" DataField="Played" />
</td>
```

The Game table has a foreign key, GameCategoryId. However, you don't want to display the numeric value; you want to show the value of the Name field in the related GameCategory table. Therefore, you must specify GameCategory, the foreign table, for the DataField property, instead of GameCategoryId, as shown in the following lines:

```
<td class="DDLightHeader">
<asp:Label ID="Label1" runat="server"
Text="Game's category" />
</td>
<td>
<asp:DynamicControl ID="DynamicControl4" runat="server"
DataField="GameCategory" />
</td>
```

## Working with Filter Templates

ASP.NET Dynamic Data uses filter templates to render the UI for data filtering. They are user controls derived from the QueryableFilterUserControl class (System.Web.DynamicData.QueryableFilterUserControl). As previously described, data filtering allows the user to display the rows based on a value in a selected column, using a DropDownList control. Dynamic Data provides three filter templates, found in the DynamicData/Filters folder, as shown in Table 17-8.

## TABLE 17-8: Filter Templates

| FILE | DESCRIPTION |
| :--- | :--- |
| Boolean.ascx | Displays the following values: All, True, and False. |
| Enumeration.ascx | Displays the string representations of the enumeration values. It also offers the All value to remove the filter. |
| ForeignKeys.ascx | Displays the values from the related table. It also offers the All value to remove the filter. |

If the associated field value accepts nulls, all the filters also provide a {Not set} value.

If you want to display Yes and No instead of True and False for the Boolean filters in a Dynamic Data website, you can make a few changes to the default filter template.

Follow these steps to customize the Boolean.ascx filter template:

- 1. Listing 17-6 shows the code for Boolean.ascx. Add the Label control writing the boldfaced line of code. This way, the text {yes/no/all filter} will appear before the field name and the combo box (DropDownList control).

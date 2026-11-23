that columns are represented by object type properties, regardless of the type. You just have to ensure that the name of the property matches the name of the column.

The code shown here can be used with the example web sites introduced in the previous section to hide the addresses of customers.

# Customizing Templates

As mentioned earlier in the chapter, dynamic data is generated through a system of templates. There are page templates that are used for laying out controls within different types of list and details pages, and field templates for displaying different data types in display, edit, and foreign key selection modes.

All of these templates are located in the DynamicData subfolder of a dynamic data web site, which has the nested subfolders described in the following table.

# Dynamic Data Template Directories

| DIRECTORY | DESCRIPTION |
| :--- | :--- |
| Content | This folder contains images that are used in other templates as well as the template for pagination (which is applied automatically when lists of data are long). |
| CustomPages | Use this directory if you want to supply custom pages. |
| EntityTemplates | This directory contains user control templates that are used to display a single row of data on a page, in either view, edit, or insert mode. |
| FieldTemplates | This directory contains user control templates that are used to display individual column data. |
| Filters | This directory contains user control templates that are used to display filters for foreign key relationships. In the default code, these are drop-down lists. For example, the list page for Orders includes a filter to display only those orders that are associated with a particular user. |
| PageTemplates | This directory contains the main templates that are used to display single or multiple rows of data in various modes of operation. The body of these pages uses the user control templates from the other directories to build its content. |

It is worth digging into these templates and their code-behind to see how everything fits together. For example, text columns are displayed using two field templates in the FieldTemplates directory. The first of these, Text.ascx, is as follows:

```
`<asp:Literal runat="server" ID="Literal1" Text='<%# FieldValueString %>' />`
```

This code is fairly self-explanatory — it simply outputs the text value of a column in a Literal control. If, though, the column is in an editable mode, Text_Edit.ascx is used instead:

```
`<asp:TextBox ID="TextBox1" runat="server" Text='<%# FieldValueEditString %>' CssClass="DDTextBox" />
<asp:RequiredFieldValidator runat="server" ID="RequiredFieldValidator1" CssClass="DDControl" ControlToValidate="TextBox1" Display="Dynamic" Enabled="False" />
<asp:RegularExpressionValidator runat="server" ID="RegularExpressionValidator1" CssClass="DDControl" ControlToValidate="TextBox1" Display="Dynamic" Enabled="False" />
<asp:DynamicValidator runat="server" ID="DynamicValidator1" CssClass="DDControl" ControlToValidate="TextBox1" Display="Dynamic" />`
```

A TextBox control is used here to render the control so that it is editable, and a combination of the three validation controls is used to provide validation functionality if required. Exactly how these validation controls work is determined by the data model and its associated metadata. Non-nullable columns, for example, will result in the RequiredFieldValidator being active. The DynamicValidator control is used in conjunction with metadata attributes, for example, StringLength, which you can use to set the maximum permitted length of a string.

## Method and properties of the SqlDataSource class for inserting rows

| Method | Description |
| :--- | :--- |
| Insert() | Executes the Insert command defined for the data source. |

| Property | Description |
| :--- | :--- |
| InsertCommand | The Insert command to be executed. |
| InsertParameters["name"] | The parameter with the specified name. |

## Property of the Parameter class for inserting rows

| Property | Description |
| :--- | :--- |
| DefaultValue | The default value of a parameter. This value is used if no other value is assigned to the parameter. |

## Code that uses a SqlDataSource control to insert a row

```
protected void btnAdd_Click(object sender, EventArgs e)
{
    SqlDataSource1.InsertParameters["CategoryID"].DefaultValue
        = txtID.Text;
    SqlDataSource1.InsertParameters["ShortName"].DefaultValue
        = txtShortName.Text;
    SqlDataSource1.InsertParameters["LongName"].DefaultValue
        = txtLongName.Text;
    try
    {
        SqlDataSource1.Insert();
        txtID.Text = "";
        txtShortName.Text = "";
        txtLongName.Text = "";
    }
    catch (Exception ex)
    {
        lblError.Text = "A database error has occurred. " +
            "Message: " + ex.Message;
    }
}
```

## Description

- The GridView control doesn't support insert operations, but you can use the GridView's data source to insert rows into the database. When you do, the new row will automatically be shown in the GridView control.
- To provide for inserts, the page should include controls such as text boxes for the user to enter data and a button that the user can click to insert the data.
- To use a SqlDataSource control to insert a database row, first set the DefaultValue property of each insert parameter to the value you want to insert. Then, call the Insert method.
- The Insert method may throw a SqlException if a SQL error occurs. The most likely cause for the exception is a primary key constraint violation.

## A maintenance application that uses a GridView control

To give you a better idea of how you can use a GridView control to update, delete, and insert data, the following topics present an application that maintains the Categories table in the Halloween database.

## The Category Maintenance application

Figure 14-12 introduces you to the Category Maintenance application. It lets the user update, delete, and insert rows in the Categories table of the Halloween database. Here, a GridView control is used to display the rows in the Categories table along with Edit and Delete buttons. In this figure, the user has clicked the Edit button for the third data row, placing that row in edit mode.

Beneath the GridView control, three text boxes let the user enter data for a new category. Then, if the user clicks the Add New Category button, the data entered in these text boxes is used to add a category row to the database. Although it isn’t apparent from this figure, required field validators are used for each text box. Also, there’s a label control beneath the GridView control that’s used to display error messages when an update, delete, or insert operation fails.

## The Category Maintenance application

![](img/5851b0288f4f8850a77a096ee3768af3_486_0.png)

## Description

- The Category Maintenance application uses a GridView control to let the user update or delete rows in the Categories table.
- To edit a category, the user clicks the Edit button. This places the GridView control into edit mode. The user can then change the Short Name or Long Name and click Update. Or, the user can click Cancel to leave edit mode.
- To delete a category, the user clicks the Delete button.
- The user can add a category to the table by entering data into the text boxes beneath the GridView control and clicking the Add New Category button.
- If the user attempts to update or add a row with a column that is blank, an error message is displayed.

## The aspx file

Figure 14-13 shows the complete aspx listing for this application. Since most of this code has already been introduced, I’ll just point out a few highlights.

Part 1 of this figure shows the aspx code for the GridView control. It specifies that the data source is SqlDataSource1 and the primary key for the data is CategoryID. The five columns defined in the Columns element display the three columns from the data source, an Edit button, and a Delete button.

Part 2 of this figure shows the SqlDataSource control. Note that this data source includes the ConflictDetection and OldValuesParameterFormatString attributes. The ConflictDetection attribute indicates how update and delete operations are handled. By default, this attribute is set to CompareAllValues, which means that optimistic concurrency checking will be done. The OldValuesParameterFormatString attribute indicates the format of the parameter names that are used to hold original column values. By default, this attribute is set to original_{0}, which means that the name of each original parameter will include the name of the column prefixed with “original_”.

As a result of these two attribute values, these statements are used to retrieve, delete, update, and insert category rows:

```
SELECT [CategoryID], [ShortName], [LongName]
FROM [Categories]

DELETE FROM [Categories]
WHERE [CategoryID] = @Original_CategoryID
AND [ShortName] = @Original_ShortName
AND [LongName] = @Original_LongName

UPDATE [Categories]
SET [ShortName] = @ShortName,
[LongName] = @LongName
WHERE [CategoryID] = @Original_CategoryID
AND [ShortName] = @Original_ShortName
AND [LongName] = @Original_LongName

INSERT INTO [Categories]
([CategoryID], [ShortName], [LongName])
VALUES (@CategoryID, @ShortName, @LongName)
```

Here, the Where clauses implement optimistic concurrency by looking for rows that have the values originally retrieved. Then, the DeleteParameters, UpdateParameters, and InsertParameters elements in the aspx code define the parameters used by these statements.

Finally, part 3 of this figure shows the input controls used to enter the data for a new category. As you can see, each text box is validated by a required field validator that makes sure the user has entered data for the field. This validation is performed when the user clicks the Add New Category button. In addition, the MaxLength attribute is coded for each text box so the user can’t enter more characters than are allowed by the associated column in the data source.

## The Default.aspx file Page 1

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>
<%@ Register TagPrefix="uc1" TagName="Header" Src="Header.ascx" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
<title>Chapter 14: Category Maintenance</title>
<link href="Main.css" rel="stylesheet" type="text/css" />
</head>
<body>
<header>
<img src="Images/banner.jpg" alt="Halloween Store" />
</header>
<section>
<h1>Category Maintenance</h1>
<form id="form1" runat="server">
<asp:GridView ID="GridView1" runat="server"
AllowSorting="False" DataKeyNames="CategoryID"
DataSourceID="SqlDataSource1" ForeColor="Black"
OnRowDeleted="GridView1_RowDeleted"
OnRowUpdated="GridView1_RowUpdated">
<Columns>
<asp:BoundField DataField="CategoryID" HeaderText="ID"
ReadOnly="true" HorizontalAlign="Left" />
<ItemStyle Width="100px" />
<asp:BoundField DataField="ShortName" HeaderText="Short Name"
SortExpression="ShortName"
HeaderStyle HorizontalAlign="Left" />
<ItemStyle Width="150px" />
<asp:BoundField DataField="LongName" HeaderText="Long Name"
SortExpression="LongName"
HeaderStyle HorizontalAlign="Left" />
<ItemStyle Width="300px" />
<asp:CommandField ButtonType="Button" CausesValidation="False"
ShowEditButton="True" />
<asp:CommandField ButtonType="Button" CausesValidation="False"
ShowDeleteButton="True" />
</Columns>
<HeaderStyle BackColor="#1C5E55" Font-Bold="True"
ForeColor="White" />
<RowStyle BackColor="White" ForeColor="Black" />
<AlternatingRowStyle BackColor="#33AEBB" ForeColor="Black" />
<EditRowStyle BackColor="#746D11" ForeColor="White" />
</asp:GridView>
```

## Notes

- The GridView control is bound to the SqlDataSource1 data source.
- The Columns element includes child elements that define five columns. Three are for the bound fields; the other two are for the command buttons.

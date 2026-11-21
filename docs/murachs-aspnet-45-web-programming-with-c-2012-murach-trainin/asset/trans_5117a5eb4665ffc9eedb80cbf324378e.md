
## Default.aspx 文件

```
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConflictDetection="CompareAllValues"
    ConnectionString="<%$ ConnectionStrings:HallowConnectionString %>"
    OldValuesParameterFormatString="original_{0}"
    SelectCommand="SELECT [CategoryID], [ShortName], [LongName]
    FROM [Categories]"
    DeleteCommand="DELETE FROM [Categories]
    WHERE [CategoryID] = @original_CategoryID
    AND [ShortName] = @original_ShortName
    AND [LongName] = @original_LongName"
    InsertCommand="INSERT INTO [Categories]
    ([CategoryID], [ShortName], [LongName])
    VALUES (@CategoryID, @ShortName, @LongName)"
    UpdateCommand="UPDATE [Categories]
    SET [ShortName] = @ShortName,
    [LongName] = @LongName
    WHERE [CategoryID] = @original_CategoryID
    AND [ShortName] = @original_ShortName
    AND [LongName] = @original_LongName">
    <DeleteParameters>
    <asp:Parameter Name="original_CategoryID" Type="String" />
    <asp:Parameter Name="original_ShortName" Type="String" />
    <asp:Parameter Name="original_LongName" Type="String" />
    </DeleteParameters>
    <InsertParameters>
    <asp:Parameter Name="CategoryID" Type="String" />
    <asp:Parameter Name="ShortName" Type="String" />
    <asp:Parameter Name="LongName" Type="String" />
    </InsertParameters>
    <UpdateParameters>
    <asp:Parameter Name="ShortName" Type="String" />
    <asp:Parameter Name="LongName" Type="String" />
    <asp:Parameter Name="original_CategoryID" Type="String" />
    <asp:Parameter Name="original_ShortName" Type="String" />
    <asp:Parameter Name="original_LongName" Type="String" />
    </UpdateParameters>
</asp:SqlDataSource>
```

```
<p>To create a new category, enter the category information and click
Add New Category.</p>
<p>
<asp:Label ID="lblError" runat="server" EnableViewState="False">
</asp:Label>
</p>
<label>ID:</label>
<asp:TextBox ID="txtID" runat="server" MaxLength="10"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator1"
runat="server" ControlToValidate="txtID" CssClass="validator"
ErrorMessage="ID is a required field.">
</asp:RequiredFieldValidator><br />
<label>Short Name:</label>
<asp:TextBox ID="txtShortName" runat="server" MaxLength="15"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator2"
runat="server" ControlToValidate="txtShortName"
CssClass="validator"
ErrorMessage="Short Name is a required field.">
</asp:RequiredFieldValidator><br />
<label>Long Name:</label>
<asp:TextBox ID="txtLongName" runat="server" MaxLength="50"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator3"
runat="server" ControlToValidate="txtLongName"
CssClass="validator"
ErrorMessage="Long Name is a required field.">
</asp:RequiredFieldValidator><br />
<asp:Button ID="btnAdd" runat="server" Text="Add New Category"
OnClick="btnAdd_Click" />
</form>
</section>
</body>
</html>
```

## 注意

- Select 语句检索 Categories 表中的所有行。
- Delete 和 Update 语句中的 Where 子句用于实现乐观并发。
- 文本框用于为新行输入数据。
- 必填字段验证器确保用户为新行的每个列输入数据。

## 代码隐藏文件

虽然不编写任何 C# 代码就能创建健壮的数据库应用程序固然很好，但你仍需编写代码将数据插入 GridView 控件，并捕获和处理可能出现的任何数据库或并发错误。图 14-14 显示了类别维护应用程序的这段代码。

如你所见，此代码隐藏文件仅包含三个方法。第一个方法 btnAdd_Click 将三个插入参数的值设置为用户输入的值。然后，它调用数据源控件的 Insert 方法。如果抛出异常，将显示适当的错误消息。

第二个方法 GridView1_RowUpdated 在行更新后被调用。此方法检查 e 参数的 Exception 属性，以确定是否抛出了异常。如果是，将显示错误消息，将 ExceptionHandled 属性设置为 True 以抑制异常，并将 KeepInEditMode 属性设置为 True 以使 GridView 控件保持在编辑模式。如果未发生异常，则检查 e 参数的 AffectedRows 属性。如果为零，则表示发生了并发错误，并将显示适当的消息。

第三个方法 GridView1_RowDeleted 在行删除后被调用。与行更新后调用的方法类似，此方法检查是否抛出了异常或是否发生了并发错误。唯一的区别是，此方法不将 KeepInEditMode 属性设置为 True，因为单击删除按钮时控件不处于编辑模式。

## Default.aspx.cs 文件

```
public partial class _Default : System.Web.UI.Page
{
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
            lblError.Text = "A database error has occurred.<br /><br />" +
                "Message: " + ex.Message;
        }
    }

    protected void GridView1_RowUpdated(object sender,
        GridViewUpdatedEventArgs e)
    {
        if (e.Exception != null)
        {
            lblError.Text = "A database error has occurred.<br /><br />" +
                "Message: " + e.Exception.Message;
            e.ExceptionHandled = true;
            e.KeepInEditMode = true;
        }
        else if (e.AffectedRows == 0)
        {
            lblError.Text = "Another user may have updated that category." +
                "<br />Please try again.";
        }
    }

    protected void GridView1_RowDeleted(object sender,
        GridViewDeletedEventArgs e)
    {
        if (e.Exception != null)
        {
            lblError.Text = "A database error has occurred.<br /><br />" +
                "Message: " + e.Exception.Message;
            e.ExceptionHandled = true;
        }
        else if (e.AffectedRows == 0)
        {
            lblError.Text = "Another user may have updated that category." +
                "<br />Please try again.";
        }
    }
}
```

图 14-14 类别维护应用程序的代码隐藏文件

## 如何使用模板字段

虽然使用绑定字段是向 GridView 控件中包含绑定数据的便捷方式，但最灵活的方式是使用模板字段。模板字段只是提供一个或多个用于呈现列的模板的字段。你可以在这些模板中包含任何所需内容，包括标签或文本框、数据绑定表达式和验证控件。事实上，为可编辑的 GridView 控件包含验证控件是使用模板字段的主要原因之一。

## 如何创建模板字段

图 14-15 演示了如何创建模板字段。最简单的方法是先创建常规绑定字段，然后将其转换为模板字段。这会将 BoundField 元素更改为 TemplateField 元素，更重要的是，生成包含带有适当绑定表达式的标签和文本框的 ItemTemplate 和 EditItemTemplate 元素。特别是，每个 EditItemTemplate 元素都包含一个使用 Bind 方法实现双向绑定的文本框（有关此方法的更多信息，请参见图 13-15）。

将绑定字段转换为模板后，你可以编辑模板以添加任何想要包含的其他元素，例如验证控件。在此图的代码示例中，你可以看到我向 ShortName 列的 EditItem 模板添加了一个 RequiredFieldValidator 控件。这样，用户必须向 txtGridShortName 文本框输入数据。我还将为 Item 和 EditItem 模板生成的标签和文本框的名称从默认值（Label1 和 TextBox1）更改为 lblGridShortName 和 txtGridShortName。

你也可以从设计视图编辑模板。为此，你使用与处理 DataList 控件的模板相同的基本技术。主要区别在于 GridView 控件中的每个绑定列都有自己的模板。例如，在此图中，你可以看到 ShortName 列的 EditItem 模板。

虽然默认情况下列的 EditItem 模板中包含一个文本框，但你应该知道也可以使用其他类型的控件。例如，可以使用复选框处理布尔列，可以使用 Calendar 控件处理日期列。你还可以使用下拉列表，让用户从列表中选择值。为此，必须创建一个单独的数据源来检索列表的数据。然后，可以通过设置 DataTextField 和 DataValueField 属性（如上一章所示）将下拉列表绑定到此数据源，并可以通过使用上一章中看到的 DataBindings 对话框设置其 SelectedValue 属性，将下拉列表绑定到 GridView 数据源中的列。


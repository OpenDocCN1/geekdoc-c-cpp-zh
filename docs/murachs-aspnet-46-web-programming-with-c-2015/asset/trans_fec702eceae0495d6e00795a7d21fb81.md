

## 使用服务器控件的结账页面

现在，为了向你展示服务器控件如何在网页中使用，本章最后将展示购物车应用程序的结账页面。

### 用户界面

图 6-14 显示了该应用程序结账页面的用户界面。它以由 HTML label 元素标识的文本框和下拉列表开始。然后，在最后一个文本框之后，此表单使用复选框列表和单选按钮列表。其后是两个 Button 控件和一个 LinkButton 控件。

此页面的大部分样式和布局使用 Bootstrap 完成。然而，复选框和单选按钮列表的一些布局是由 ASP.NET 为这些控件生成的表格完成的。具体来说，为复选框和单选按钮生成的 input 和 label 元素存储在表格的单元格中。

在此图中，你可以看到一些消息，这些消息显示是因为用户没有输入值或从列表中选择值。事实上，此页面上的所有文本框和下拉列表都有必填字段验证器。不过，它们在下一图的 aspx 代码中未显示，因为本章的重点是服务器控件。不过，在下一章中，你将详细了解验证控件。

### 使用标准服务器控件的结账页面

![](img/5cb033197cf93d63092d2de16fc45438_252_0.png)

### 描述

- HTML label 元素用于标识此页面上的所有服务器控件。按钮之前的最后两个控件是复选框列表和单选按钮列表。
- 页面的布局和样式使用你在第 3 章中学过的 Bootstrap 类完成。
- 所有文本框和下拉列表都有必填字段验证器，但它们在下一图的 aspx 代码中未显示。

### aspx 代码

图 6-15 展示了结账页面 form 元素的 aspx 代码。在这里，你可以看到一些 label 元素和服务器控件的使用。不过，为了简洁，其他 label 和文本框的代码已被省略。此外，必填字段验证器的代码未显示。

在此清单的第 1 页中，你可以看到如何设置 form 元素的属性。因为 DefaultFocus 属性设置为表单上的第一个文本框，用户将能够使用 Tab 键从第一个文本框移动到后续文本框。因为 DefaultButton 属性设置为 Check Out 按钮，用户将能够按 Enter 键将表单提交到服务器。

然后，请注意，联系信息部分中电子邮件文本框的 TextMode 属性设置为 Email。它们决定为文本框呈现的 input 元素的 HTML5 type 属性。同样，电话号码文本框的 TextMode 属性设置为 Phone，尽管该控件未包含在此 aspx 代码中。这两个属性都指示预期的数据类型，一些移动设备的浏览器将显示适合这些条目的键盘。

值得特别注意的是，账单地址部分中州下拉列表使用 SQL 数据源为每个州向列表添加列表项。每个项显示的文本是州名，每个项的值是州代码。在下拉列表中编码的 ListItem 对象将列表中第一个项的 Text 和 Value 字段设置为空字符串。然后，如果用户没有从列表中选择项，必填字段验证器将被激活，因此表单不会提交到服务器。

最后，请注意，邮政编码文本框的 MaxLength 属性设置为 5。这样，该文本框中最多只能输入五个字符。

### 结账页面表单的 aspx 代码

```html
<form id="form1" runat="server" class="form-horizontal"
    DefaultFocus="txtEmail1" DefaultButton="btnCheckOut">
<h1>Check Out Page</h1>
<h3>Contact Information</h3>
<div class="form-group">
    <label class="control-label col-sm-3">Email Address:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtEmail1" runat="server" CssClass="form-control"
            TextMode="Email"></asp:TextBox>
    </div>
    <div class="col-sm-4"><%-- required field validator --%></div>
</div>
<div class="form-group">
    <label class="control-label col-sm-3">Email Re-entry:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtEmail2" runat="server" CssClass="form-control"
            TextMode="Email"></asp:TextBox>
    </div>
    <div class="col-sm-4"><%-- required field validator --%></div>
</div>
<%-- divs, labels, and text boxes for first name, last name, and phone --%>
<h3>Billing Address</h3>
<%-- divs, labels, and text boxes for address and city --%>
<div class="form-group">
    <label class="control-label col-sm-3">State:</label>
    <div class="col-sm-5">
        <asp:DropDownList ID="ddlState" runat="server"
            AppendDataBoundItems="True" DataSourceID="SqlDataSource1"
            DataTextField="StateName" DataValueField="StateCode"
            CssClass="form-control">
            <asp:ListItem Text="" Value="" Selected="True"></asp:ListItem>
        </asp:DropDownList>
        <asp:SqlDataSource ID="SqlDataSource1" runat="server"
            ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
            SelectCommand="SELECT [StateCode], [StateName] FROM [States]
            ORDER BY [StateCode]">
        </asp:SqlDataSource>
    </div>
    <div class="col-sm-4"><%-- required field validator --%></div>
</div>
<div class="form-group">
    <label class="control-label col-sm-3">Zip code:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtZip" runat="server" CssClass="form-control"
            MaxLength="5"></asp:TextBox>
    </div>
    <div class="col-sm-4"><%-- required field validator --%></div>
</div>
```

图 6-15 第 2 页中的可选数据部分包含 CheckBoxList 控件和 RadioButtonList 控件。复选框列表的 RepeatColumns 属性设置为 2，你可以在图 6-14 中看到其呈现方式。同样，单选按钮列表的 RepeatDirection 属性设置为 Horizontal，你也可以在前一图中看到其呈现方式。

此部分之后是两个 Button 控件和一个 LinkButton 控件。Check Out 按钮和 Cancel 按钮都有 OnClick 属性，指示页面回发时执行代码隐藏文件中的哪个方法。相比之下，Continue Shopping 链接按钮具有 PostBackUrl 属性，而不是 OnClick 属性。因此，单击此按钮时，页面会发布到该属性中的 URL，而不是发布到自身。

最后，Cancel 和 Continue Shopping 按钮的 CausesValidation 属性设置为 False。这意味着单击这些按钮时，不会执行页面上验证控件指定的验证。相比之下，Check Out 按钮未设置 CausesValidation 属性。由于该属性的默认值为 True，这意味着单击 Check Out 按钮时会执行验证。

### 结账页面表单的 aspx 代码

```html
<h3>Optional Data</h3>
<div class="form-group">
    <div class="col-sm-12">
        <label>Please let me know about:</label>
        <asp:CheckBoxList ID="cblAboutList" runat="server"
            RepeatColumns="2">
            <asp:ListItem Value="New" Selected="True">New products
            </asp:ListItem>
            <asp:ListItem Value="Special">Special offers</asp:ListItem>
            <asp:ListItem Value="Revisions">New editions</asp:ListItem>
            <asp:ListItem Value="Local">Local events</asp:ListItem>
        </asp:CheckBoxList>
    </div>
</div>
<div class="form-group">
    <div class="col-sm-12">
        <label>Please contact me via:</label>
        <asp:RadioButtonList id="rblContactVia" runat="server"
            RepeatDirection="Horizontal">
            <asp:ListItem selected="true">Twitter</asp:ListItem>
            <asp:ListItem>Facebook</asp:ListItem>
            <asp:ListItem value="text">Text message</asp:ListItem>
            <asp:ListItem>Email</asp:ListItem>
        </asp:RadioButtonList>
    </div>
</div>
<div class="form-group">
    <div class="col-sm-12">
        <asp:Button ID="btnCheckOut" runat="server" Text="Check Out"
            CssClass="btn" OnClick="btnCheckOut_Click" />
        <asp:Button ID="btnCancel" runat="server" Text="Cancel Order"
            CssClass="btn" CausesValidation="False"
            OnClick="btnCancel_Click" />
        <asp:LinkButton ID="lbtnContinueShopping" runat="server"
            CssClass="btn" PostBackUrl="~/Order.aspx"
            CausesValidation="False">Continue Shopping</asp:LinkButton>
    </div>
</div>
</form>
```


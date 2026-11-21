

## 产品维护应用程序

以下主题介绍了一个应用程序，该应用程序在母版/详细信息页面中使用 GridView 和 DetailsView 控件来维护 Halloween 数据库中的 Products 表。

## 应用程序的操作

图 15-9 显示了产品维护应用程序的操作。该应用程序使用 GridView 控件在页面左侧列出产品记录。该控件使用分页功能，允许用户浏览整个 Products 表。

当用户单击产品的 Select 按钮时，该产品的详细信息将显示在页面右侧的 DetailsView 控件中。然后，用户可以使用 Edit 或 Delete 按钮编辑或删除所选产品。用户也可以单击 New 按钮插入新产品。

## aspx 文件

图 15-10 显示了产品维护应用程序的 Default.aspx 文件。在第 1 部分中，您可以看到显示产品的 GridView 控件以及该控件的数据源。请注意，GridView 控件的 SelectedIndex 属性设置为 0。这样，当页面首次显示时，第一个产品的信息将显示在 DetailsView 控件中。

列表的第 2 部分和第 3 部分显示了 DetailsView 控件。在此，DetailsView 元素包含控制控件整体外观的属性。我通过向 DetailsView 控件应用方案，然后编辑属性以更改颜色，生成了其中的大部分属性。您还可以看到，该方案向控件添加了 RowStyle、EditRowStyle 和 FooterStyle 元素。由于未包含 InsertRowStyle 元素，此样式将默认为 EditRowStyle。

为了使用户更轻松地处理 DetailsView 控件中的数据，所有绑定字段均已转换为模板字段。然后，修改了这些字段的 EditItem 和 InsertItem 模板，以便字段按图 15-8 中第二个 DetailsView 控件所示的方式显示。此外，除了类别 ID 和图像文件字段外，每个字段都添加了必填字段验证器，并且为单价和库存字段添加了比较验证器。最后，添加了一个提供 Edit、Delete 和 New 按钮的命令字段。

## 产品维护应用程序

![](img/5851b0288f4f8850a77a096ee3768af3_520_0.png)

## 描述

- 产品维护应用程序使用 GridView 控件和 DetailsView 控件，让用户更新 Products 表中的数据。
- 要选择产品，用户在 GridView 控件中找到产品并单击 Select 按钮。这将在 DetailsView 控件中显示产品的详细信息。然后，用户可以单击 Edit 按钮更改产品数据，或单击 Delete 按钮删除产品。
- 要向数据库添加新产品，用户单击 DetailsView 控件中的 New 按钮。然后，用户可以输入新产品的数据并单击 Insert 按钮。

## Default.aspx 文件

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title>Chapter 15: Product Maintenance</title>
    <link href="Main.css" rel="stylesheet" type="text/css" />
</head>
<body>
    <header>
        <img src="Images/banner.jpg" alt="Halloween Store" />
    </header>
    <section>
        <form id="form1" runat="server">
            <div id="GridView">
                <asp:GridView ID="GridView1" runat="server" AllowPaging="True"
                    AutoGenerateColumns="False" DataSourceID="SqlDataSource1"
                    AutoGenerateColumns="False" SelectedIndex="0"
                    CellPadding="4" GridLines="None" ForeColor="Black" Width="320px">
                    <Columns>
                        <asp:BoundField DataField="ProductID" HeaderText="ID"
                            ReadOnly="True"/>
                        <HeaderStyle HorizontalAlign="Left" />
                        <ItemStyle Width="75px" />
                        <asp:BoundField DataField="Name" HeaderText="Name">
                            <HeaderStyle HorizontalAlign="Left"/>
                            <ItemStyle Width="150px" />
                        </asp:BoundField>
                        <asp:BoundField DataField="CategoryID" HeaderText="Category">
                            <HeaderStyle HorizontalAlign="Left"/>
                            <ItemStyle Width="95px" />
                        </asp:BoundField>
                        <asp:CommandField ButtonType="Button" ShowSelectButton="True" />
                    </Columns>
                    <HeaderStyle BackColor="#1C5E55" Font-Bold="True" ForeColor="White" />
                    <RowStyle BackColor="White" ForeColor="Black" />
                    <AlternatingRowStyle BackColor="#E3EAEB" ForeColor="Black" />
                    <SelectedRowStyle BackColor="#F4D111" ForeColor="White" />
                    <PagerStyle BackColor="#1C5E55" ForeColor="White" />
                </asp:GridView>
            </div>
            <asp:SqlDataSource ID="SqlDataSource1" runat="server"
                ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
                SelectCommand="SELECT [ProductID], [Name], [CategoryID]
                FROM [Products] ORDER BY [ProductID]">
            </asp:SqlDataSource>
        </div>
    </section>
</body>
</html>
```

```
<div id="detailsView">
    <asp:DetailsView ID="DetailsView1" runat="server"
        DataKeyNames="ProductID"
        Height="50px" Width="350px" AutoGenerateRows="False"
        BackColor="White" BorderColor="White" BorderStyle="Ridge"
        BorderWidth="2px" CellPadding="3" CellSpacing="1"
        GridLines="None"
        OnItemCommand="DetailsView1_ItemCommand"
        OnItemDeleted="DetailsView1_ItemDeleted"
        OnItemInserting="DetailsView1_ItemInserting"
        OnItemUpdated="DetailsView1_ItemUpdated">
        <Fields>
            <asp:TemplateField HeaderText="Product ID:">
                <ItemTemplate>
                    <asp:Label ID="Label1" runat="server"
                        Text='<%# Bind("ProductID") %>'></asp:Label>
                </ItemTemplate>
                <EditItemTemplate>
                    <asp:Label ID="Label1" runat="server"
                        Text='<%# Bind("ProductID") %>'></asp:Label>
                </EditItemTemplate>
                <InsertItemTemplate>
                    <asp:TextBox ID="txtID" runat="server"
                        Text='<%# Bind("ProductID") %>' Width="100px"
                        MaxLength="10">
                    </asp:TextBox>
                    <asp:RequiredFieldValidator
                        ID="RequiredFieldValidator1" runat="server"
                        ControlToValidate="txtID"
                        ErrorMessage="Product ID is a required field.">
                    </asp:RequiredFieldValidator>
                </InsertItemTemplate>
                <HeaderStyle HorizontalAlign="Left" Width="130px" />
                <ItemStyle Width="220px" />
            </asp:TemplateField>
            .
            <asp:TemplateField HeaderText="Category:">
                <ItemTemplate>
                    <asp:Label ID="Label3" runat="server"
                        Text='<%# Bind("CategoryID") %>'></asp:Label>
                </ItemTemplate>
                <EditItemTemplate>
                    <asp:DropDownList ID="ddlCategory" runat="server"
                        DataSourceID="SqlDataSource3"
                        DataTextField="LongName" DataValueField="CategoryID"
                        SelectedValue='<%# Bind("CategoryID") %>' Width="130px">
                    </asp:DropDownList>
                </EditItemTemplate>
                <InsertItemTemplate>
                    <asp:DropDownList ID="ddlCategory" runat="server"
                        DataSourceID="SqlDataSource3"
                        DataTextField="LongName" DataValueField="CategoryID"
                        SelectedValue='<%# Bind("CategoryID") %>' Width="130px">
                    </asp:DropDownList>
                </InsertItemTemplate>
                <HeaderStyle HorizontalAlign="Left" Width="130px" />
                <ItemStyle Width="220px" />
            </asp:TemplateField>
            .
```


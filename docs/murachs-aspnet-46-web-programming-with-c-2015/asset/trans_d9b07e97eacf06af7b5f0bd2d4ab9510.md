

## 类别维护应用程序

![](img/5cb033197cf93d63092d2de16fc45438_642_0.png)

## CategoryDB 类的方法

| 方法类型 | 签名 |
| :--- | :--- |
| 查询 | `public static List<Category> GetCategories()` |
| 更新 | `public static int UpdateCategory( Category original_category, Category category)` |
| 删除 | `public static int DeleteCategory(Category category)` |
| 插入 | `public static int InsertCategory(Category category)` |

## 描述

- 此版本的类别维护应用程序使用 GridView 控件来更新和删除行，并使用 DetailsView 控件来插入行。这些控件绑定到一个 ObjectDataSource 控件，该控件访问 Halloween 数据库的 Categories 表。
- 名为 CategoryDB 的数据访问类提供了查询、插入、更新和删除方法。

## Default.aspx 文件

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
Inherits="Ch17CategoryMaintenance.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Ch17: Category Maintenance</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link href="Content/bootstrap.min.css" rel="stylesheet" />
    <link href="Content/site.css" rel="stylesheet" />
    <script src="Scripts/jquery-1.9.1.min.js"></script>
    <script src="Scripts/bootstrap.min.js"></script>
</head>
<body>
    <div class="container">
        <header class="jumbotron"><%-- image set in site.css --%></header>
        <main>
            <form id="form1" runat="server" class="form-horizontal">

                <div class="row">
                    <div class="col-xs-12 table-responsive">
                        <h1>Category Maintenance</h1>
                        <asp:GridView ID="GridView1" runat="server"
                            AutoGenerateColumns="False" DataKeyNames="CategoryID"
                            DataSourceID="ObjectDataSource1"
                            OnPreRender="GridView1_PreRender"
                            OnRowDeleted="GridView1_RowDeleted"
                            OnRowUpdated="GridView1_RowUpdated"
                            CssClass="table table-bordered table-condensed">
                            <Columns>
                                <asp:BoundField DataField="CategoryID" HeaderText="ID"
                                    ReadOnly="True">
                                    <ItemStyle CssClass="col-xs-1" />
                                </asp:BoundField>
                                <asp:BoundField DataField="ShortName"
                                    HeaderText="Short Name" SortExpression="ShortName">
                                    <ItemStyle CssClass="col-xs-3" />
                                </asp:BoundField>
                                <asp:BoundField DataField="LongName"
                                    HeaderText="Long Name" SortExpression="LongName">
                                    <ItemStyle CssClass="col-xs-5" />
                                </asp:BoundField>
                                <asp:CommandField ButtonType="Link"
                                    CausesValidation="false" ShowEditButton="true">
                                    <ItemStyle CssClass="col-xs-1 text-danger" />
                                </asp:CommandField>
                                <asp:CommandField ButtonType="Link"
                                    CausesValidation="false" ShowDeleteButton="true">
                                    <ItemStyle CssClass="col-xs-1" />
                                </asp:CommandField>
                            </Columns>
                            <AlternatingRowStyle CssClass="altRow" />
                            <EditRowStyle CssClass="warning" />
                        </asp:GridView>
                    </div>
                </div>

                <asp:ObjectDataSource runat="server" ID="ObjectDataSource1"
                    DataObjectTypeName="Category"
                    DeleteMethod="DeleteCategory"
                    InsertMethod="InsertCategory"
                    OldValuesParameterFormatString="original_{0}"
                    SelectMethod="GetCategories" TypeName="CategoryDB"
                    UpdateMethod="UpdateCategory"
                    ConflictDetection="CompareAllValues"
                    OnDeleted="ObjectDataSource1_GetAffectedRows"
                    OnUpdated="ObjectDataSource1_GetAffectedRows">
                    <UpdateParameters>
                        <asp:Parameter Name="original_Category"
                            Type="Object" /></asp:Parameter>
                        <asp:Parameter Name="category"
                            Type="Object" /></asp:Parameter>
                    </UpdateParameters>
                </asp:ObjectDataSource>
            </div>
        </div>
        <div class="row">
            <div class="col-xs-6">
                <p>To create a new category, enter the category information
                and click Insert</p>
                <p><asp:Label ID="lblError" runat="server"
                    EnableViewState="false"
                    CssClass="text-danger"></asp:Label></p>
            </div>
            <asp:DetailsView ID="DetailsView1" runat="server"
                AutoGenerateRows="false" DataSourceID="ObjectDataSource1"
                DefaultMode="Insert"
                OnItemInserted="DetailsView1_ItemInserted"
                CssClass="table table-bordered table-condensed">
                <Fields>
                    <asp:BoundField DataField="CategoryID"
                        HeaderText="Category ID:"></asp:BoundField>
                    <asp:BoundField DataField="ShortName"
                        HeaderText="Short Name:"></asp:BoundField>
                    <asp:BoundField DataField="LongName"
                        HeaderText="Long Name:"></asp:BoundField>
                    <asp:CommandField ButtonType="Link"
                        ShowInsertButton="true" />
                </Fields>
                <RowStyle CssClass="rowStyle" />
                <CommandRowStyle CssClass="commandRowStyle" />
            </asp:DetailsView>
        </div>
    </div>
</form>
</main>
</div>
</body>
</html>
```

## 代码隐藏文件

图 17-14 显示了类别维护应用程序 Default.aspx 页面的代码隐藏文件。该文件包含处理可能引发的异常以及在调用对象数据源的更新、删除和插入方法时可能发生的并发错误的方法。

第一个方法在数据源更新或删除后执行。该方法使用 e 参数的 ReturnValue 属性从更新或删除方法中检索返回值，并将其分配给 e 参数的 AffectedRows 属性。这是必要的，因为 AffectedRows 属性不会像 SQL 数据源那样自动设置。当然，要使此功能正常工作，更新和删除方法必须返回受影响的行数。您将在图 17-15 中看到实现此功能的代码。

第二个方法在 GridView 控件中的某一行更新后执行，这发生在数据源更新之后。该方法检查 e 参数的 Exception 属性以确定是否抛出了异常。如果抛出了异常，则会显示错误消息，将 ExceptionHandled 属性设置为 True 以抑制异常，并将 KeepInEditMode 属性设置为 True 以使 GridView 控件保持在编辑模式。如果未发生异常，该方法将继续检查 e 参数的 AffectedRows 属性。该属性的值从对象数据源的 Updated 事件的 AffectedRows 属性传递过来。如果该属性的值为零，则该行未更新，很可能是由于添加到 SQL UPDATE 语句中的并发检查代码。结果，将显示适当的错误消息。

第三个方法类似，只不过它处理 GridView 控件的 RowDeleted 事件。与该控件的 RowUpdated 事件处理程序一样，RowDeleted 事件处理程序会检查异常和并发错误。

第四个方法在使用 DetailsView 控件插入行后执行。它检查是否发生了异常并相应地响应。请注意，此处不需要并发检查，因为插入操作不可能发生并发错误。

最后两个方法创建在发生错误时显示的错误消息。请注意，第一个方法检查当前 Exception 对象的 InnerException 属性。这是因为当数据库异常未被 CategoryDB 类捕获时会发生系统异常，因此必须使用 InnerException 属性来获取数据库异常。

顺便说一句，此代码仅说明了处理并发错误的一种方法。另一种方法是编写更新和删除方法，使其在发生并发错误时抛出异常。然后，RowUpdated 和 RowDeleted 事件处理程序可以测试 e.Exception 属性。

## Category 类

图 17-14 还介绍了 Category 业务类。与对象数据源使用的业务类一样，每个属性都定义了 get 和 set 访问器，并且默认会创建一个无参数构造函数。


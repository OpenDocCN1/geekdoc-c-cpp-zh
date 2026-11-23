

![](img/855329d412afe94041d9d66af91073f1_787_0.png)

图 21-21

你希望模仿之前所做的操作，因此在第二页中选择将从 Customers 表选取所有列的值，如图 21-22 所示。单击 Advanced 按钮并启用插入、更新和删除，如图 21-23 所示。单击 OK 按钮关闭 Advanced Options 对话框，然后单击 Finish 按钮关闭向导。

![](img/855329d412afe94041d9d66af91073f1_787_1.png)

图 21-22

![](img/855329d412afe94041d9d66af91073f1_787_2.png)

图 21-23

现在使用 GridView 控件上的智能标记绑定到 LinqDataSource 并启用分页、排序、编辑和删除，如图 21-24 所示。还使用智能标记为 GridView 控件自动设置格式。

请注意，除了数据源配置向导中存在一些细微差别之外，设计此页面的过程与用于 SqlDataSource 的过程相同。此外，运行页面时，您应该看到与之前相同的内容和行为。这种设计的一致性是数据源控件的一大优势。

查看 LinqDataSource 的标记，您可以看到它非常简单：

```xml
<asp:LinqDataSource ID="LinqDataSource1" runat="server" ContextTypeName="DataControls.NorthwindDataContext" EnableDelete="True" EnableInsert="True" EnableUpdate="True" EntityTypeName="" TableName="Customers"> </asp:LinqDataSource>
```

![](img/855329d412afe94041d9d66af91073f1_788_0.png)

图 21-24

代码片段来自 Step03-Linq.aspx

让我们通过添加按国家筛选客户的功能来对其进行扩展。在示例项目中，筛选器被添加到名为 Step04-LinqWithParameter.aspx 的新页面中。您可以继续使用之前创建的页面。

为 LinqDataSource 运行配置数据源向导。在第二页中，单击 Where 按钮并输入图 21-25 所示的选项，以基于来自查询字符串的参数添加筛选器。

![](img/855329d412afe94041d9d66af91073f1_788_1.png)

图 21-25

再次查看 LinqDataSource 的标记，您可以看到现在有一个表示筛选器的 Where 属性，以及一个 QueryStringParameter，它获取要筛选的国家名称：

```xml
<asp:LinqDataSource ID="LinqDataSource1" runat="server" ContextTypeName="DataControls.NorthwindDataContext" EnableDelete="True" EnableInsert="True" EnableUpdate="True" EntityTypeName="" TableName="Customers" Where="Country == @Country">
  <WhereParameters>
    <asp:QueryStringParameter DefaultValue="Canada" Name="Country" QueryStringField="Country" Type="String" />
  </WhereParameters>
</asp:LinqDataSource>
```

代码片段来自 Step04-LinqWithParameter.aspx

运行页面并在 URL 末尾添加 "?Country=Mexico" 以设置查询字符串参数。您应该会看到类似于图 21-26 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_789_0.png)

图 21-26

## 使用 ObjectDataSource 控件进行数据绑定

通过查询字符串传递国家效果良好，但如果您希望用户在下拉列表中选择国家，该怎么办？Northwind 数据库没有 Country 表，因此您需要使用查询来获取可能的值。具体来说，您需要从 Customers 表中查找不同的国家名称集合。

您可以轻松地向 NorthwindDataContext 添加一个方法来执行查询并返回国家名称。在解决方案资源管理器中右键单击 Northwind.dbml，选择“查看代码”，然后添加以下内容：

```vb
Public Function GetCountryNames() As String
    Dim query = From cust In Customers
                Select cust.Country
                Distinct
                Order By Country

    Return query.ToArray()
End Function
```

代码片段来自 Northwind.vb

有了此方法后，您现在可以添加一个 DropDown 控件，并使用 ObjectDataSource 将其绑定到该方法。ObjectDataSource 使您可以使用任何具有公开标准 CRUD 功能的方法的对象作为数据源。在 GridView 上方添加一个 DropDown 控件，并在页面底部添加一个 ObjectDataSource 控件。使用 ObjectDataSource 上的智能标记打开配置数据源向导。

在第一页中，选择 NorthwindDataContext 作为将提供数据的业务对象，如图 21-27 所示。

![](img/855329d412afe94041d9d66af91073f1_790_0.png)

图 21-27

在第二页中，您可以设置在尝试选择、插入、更新或删除时将调用的业务对象的方法。您不需要更新数据，因此只需选择一个选择方法。在“选择”选项卡上，选择 GetCountryNames 并单击 Finish 按钮完成向导（请参见图 21-28）。

![](img/855329d412afe94041d9d66af91073f1_790_1.png)

图 21-28

配置 DropDown 控件以绑定到 ObjectDataSource 时，在使用简单类型（即字符串、整数、日期）的数组时会变得有点棘手，因为选择数据源向导（可通过智能标记使用）假设您要绑定到选择方法返回的对象的属性，而不是对象本身。例如，如果运行向导以绑定到 GetCountryNames 返回的字符串数组，它将尝试显示每个字符串的长度（请参见图 21-29）

![](img/855329d412afe94041d9d66af91073f1_791_0.png)

图 21-29

在这种情况下，我们将更“老派”一点，使用属性窗口设置 DropDown 控件的属性，而不是在设计器中使用向导。设置数据绑定只需将 DataSourceID 属性设置为 ObjectDataSource1。您还需要将 AutoPostBack 属性设置为 true，以便在选择新国家名称时页面将重新绑定。最后，您希望更新 LinqDataSource 以使用来自 DropDown 控件的值，而不是通过查询字符串传递的值。为 LinqDataSource 控件打开配置数据源向导，并在第二页上单击 Where 按钮。在弹出的对话框中，删除现有表达式并使用图 21-30 所示的值添加一个新表达式。

![](img/855329d412afe94041d9d66af91073f1_791_1.png)

图 21-30

运行项目时，您应该只能看到下拉列表中所选国家的客户。页面应该类似于图 21-31 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_792_0.png)

图 21-31

## 摘要

本章涵盖了大量内容。它讨论了 ASP.NET 应用程序整体的许多方面，以及构建和部署这些应用程序时可用的选项。通过本章学到的技能，您应该能够构建和部署简单的应用程序，这些应用程序允许您显示和编辑来自数据库的数据。对许多人来说，这些技能足以解决分配给您的大部分任务。

然而，这并不意味着没有更多内容需要介绍。下一章将深入探讨使用 ASP.NET 和 WebForms 构建 Web 应用程序时可用的一些更高级功能。

## ASP.NET 高级功能

### 本章您将学到的内容

- 主页的目的和用法
- 快速轻松地为网站添加导航
- 使用成员身份和角色保护对网站的访问
- 为网站用户添加持久性配置文件
- 使用 ASP.NET 提供程序模型
- 使用 Microsoft Ajax 增加丰富性和交互性

ASP.NET 是一项令人兴奋的技术。它能够创建和交付通过简单浏览器（许多人相当熟悉的容器）访问的远程生成的应用程序（Web 应用程序）。基于 Web 的应用程序（在我们的情况中，即 ASP.NET 应用程序）的目的是通过 HTTP 向最终用户交付应用程序的单个实例。这意味着查看您应用程序的最终用户始终可以使用最新版本。因此，当今许多公司正在考虑使用 ASP.NET 不仅交付公司的网站，还要为员工、合作伙伴和客户交付一些最新的应用程序。

上一章介绍了 ASP.NET 的一些基础知识。本章继续这一探索，向您展示一些额外的令人兴奋的技术，包括主页、导航、个性化、AJAX 等。

### 主页

许多 Web 应用程序的构建方式是应用程序的每个页面都具有相似的外观和感觉；并且可能有常见的页面元素，例如标题、导航部分、广告、页脚等。大多数人更喜欢应用程序中的统一性，以便在各页面之间为最终用户提供一致的体验。

ASP.NET 2.0 引入了一种称为主页的功能，使您能够创建模板（或一组模板）来定义一组页面的常见元素。创建主页后，您


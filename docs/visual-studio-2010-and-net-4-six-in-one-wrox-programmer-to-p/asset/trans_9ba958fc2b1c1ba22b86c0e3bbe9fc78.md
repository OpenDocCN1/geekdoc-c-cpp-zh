

单击某行中的 GameCategory 链接，该实体的详细视图将显示“查看游戏”链接，以显示与该类别对应的所有游戏，如图 17-19 和图 17-20 所示。事实上，单击“查看游戏”链接后，网站将显示应用了 GameCategory 筛选器的列表，Games/List.aspx?GameCategoryId=1。

![](img/82380937858cf194794c233587bd3c1e_769_0.png)

图 17-19：选择游戏类别

![](img/82380937858cf194794c233587bd3c1e_769_1.png)

图 17-20：查看所选游戏类别中的所有游戏

- 4. 现在，单击某行中的“查看 PlayerScores”，该实体的详细视图将显示为此游戏注册的许多玩家的得分。Game 和 Player 列都将显示指向其对应详细视图的链接，如图 17-21 所示。这样一来，Dynamic Data 框架就能够为具有多种关系的表（例如 PlayerScores）创建网页。

![](img/82380937858cf194794c233587bd3c1e_769_2.png)

图 17-21：详细视图

- 5. 单击网页底部的“插入新项”按钮。Web 浏览器将显示一个带有数据输入字段的新页面。Game 和 Player 字段将由组合框表示，这些组合框允许你从相应表中的可用值进行选择。在此情况下，因为在显示特定游戏的已注册得分时单击了该按钮，因此 Game 字段将显示该游戏作为默认值。你可以为每个字段输入数据，然后单击“插入”按钮添加新记录，并使用组合框为外键选择值，如图 17-22 所示。

![](img/82380937858cf194794c233587bd3c1e_770_0.png)

图 17-22：使用组合框

> 按照几个步骤，你可以创建一个 Dynamic Data 网站，该网站能够导航具有多种复杂一对多关系的表中的记录，并包含用于 CRUD 操作的按钮。默认模板使用组合框来允许用户从相关表中选择数据，并提供非常简单的导航方案。

## 在同一页面上执行复杂的 CRUD 操作

你也可以按照之前描述的步骤切换到组合页面模式。在此情况下，内联编辑功能还将在网格中为 Game 和 Player 字段显示组合框，如图 17-23 所示。

![](img/82380937858cf194794c233587bd3c1e_771_0.png)

图 17-23：表中字段的组合框

## 为满足业务需求而修改实现

到目前为止，你一直在使用 Dynamic Data 框架及其关联模板提供的默认行为。在实际场景中，你通常必须修改实现以满足业务需求。因此，让我们深入了解 Dynamic Data 的结构，以理解使生成此类 Web 应用程序成为可能的不同组件。

## 了解 Dynamic Data 的结构

图 17-24 显示了组成生成的 Dynamic Data 网站的所有文件夹和文件。表 17-3 描述了根级别的文件，表 17-4 描述了 DynamicData 文件夹内的子文件夹。

表 17-3：ASP.NET Dynamic Data 网站中的根级别文件

| 文件 | 说明 |
| :--- | :--- |
| Default.aspx | 此 ASP.NET 页面显示关联元模型中注册的表和视图。如前所述，每个表或视图均呈现为 HyperLink 控件，当用户单击它时，所选表将列出其内容。 |
| Global.asax | 此项注册 MetaModel 类（System.Web.DynamicData.MetaModel）的一个实例，该类表示一个或多个数据库，并如前所述将路由添加到 RouteCollection 对象。 |
| Site.css | 这是所有 Dynamic Data 页面模板和控件使用的层叠样式表（CSS）。 |
| Site.master | 这是网站的母版页。Default.aspx 和所有 Dynamic Data 页面模板都使用此母版页。 |
| Web.config | 这是网站的基于 XML 的配置文件。 |

表 17-4：ASP.NET Dynamic Data 网站中 DynamicData 文件夹内的文件夹

| 文件夹 | 说明 |
| :--- | :--- |
| Content | 此文件夹包含 Images 子文件夹和 GridViewPager 控件。Images 子文件夹包含用作页面控件中图标的所有 GIF 图像，该页面控件负责允许用户在多个页面之间切换。 |
| CustomPages | 此文件夹默认为空。它允许为特定表定义自定义页面模板，以覆盖 PageTemplates 文件夹中找到的默认页面模板。 |
| EntityTemplates | 此文件夹包含实体模板，这些模板负责创建用于查看、编辑和插入数据的 UI。 |
| FieldTemplates | 此文件夹包含用户控件，这些控件用于为每种不同字段类型创建查看和编辑数据的 UI。 |
| Filters | 此文件夹包含用户控件，这些控件用于创建用于筛选正在显示的数据行的 UI。如前所述，有三个筛选器模板。 |
| PageTemplates | 此文件夹包含页面模板，这些模板为 Dynamic Data 支持的所有操作创建 UI。此文件夹包含你在不同示例中使用的页面模板：Details.aspx、Edit.aspx、Insert.aspx、List.aspx 和 ListDetails.aspx。如前所述，Global.asax 文件中定义的 URL 路由定义了每个操作应调用哪个页面。 |

System.Web.DynamicData 命名空间和程序集包含为 Dynamic Data 框架提供核心功能、可扩展性功能和自定义功能的类。为此命名空间注册了标记前缀 asp:。例如，以下行使用 asp:DynamicDataManager 定义 System.Web.DynamicData.DynamicDataManager：

```
<asp:DynamicDataManager ID="DynamicDataManager1" runat="server"
    AutoLoadForeignKeys="true">
    <DataControls>
        <asp:DataControlReference ControlID="FormView1" />
        <asp:DataControlReference ControlID="GridView1" />
    </DataControls>
</asp:DynamicDataManager>
```

为了能够使用 Dynamic Data 框架，DetailsView 和 GridView 控件都已扩展，以使用模板而不是硬编码规则来显示字段。FormView 和 ListView 控件也通过在其模板中使用 DynamicControl 对象（System.Web.DynamicData.DynamicControl）并指定要在行中显示哪个字段，来实现类似的行为。Dynamic Data 框架会根据指定的模板为所有这些控件构建 UI。

默认验证会考虑在数据模型中读取的元数据（包括 char 样式列的字符数及其限制以及 null 接受度）。

## 自定义外观和感觉

Site.css 文件包含 Dynamic Data 页面模板和控件所使用样式的定义。因此，你可以使用它来更改涉及样式的页面和控件的外观和感觉。

例如，网格中所选行（用于组合页面模式）的默认样式如下：

```
.DSSelected
{
    background-color: #fdfb8;
}
```

以下新版本应用带有双线样式的黑色边框颜色，并使用粗体字体来强调所选行：

```
.DSSelected
{
    background-color: #fdfb8;
    border-color: Black;
    border-style: double;
    font-weight: bold;
}
```

图 17-25 显示了此更改的结果。

![](img/82380937858cf194794c233587bd3c1e_773_0.png)

图 17-24：网站的文件夹和文件

![](img/82380937858cf194794c233587bd3c1e_774_0.png)

图 17-25：更改默认样式

你还可以检查模板中特定控件使用的 CssClass。例如，以下代码对应 DynamicData\Filters 文件夹中的 ForeignKey.ascx 筛选器模板。它使用 DDFilter CSS 类。

```
<%@ Control Language="C#" CodeFile="ForeignKey.ascx.cs"
    Inherits="ForeignKeyField" %>
<asp:DropDownList runat="server" ID="DropDownList1" AutoPostBack="True"
    CssClass="DDFilter"
    OnSelectedIndexChanged="DropDownList1_SelectedIndexChanged"
    <asp:ListItem Text="All" Value="" />
</asp:DropDownList>
```

此类的默认定义如下：

```
.DDFilter
{
    font: .95em Tahoma, Arial, Sans-serif;
    color:#666;
}
```

以下是为 Site.css 文件中定义上述类的代码的新版本，它应用水青色背景颜色，并使用粗体字体来强调组合框：

```
.DDFilter
{
    font: .95em Tahoma, Arial, Sans-serif;
    color:#666;
    font-weight: bold;
    background-color: Aqua;
}
```

> 你可以检查模板中不同控件使用的 CssClass，并进行必要的更改，以将网站的外观和感觉调整为符合你的需求。


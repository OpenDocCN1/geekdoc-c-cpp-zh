

![](img/82380937858cf194794c233587bd3c1e_758_0.png)

### FIGURE 17-6: 可用表列表

- 2. 现在，单击“我的表格”（My tables）下列出的所需表格的超链接（Game 表对应 Games）。Web 浏览器将显示一个页面（http://localhost:2952/RetroGamesWeb/Games/List.aspx），其中包含所选表格的数据。它将在左侧提供按钮，每条记录有三个操作——编辑、删除和详细信息。此外，页面底部将出现一个“插入新项”按钮，如图 17-7 所示。

![](img/82380937858cf194794c233587bd3c1e_758_1.png)

### FIGURE 17-7: 表格选项和“插入新项”按钮

- 3. 单击其中一条记录的“详细信息”按钮，Web 浏览器将显示一个新页面（http://localhost:2952/RetroGamesWeb/Games/Details.aspx?GameId=1），以详细视图显示表格的相应条目，并在底部提供“编辑”和“删除”操作，如图 17-8 所示。

您可以通过单击页面底部的“显示所有项目”（链接到 http://localhost:2952/RetroGamesWeb/Games/List.aspx）返回所选表数据的先前网格视图。

如果表中的记录太多无法在单页上显示，显示表数据的页面将自动将网格拆分为多个页面，并提供页码以供导航，如图 17-9 所示。

![](img/82380937858cf194794c233587bd3c1e_759_0.png)

### FIGURE 17-8: 详细信息视图

![](img/82380937858cf194794c233587bd3c1e_759_1.png)

### FIGURE 17-9: 页导航工具

您也可以通过单击所需字段名的列标题来对网格中的数据进行排序。这是通过调用显示表数据的 GridView 控件的 JavaScript 回发来实现的。如果单击 Name 列标题，将执行以下 JavaScript 代码：

```
javascript:__doPostBack('ctl100$ContentPlaceHolder1$GridView1','SortName')
```

> 按照几个步骤，您可以创建一个 Dynamic Data 网站，该网站能够导航现有表中的记录并提供 CRUD 操作按钮。这种快速 Web 应用程序在开发环境中也很有用，当需要查询和填充数据库中的表时。

## 创建简单的 CRUD 应用程序

返回 Game 表（Games 链接）的详细列表视图，并单击 Web 页面底部的“插入新项”按钮。Web 浏览器将显示一个新页面（http://localhost:2952/RetroGamesWeb1/Games/Insert.aspx），其中包含数据输入字段。您可以为每个字段输入数据并单击“插入”按钮以添加新记录，如图 17-10 所示。

![](img/82380937858cf194794c233587bd3c1e_760_0.png)

### FIGURE 17-10: 带有添加数据字段的页面

一旦您插入新记录或取消添加，Web 浏览器将返回表的详细列表视图。

“插入”按钮通过调用显示新记录字段名和编辑控件的 FormView 控件的 JavaScript 回发来工作。例如，在上述情况下，将执行以下 JavaScript 代码：

```
javascript:WebForm_DoPostBackWithOptions(new WebForm_PostBackOptions(
"ctl00$ContentPlaceHolder1$FormView1$ctl102",
"", true, "", "", false, true))
```

现在，单击其中一条记录左侧的“编辑”按钮。Web 浏览器将显示一个新页面（http://localhost:2952/RetroGamesWeb1/Games/Edit.aspx?GameId=1），其中包含数据编辑字段。您可以编辑每个字段的数据并单击“更新”按钮以将更改提交到数据库表，如图 17-11 所示。

![](img/82380937858cf194794c233587bd3c1e_760_1.png)

### FIGURE 17-11: 带有编辑数据字段的页面

一旦您更新记录或取消编辑，Web 浏览器将返回表的详细列表视图。请记住，您也可以在显示记录详细信息时单击“编辑”来访问记录编辑页面。

“更新”按钮也通过调用显示正在编辑的记录的字段名和编辑控件的 FormView 控件的 JavaScript 回发来工作。

现在，单击其中一条记录左侧的“删除”按钮。Web 浏览器将显示一个对话框，要求确认以便继续删除。如果单击“确定”，记录将从表中删除，Web 浏览器将返回表的详细列表视图。“删除”按钮也通过调用 JavaScript 回发来工作。

## 了解默认 URL

表 17-1 显示了 Game 表中每个 CRUD 操作的相对 URL，在此示例中将 http://localhost:2952/RetroGamesWeb1 视为网站主位置。

### TABLE 17-1: Game 表不同操作的默认相对 URL

| 操作 | 相对 URL |
| :--- | :--- |
| 创建（插入新记录） | Games/Insert.aspx |
| 更新（编辑现有记录） | Games/Edit.aspx?GameId=GameIdToEdit |
| 查看详细信息 | Games/Details.aspx?GameId=GameIdToView |
| 列表（显示表中的所有记录） | Games/List.aspx |

如表 17-1 所示，URL 由实体名称（Game 表的 Games）组成，后跟操作名称。如果操作需要记录，它会将主键作为参数添加以标识记录，并使用主键字段的名称命名参数（例如，GameId）。

因此，如果您使用相同的模板添加 Manufacturer 表，您将能够通过在 Web 浏览器中输入以下 URL 来编辑 ManufacturerId = 50 的制造商数据：

```
http://localhost:2952/RetroGamesWeb1/Manufacturers/Edit.aspx?ManufacturerId=50
```

您还可以通过在 Web 浏览器中输入以下 URL 来列出此新表的所有记录：

```
http://localhost:2952/RetroGamesWeb1/Manufacturers/List.aspx
```

> 如您所见，Dynamic Data 网站在 URL 中暴露了关于底层数据库模型的大量信息。因此，如前所述，在使用 Dynamic Data 框架发布 ASP.NET 网站之前，考虑安全问题非常重要。

Global.asax 文件包含路由定义，用于启用前面解释的单独页面模式，其中不同页面执行列表、详细信息、插入和更新任务。以下行（在 RegisterRoutes 静态方法中）使用表后跟操作作为四个可能操作的模式定义动态数据路由：

```
routes.Add(new DynamicDataRoute("{table}/{action}.aspx") {
    Constraints = new RouteValueDictionary(new { action =
    "List|Details|Edit|Insert" }),
    Model = DefaultModel
});
```

Global.asax 文件中 Application_Start 方法的代码在 Dynamic Data Web 应用程序启动时调用 RegisterRoutes 方法，如以下行所示：

```
void Application_Start(object sender, EventArgs e) {
    RegisterRoutes(RouteTable.Routes);
}
```

DynamicDataRoute 实例（System.Web.DynamicData.DynamicDataRoute）表示 ASP.NET Dynamic Data 使用的路由。

## 自定义 Dynamic Data 的 URL 路由

您可以更改默认 URL 路由。您可以通过编辑先前显示的 RegisterRoutes 静态方法的行来实现此目的，以替换动态数据路由的模式。例如，如果您希望路由显示操作后跟表，则以下行将产生表 17-2 中所示的结果：

```
routes.Add(new DynamicDataRoute("{action}/{table}.aspx") {
    Constraints = new RouteValueDictionary(new { action = "List|Details|Edit|Insert" }),
    Model = DefaultModel
});
```

### TABLE 17-2: Game 表不同操作的新相对 URL

| 操作 | 相对 URL |
| :--- | :--- |
| 创建（插入新记录） | Insert/Games.aspx |
| 更新（编辑现有记录） | Edit/Games.aspx?GameId=GameIdToEdit |
| 查看详细信息 | Details/Games.aspx?GameId=GameIdToView |
| 列表（显示表中的所有记录） | List/Games.aspx |

Dynamic Data 模板提供的另一种替代方案是组合页面模式，其中单个页面执行列表、详细信息、插入和更新任务。要启用此模式，请注释先前显示的添加动态路由的行，并取消注释单独页面模式部分中的路由定义。清单 17-1 显示了 RegisterRoutes 静态方法中的生成代码，定义了两个动态路由，使用表后跟 ListDetails.aspx 页面以及每个新 DynamicDataRoute 实例的以下操作：

- PageAction.List
- PageAction.Details


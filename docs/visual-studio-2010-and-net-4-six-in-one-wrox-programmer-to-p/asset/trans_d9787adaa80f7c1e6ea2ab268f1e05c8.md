

## 创建模型

在“解决方案资源管理器”中双击新的 AcmeLibraryData.mdf 文件以显示“服务器资源管理器”工具窗口。然后，右键单击“表”节点，并选择“添加新表”命令。将图 18-12 所示的字段添加到表中。将 Id 字段设置为表的主键，并在“列属性”选项卡中将其 (Is Identity) 属性设置为 Yes。

完成后，按 Ctrl+S 保存表，并将其命名为 Book。

现在，必须为 Book 表添加模型。在“解决方案资源管理器”中选择 Models 文件夹，并使用其上下文菜单中的“添加 ➤ 新建项”命令，向文件夹添加一个名为 AcmeLibraryModel.edmx 的新 ADO.NET 实体数据模型项。在“添加新项”对话框中单击“确定”时，实体数据模型向导将以“选择模型内容”页启动。选择“从数据库生成”选项，然后单击“下一步”。

在“选择数据”连接页中，从连接组合框中选择 AcmeLibraryData.mdf。选中“将实体连接设置另存为 Web.Config 中的”复选框，并在复选框下方的文本框中键入 AcmeLibraryDataEntities。单击“下一步”以进入向导的下一页。

在“选择数据库对象”页（如图 18-13 所示）中，选择 Book 表，并选中数据库对象列表下方的两个复选框。将模型命名空间设置为 AcmeLibraryDataModel，然后单击“完成”。

已为您创建 ADO.NET 实体模型。生成项目，以便 ASP.NET MVC 2 工具可以观察模型中的新类。

![](img/82380937858cf194794c233587bd3c1e_813_0.png)

图 18-12：向数据库添加新表

![](img/82380937858cf194794c233587bd3c1e_813_1.png)

图 18-13：选择数据库对象页

> 提供关于 Entity Framework 4.0（EF 4.0 — `AcmeLibraryModel.edmx` 文件使用此框架生成代码）的详细概述超出了本章的范围。此处使用的示例足够直观，即使您没有 EF 4.0 经验也能理解，前提是您之前使用过 ADO.NET 或 LINQ to SQL 等 .NET 数据访问技术。
>
> 如果您是 EF 4 的新手，在 MSDN 中搜索“ADO.NET 实体框架入门指南”时，会找到大量资源。

## 列出图书

您现在已有数据库，并使用 EF 4.0 定义了模型。要显示图书列表，需要一个表示该列表的视图，以及一个连接模型和视图的控制器。从左到右阅读“MVC”中的字母，您可能会认为下一步是创建视图，然后再开始构建控制器。虽然可以这样做，但先创建控制器相对于“先创建视图”的方法具有一些优势。

在处理图书时，您可能希望视图（页面）提供诸如向列表添加新图书或修改现有图书属性等功能。在大多数情况下，您希望这些功能的链接（按钮或其他类型的 UI 元素）可从显示图书列表的页面访问，这意味着这些页面将共享一个控制器，并包含 Create、Edit、Delete 等操作。

那么，让我们创建负责操作图书的控制器。

### 创建 BookController 类

在“解决方案资源管理器”中选择 Controllers 文件夹。右键单击，并从上下文菜单中选择“添加 ➤ 控制器”。将弹出“添加控制器”对话框，如图 18-14 所示。

![](img/82380937858cf194794c233587bd3c1e_814_0.png)

**图 18-14：** 添加控制器对话框

将 BookController 键入控制器名称文本框，并设置复选框以向控制器添加用于 Book 操作（如 Create、Edit、Delete 和 Details）的操作。如果将复选框留空，则控制器将仅生成一个 Index 操作。清单 18-10 显示了 BookController 类的源代码。

## 清单 18-10：BookController.cs

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using AcmeLibrary.Models;

namespace AcmeLibrary.Controllers
{
    public class BookController : Controller
    {
        public ActionResult Index()
        {
            return View();
        }

        public ActionResult Details(int id)
        {
            return View();
        }

        public ActionResult Create()
        {
            return View();
        }

        [HttpPost]
        public ActionResult Create(FormCollection collection)
        {
            try
            {
                // TODO: Add insert logic here
                return RedirectToAction("Index");
            }
            catch
            {
                return View();
            }
        }

        public ActionResult Edit(int id)
        {
            return View();
        }

        [HttpPost]
        public ActionResult Edit(int id, FormCollection collection)
        {
            try
            {
                // TODO: Add update logic here
                return RedirectToAction("Index");
            }
            catch
            {
                return View();
            }
        }

        public ActionResult Delete(int id)
        {
            return View();
        }

        [HttpPost]
        public ActionResult Delete(int id, FormCollection collection)
        {
            try
            {
                // TODO: Add delete logic here
                return RedirectToAction("Index");
            }
            catch
            {
                return View();
            }
        }
    }
}
```

代码文件 [BookController.cs] 可在 Wrox.com 上下载

> 为简洁起见并提高可读性，此清单省略了操作标题注释。原始源代码包含每个操作的标题注释，告诉您访问该操作的请求 URL。

请注意，有三个操作——Create、Edit 和 Delete——带有使用 HttpPost 特性装饰并接受 FormCollection 参数的重载方法。HttpPost 特性用于限制操作方法，使该方法仅处理 HTTP POST 请求。FormCollection 实例表示表单值提供程序。当用户填写表单（例如创建新 Book 实例所需的表单）时，它会作为 FormCollection 传递给处理这些表单的操作。

BookController 类只是一个空骨架，未将操作与模型或相应的视图集成。

将以下 using 子句添加到文件标题中现有的 using 子句：

```
using AcmeLibrary.Models;
```

通过将 Index 操作的主体更改为以下代码，将其与模型集成：

```
public ActionResult Index()
{
    var context = new AcmeLibraryDataEntities();
    var books = context.Books;
    return View(books);
}
```

此代码检索所有图书，并将数据传递给将图书集合解释为模型的 View 方法。

## 创建 Index 视图

尽管 Index 操作访问模型，但尚未有显示图书列表的视图。与 Visual Studio 2010 集成的 MVC 2 工具使创建新视图变得非常简单。

如果 BookController.cs 文件已关闭，请将其打开，并单击 Index 方法的主体以将光标放置在那里。右键单击代码编辑器，并从上下文菜单中选择“添加视图”命令。

> Visual Studio 2010 RTM 版本存在一个小错误。在某些情况下，它会弹出上下文菜单，因此您必须滚动（即使屏幕上有足够空间）。要访问“添加视图”命令，必须将上下文菜单滚动到顶部。

“添加视图”对话框将弹出，允许您指定要创建的新视图的参数。图 18-15 显示了该对话框的运行情况。

将视图名称设置为 Index。选中“创建强类型视图”选项，并从“视图数据类”组合框中选择 AcmeLibrary.Models.Book。“视图内容”组合框允许您设置要生成的视图类型。可以从以下项目中选择：

- Create — 用于输入新项目数据的视图。
- Delete — 用于确认删除项目的视图。
- Details — 用于浏览项目详细信息（属性）的视图。

![](img/82380937858cf194794c233587bd3c1e_817_0.png)

图 18-15：添加视图对话框


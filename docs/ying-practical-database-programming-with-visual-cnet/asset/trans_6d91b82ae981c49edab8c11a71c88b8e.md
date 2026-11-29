

![](img/11be9e4dde15044cb2e8250d8afd8922_224_0.png)

图 4.41 已打开的对象关系设计器。

![](img/11be9e4dde15044cb2e8250d8afd8922_224_1.png)

图 4.42 添加连接对话框。

![](img/11be9e4dde15044cb2e8250d8afd8922_225_0.png)

**图 4.43** 完成的设计器。

在使用高级设置函数（单击高级按钮）删除旧版本的 Microsoft SQL Server 数据库后，需要处理 Microsoft SQL Server 2005。否则，您无需执行此设置操作。另一点是，您可以在随附 FTP 站点的文件夹 Database\\SQLServer 中找到我们的示例数据库 CSE_DEPT.mdf（参见第 1 章）。您可以复制此数据库文件并将其保存到计算机上的任何文件夹。

单击确定按钮以关闭此对话框。您完成的添加连接对话框应与图 4.42 中所示的匹配。

现在您可以发现，名为 CSE_DEPT.mdf 的节点已在“数据连接”节点下添加到服务器资源管理器窗口中。将此数据库文件展开到“表”节点，您可以找到所有五个数据表。

要为每个表创建实体类，只需在服务器资源管理器窗口和空白设计窗口之间对每个表执行拖放操作。从 Login 表开始，将其从服务器资源管理器窗口拖动并放置到设计窗口中。通过将 Login 表拖动到设计器画布，将创建 Login 实体类的源代码并将其添加到 CSE_DEPT.designer.cs 文件中。然后，您可以使用此实体类来访问和操作从本项目到我们示例数据库 CSE_DEPT 中 Login 表的数据。

对所有其他表执行类似的拖放操作，您完成的设计应与图 4.43 中所示的匹配。

表之间的箭头称为关联，这是 LINQ to SQL 中使用的新术语，它表示表之间的关系。

现在，我们可以开始使用这些实体类和 DataContext 对象，使用 LINQ to SQL 技术对我们的示例数据库执行数据操作。

## 4.6.2 LINQ to SQL 数据库操作

在本节中，我们提供了一个基本的端到端 LINQ to SQL 场景，用于在数据库中添加、修改和删除数据。如您所知，LINQ to SQL 查询不仅可以执行数据选择，还可以执行数据插入、更新和删除。标准的 LINQ to SQL 查询包括：

- Select
- Insert
- Update
- Delete

要执行任何这些操作或查询，我们需要使用上一节讨论过的实体类和 DataContext，以便对我们的示例数据库执行 LINQ to SQL 操作。因为空白项目 SelectRetrieveObjectToLINQ 将在第 5 章中使用，我们最好创建另一个 C# 控制台示例项目来说明如何使用 LINQ to SQL 对我们的示例数据库 CSE_DEPT.mdf 执行数据查询。创建一个新的 C# 控制台项目并将其命名为 QueryLINQSQL。执行以下操作以准备我们的 LINQ to SQL 查询：

1. 通过在解决方案资源管理器窗口中右键单击我们的新项目，向下滚动并从列表中选择 System.Data.Linq 项，然后单击确定按钮，将 System.Data.Linq 引用添加到此新项目。
2. 在 Program.cs 文件顶部添加以下指令：
  - using System.Data.Linq
  - using System.Data.Linq.Mapping
3. 按照 4.6.1 节中列出的步骤，使用对象关系设计器创建实体类。本项目中使用的数据库是 CSE_DEPT.mdf，它位于文件夹 C:\database\SQLServer 中。打开服务器资源管理器窗口，通过右键单击“数据连接”项并选择“添加连接”来添加此数据库。
4. 我们需要创建五个实体类，每个实体类都与我们示例数据库中的一个数据表关联。将每个表从服务器资源管理器窗口拖动并放置到对象关系设计器画布上。映射文件的名称是 CSE_DEPT.dbml。确保您在对象关系设计器的名称框中输入此名称。
5. 从解决方案资源管理器窗口右键单击映射文件 CSE_DEPT.dbml，并选择“查看代码”项，为我们的数据库创建 C# 代码文件 CSE_DEPT.cs。

现在打开此新项目的代码窗口，并将图 4.44 所示的代码输入到该窗口中。让我们仔细查看这段代码，了解其工作原理。

- A. 由于我们需要使用 LINQ to SQL 命名空间中定义的一些数据组件，因此已将两个命名空间 System.Data.Linq 和 System.Data.Linq.Mapping 添加到此项目的命名空间声明部分。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Data.Linq;
using System.Data.Linq.Mapping;

namespace QueryLINQSQL
{
    class Program
    {
        static void Main(string[] args)
        {
            CSE_DEPTDataContext cse_dept = new CSE_DEPTDataContext();
            Console.WriteLine("Make your selection:\n");
            Console.WriteLine("1: LINQ to SQL Select query");
            Console.WriteLine("2: LINQ to SQL Insert query");
            Console.WriteLine("3: LINQ to SQL Update query");
            Console.WriteLine("4: LINQ to SQL Delete query");
            Console.WriteLine("5: Exit the project\n");
            string input = Console.ReadLine();
            switch (int.Parse(input))
            {
                case 1:
                    LINQSelect(cse_dept);
                    break;
                case 2:
                    LINQInsert(cse_dept);
                    break;
                case 3:
                    LINQUpdate(cse_dept);
                    break;
                case 4:
                    LINQDelete(cse_dept);
                    break;
                default:
                    break;
            }
            // Keep the console window open after activity stops.
            Console.WriteLine("Press Enter key to continue ...");
            Console.ReadLine();
        }
    }
}
```

图 4.44 Main 方法的代码。

- B. 由于我们需要使用此对象连接到示例数据库以执行数据查询，因此创建了 DataContext 类的新对象。因为我们已在本节步骤 3 中将此 DataContext 类连接到示例数据库 CSE_DEPT.mdf，并且在步骤 3 完成时连接字符串已添加到 app.config 文件中。因此，在创建此对象时，我们无需指定特殊的连接字符串。

- C. 显示一个自定义运行菜单，以允许用户选择一个项目来执行所需的查询。

- D. 通过运行系统方法 Console.ReadLine() 接收用户的输入。

- E. 使用 switch 块来识别用户的选择，并将程序导向关联的方法以执行所需的查询。

- F. 这两行代码的目的是允许用户以调试模式运行此项目，并在项目运行时保持控制台窗口打开。

![](img/11be9e4dde15044cb2e8250d8afd8922_228_0.png)

图 4.45 LINQSelect 方法的代码。

现在我们已完成所有前置作业以进行所需的 LINQ to SQL 查询，让我们从第一个查询（数据选择）开始。

### 4.6.2.1 数据选择查询

在此项目中创建一个新的静态方法 LINQSelect()，并将图 4.45 所示的代码输入到该方法中。

让我们仔细查看这段代码，了解其工作原理。

- A. 由于我们需要使用此对象访问示例数据库以执行选择查询，因此将新创建的 DataContext 对象传递到此方法中。该方法必须是静态类型，因为它将从另一个静态方法 main() 中调用。

- B. 查询是使用三个子句创建和初始化的。Faculties 是我们实体类的一个实例，faculty_id 用作此查询的查询条件。

- C. 通过运行 foreach 循环执行查询，并通过调用 Console.WriteLine() 方法显示查询结果。

可以发现，在完成前置代码后，编码非常简单。接下来，我们需要处理数据插入查询。

### 4.6.2.2 数据插入查询

有两种方法可以将记录插入数据库：（1）将新记录插入数据库，（2）将一些新列插入数据库中现有记录。选项 2 类似于数据更新查询；因此，本节仅关注第一个选项。

在此项目中创建一个新方法 LINQInsert()，并将图 4.46 所示的代码输入到该方法中。

让我们仔细查看这段代码，了解其工作原理。

- A. 由于我们需要使用此对象访问示例数据库以执行选择查询，因此将新创建的 DataContext 对象传递到此方法中。该方法必须是静态类型，因为它将从另一个静态方法 main() 中调用。

- B. 创建一个新的 Faculty 实体对象，它等效于 DataRow 对象。

- C. 使用所有所需列的值初始化新创建的 Faculty 实体对象。


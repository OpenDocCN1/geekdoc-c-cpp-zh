

```csharp
public static void LINQInsert(CSE_DEPTDataContext db)
{
    // Create the new Faculty object.
    Faculty newFaculty = new Faculty();
    newFaculty.faculty_id = "D199867";
    newFaculty.faculty_name = "Department Winner";
    newFaculty.title = "Department Chair";
    newFaculty.office = "MTC-333";
    newFaculty.phone = "750-330-1255";
    newFaculty.level = "Professor of Hawaii";
    newFaculty.email = "dwinner@college.edu";

    // Add the faculty to the Faculty table.
    db.Faculties.InsertOnSubmit(newFaculty);

    // Delete the new inserted faculty member.
    // Query back the new inserted faculty member
    Faculty fi = db.Faculties.Where(f => f.faculty_id == "D199867").First();
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}", fi.faculty_name, fi.title,
    fi.faculty_id, fi.phone, fi.college, fi.email);

    // Reset the database by deleting the new inserted faculty
    db.Faculties.DeleteOnSubmit(newFaculty);
    db.SubmitChanges();
}
```

图 4.46 LINQInsert 方法的代码。

- D. 执行 InsertOnSubmit() 方法将此新对象添加到 Faculty 实体对象（Faculty 数据表）中。需要注意的是，只有在执行下一个方法 SubmitChanges() 后，此新记录才能准确添加到 Faculty 表中。

- E. 执行 SubmitChanges() 方法将此新记录插入数据库。

- F. 这两行代码用于检索并显示新插入的记录，以确认我们的数据插入操作。此查询中使用了两个 SQO 方法 Where() 和 First()，以及 Lambda 运算符 =>。此刻无需担心 Lambda 运算符，我们将在 4.9 节对此主题进行非常详细的讨论。

- G. 为了保持数据库整洁，在插入成功后，我们需要从数据库中删除此新插入的记录。

- H. 执行 SubmitChanges() 方法后，将删除此新插入的记录。

接下来让我们处理数据更新查询。

## 4.6.2.3 数据更新查询

基本上，执行数据更新操作时，应遵循以下操作顺序：

- 1. 子表：删除记录。

- 2. 父表：插入、更新和删除记录。

- 3. 子表：插入和更新记录。

对于我们的示例数据库 CSE_DEPT，所有五个表都通过不同的主键和外键相关联。例如，在 Login、Faculty 和 Course 表中，faculty_id 是 Faculty 表中的主键，但在 LogIn 和 Course 表中都是外键。要更新或删除这些表中任何一个表的数据，都需要遵循上述顺序。作为针对数据库更新或删除记录的案例，需要执行以下数据操作：

- 1. 从子表（如 Login 和 Course 表）中删除或移除那些作为外键但与父表主键相关联的记录。

- 2. 更新或删除父表（如 Faculty 表）中的主键记录。

- 3. 最后，更新后的记录可以插入到子表（如 Login 和 Course 表）中以执行数据更新操作。子表的数据删除操作没有数据动作。

如果我们尝试更新或删除示例数据库中现有数据的完整记录（包括更新或删除主键），由于父表和子表之间的关系，这将变得极其复杂。我们将在第 7 章详细讨论关系型数据库上的数据更新和删除查询。在本节中，为了简单起见，我们只向用户展示如何更新单个实体类的属性（数据表中的单个列）。

以下示例代码展示了如何更新 Faculty 表中的 faculty_name 列。在此项目中创建一个新方法 LINQUpdate()，并将图 4.47 所示的代码输入到此方法中。

让我们仔细看看这段代码，了解它的工作原理。

- A. 使用 SQO 方法执行选择查询，以 faculty_id 作为查询条件。First() 方法用于仅返回第一个匹配的记录。对于我们的应用程序来说这无关紧要，因为只有一条记录与指定的 faculty_id 关联。

- B. 在执行数据更新查询之前，会显示带有 faculty_name 的原始记录。

- C. 将 faculty_name 列更新为 "New Faculty"。

- D. 执行此 SubmitChanges() 方法后，此更新才正式生效。

```csharp
public static void LINQUpdate(CSE_DEPTDataContext db)
{
    Faculty fi = db.Faculties.Where(f => f.faculty_id == "787880").First();
    // Display the existing faculty information
    Console.WriteLine("Before the Faculty table is updated....\n");
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}\n", fi.faculty_id, fi.faculty_name, fi.title,
        fi.office, fi.phone, fi.college, fi.email);
    // Change the faculty name.
    fi.faculty_name = "New Faculty";
    db.SubmitChanges();
    Console.WriteLine("After the Faculty table is updated....\n");
    Console.WriteLine("{0}{1}{2}{3}{4}{5}{6}{7}\n", fi.faculty_id, fi.faculty_name, fi.title,
        fi.office, fi.phone, fi.college, fi.email);
    // Recover the original column for the faculty table
    fi.faculty_name = "Qing Bai";
    db.SubmitChanges();
}
```

图 4.47 LINQUpdate 方法的代码。

- E. 再次显示更新后的记录，以便与原始记录进行比较。

- F. 此代码行用于将 faculty_name 恢复为其原始值。

- G. 执行 SubmitChanges() 方法后，此恢复才正式生效。

最后让我们处理数据删除查询。

## 4.6.2.4 数据删除查询

由于关系型数据库中的数据完整性，从父表中删除记录非常复杂，因为必须先删除子表中的所有相关记录，然后才能删除父表中的记录。幸运的是，我们可以通过使用在示例数据库 CSE_DEPT 中设置的级联删除属性，使此删除变得非常简单。请回顾，在 2.10.4.1 节和 2.10.4.3 节中，当我们在示例数据库中构建 Login 和 Faculty 表以及 Faculty 和 Course 表之间的关系时，我们将删除规则设置为 Cascade。此设置的目的是允许在父表中的关联记录被删除时，子表中的所有相关记录被级联删除。

使用 LINQ to SQL 从数据库中删除记录时，必须使用 Table<T> 对象的 DeleteOnSubmit() 方法，从其所属的 Table<T> 中删除实体对象（相当于 DataRow 对象）。

以下示例代码展示了如何使用级联属性从父表 Faculty 表中删除记录，并从子表（Login 和 Course）中删除所有相关记录。

在此项目中创建一个新方法 LINQDelete()，并将图 4.48 所示的代码输入到此方法中。

让我们仔细看看这段代码，了解它的工作原理。

- A. 首先创建并执行一个 Select 查询，以从 Faculty 表中检索一条记录。查询条件是特定的 faculty_id 878880。使用 SQO 方法 Single() 仅检索一行。

- B. 使用 DeleteOnSubmit() 方法将查询到的 faculty 行放入删除池中。

![](img/11be9e4dde15044cb2e8250d8afd8922_231_0.png)

图 4.48 LINQDelete 方法的代码。

- C. 通过执行 SubmitChanges() 方法，删除 Faculty 表中选定的记录以及子表 Login 和 Course 中的相关记录。

- D. 为了验证此删除查询，再次执行类似的 Select 查询，尝试从 Faculty 表中选取已删除的记录。使用 SQO 方法 SingleOrDefault() 以确保从此查询中检索并返回匹配的单行或默认行。

- E. 通过执行 Console.WriteLine() 方法显示返回结果。条件运算符 default == null 作为布尔运算符工作。如果返回结果是有效记录（default == null 为 true），则将“是”填入 {0}；否则，如果找不到匹配结果并返回（default == null 为 false），则将“不是”填入。

请注意，此删除是永久删除，这意味着如果执行此查询，父表（Faculty）中的匹配记录和子表（Login 和 Course）中的所有相关记录也将被永久删除。强烈建议，在本项目中完成此删除操作后，尽快通过将已删除的记录添加回这些表来恢复这三个表。

现在您可以构建并运行此项目，以测试本项目中开发的所有 LINQ to SQL 查询。名为 QueryLINQSQL 的完整 C# 控制台项目位于随附 ftp 站点的 DBProjects/Chapter 4 文件夹中（参见第 1 章）。

如前所述，如果您从此项目执行了删除查询，则需要恢复三个表中的已删除记录。现在让我们先打开这三个表，通过运行此删除查询来检查删除了哪些记录以及删除了多少条记录。

取决于您在本项目中如何使用此示例数据库，应打开不同的数据库。如果您将此数据库与项目集成，数据库文件 CSE_DEPT.mdf 应位于文件夹 C:\Book 6\Chapter 4\QueryLINQSQL\QueryLINQSQL\bin\Debug 中。如果您未将此数据库与项目集成，数据库文件应位于文件夹 C:\database\SQLServer 中。如果您将此示例数据库文件保存在其他位置，则需要前往存储该文件的文件夹。

打开 Microsoft SQL Server Management Studio Express，展开 Databases 文件夹以查找您的数据库。然后展开数据库，通过展开 Tables 文件夹来定位所有数据表。右键单击数据表并选择“打开表项”以打开该表。我们需要打开以下三个表：Faculty、Login 和 Course。

在打开的 Faculty 表中，您可以发现 faculty_id 为 B788880 的一条记录已从此表中删除。已删除的记录显示在表 4.3 中。在打开的 Login 表中，您可以发现 user_name 为 ybai 的一条记录也已从此表中移除，已移除的记录显示在表 4.4 中。在打开的 Course

表 4.3 从 Faculty 表中删除的记录

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| B788880 | Ying Bai | MTC-211 | 750-378-1148 | 佛罗里达大西洋大学 | 副教授 | ybai@college.edu |

表 4.4 从 Login 表中删除的记录

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|---|
| ybai | reback | 878880 | |


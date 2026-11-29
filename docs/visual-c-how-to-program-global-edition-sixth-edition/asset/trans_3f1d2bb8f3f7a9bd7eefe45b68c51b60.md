

![](img/0bb58a0bf8cd9ce396869b1f2d921360_946_0.png)

图 22.15 | 为项目选择要使用的 Entity Framework 版本。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_946_1.png)

图 22.16 | 选择要包含在 ADO.NET 实体数据模型中的数据库表。

- 6. 在模型设计器中查看实体数据模型图。此时，IDE 创建实体数据模型并在模型设计器中显示一个图（图 22.17）。该图包含 Author 和 Title 实体——它们分别表示数据库中的作者和标题以及各自的属性。请注意，IDE 将 Titles 表的 Title 列重命名为 Title1，以避免与表示表中行的类 Title 发生命名冲突。实体之间的线表示作者和标题之间的关系——该关系在 Books 数据库中作为 AuthorISBN 表实现。线两端的星号 (*) 表示多对多关系——每位作者可以撰写多个标题，每个标题可以有多位作者。Author 实体的导航属性部分包含 Titles 属性，该属性将作者与该作者撰写的所有标题相连接。同样，Title 实体的导航属性部分包含 Authors 属性，该属性将标题与其所有作者相连接。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_947_0.png)

图 22.17 | Author 和 Title 实体的实体数据模型图。

- 7. 生成类库。选择“生成” > “生成解决方案”来生成你将在接下来的几个示例中重用的类库——这将编译由 IDE 生成的实体数据模型类。当你生成类库时，IDE 会生成可用于与数据库交互的类。这些类包括你从数据库中选择的每个表的一个类，以及名为 BooksEntities 的 DbContext 派生类，它使你能够以编程方式与数据库交互——IDE 通过在数据库文件的基本名称（Books.mdf 中的 Books）后添加 Entities 创建了名称 BooksEntities（图 22.14）。生成项目会导致 IDE 执行一个脚本，该脚本创建并编译实体数据模型类。

## 22.5.2 创建 Windows Forms 项目并将其配置为使用实体数据模型

请记住，接下来的几个示例都将是包含多个项目的一个解决方案的一部分——该解决方案包含我们可重用模型的类库项目以及每个示例的单独 Windows Forms 应用。在本节中，你将创建一个新的 Windows Forms 应用，并将其配置为能够使用你在上一节中创建的实体数据模型。

### 步骤 1：创建项目

要向现有解决方案添加新的 Windows Forms 项目：

- 1. 如果收到错误消息，指出 IDE 无法将 .mdf 文件复制到 bin\Debug 文件夹，因为该文件正在使用中，请关闭 Visual Studio，然后重新打开项目并再次尝试生成解决方案。
- 1. 在解决方案资源管理器中右键单击解决方案 'BooksExamples'（解决方案名称），然后选择“添加” > “新建项目...”以显示“添加新项目”对话框。
- 2. 从 Visual C# > Windows > 经典桌面类别中选择 Windows 窗体应用程序，将项目命名为 DisplayTable，然后单击确定。
- 3. 将 Form1.cs 源文件的名称更改为 DisplayAuthorsTable.cs。IDE 会更新窗体的类名以匹配源文件。将窗体的 Text 属性设置为 Display Authors Table。
- 4. 在解决方案资源管理器中右键单击 DisplayTable 项目的名称，然后选择“设置为启动项目”以配置解决方案，使在选择“调试” > “开始调试”（或按 F5）时执行项目 DisplayTable。

### 步骤 2：添加对 BooksExamples 类库的引用

要使用实体数据模型类进行数据绑定，你必须先添加对在第 22.5.1 节中创建的类库的引用——这允许新项目使用该类库。你创建的每个项目通常包含对多个 .NET 类库（称为程序集）的引用——例如，Windows Forms 项目包含对 System.Windows.Forms 库的引用。当你编译类库时，IDE 会创建一个包含库组件的 .dll 文件。要添加对包含实体数据模型类的类库的引用：

- 1. 在解决方案资源管理器中右键单击 DisplayTable 项目的“引用”节点，然后选择“添加引用...”。
- 2. 在出现的引用管理器对话框的左侧列中，选择“项目”以显示此解决方案中的其他项目，然后在对话框中央确保 BooksExamples 旁边的复选框已选中，并单击确定。BooksExamples 现在应出现在项目的“引用”节点中。

### 步骤 3：添加对 EntityFramework 的引用

你还需要对 EntityFramework 库的引用才能使用 ADO.NET 实体框架。当我们创建实体数据模型时，IDE 将此库添加到了 BooksExamples 类库项目中，但你也必须将 EntityFramework 库添加到将使用实体数据模型的每个应用中。要向项目添加 EntityFramework 库引用：

- 1. 在解决方案资源管理器中右键单击项目的名称，然后选择“管理 NuGet 包...”以在 Visual Studio 的编辑器区域显示 NuGet 选项卡。NuGet 是一种工具（称为包管理器），可帮助你下载和管理项目使用的库（称为包）。
- 2. 在出现的对话框中，单击“浏览”，然后选择 Microsoft 的 EntityFramework，并单击安装（图 22.18）。
- 3. IDE 会要求你查看更改。单击确定。
- 4. IDE 会要求你接受 EntityFramework 许可证。单击“我接受”以完成安装。

EntityFramework 现在应出现在项目的“引用”节点中。你现在可以关闭 NuGet 选项卡。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_949_0.png)

图 22.18 | 在 NuGet 选项卡中选择并安装 EntityFramework。

### 步骤 4：将连接字符串添加到 Windows Forms 应用

每个将使用实体数据模型的应用还需要连接字符串，该字符串告诉实体框架如何连接到数据库。连接字符串存储在 BooksExamples 类库的 App.Config 文件中。在解决方案资源管理器中，打开 BooksExamples 类库的 App.Config 文件，然后复制 connectionStrings 元素（我们文件中的第 7–9 行），其格式为：

```
<connectionStrings>
 Connection string information appears here
</connectionStrings>
```

接下来，打开 DisplayTable 项目中的 App.Config 文件，并将连接字符串信息粘贴在包含 </entityFramework> 的行之后、包含 </configuration> 的行之前。保存，然后关闭 App.Config 文件。

## 22.5.3 控件与实体数据模型之间的数据绑定

你将使用 IDE 的拖放式 GUI 设计功能来创建用于与 Books 数据库交互的 GUI。你必须编写少量代码以使自动生成的 GUI 能够与实体数据模型交互。你将执行步骤以在 GUI 中显示 Authors 表的内容。

### 步骤 1：为 Authors 表添加数据源

要使用实体数据模型类进行数据绑定，你必须先将它们添加为数据源。具体操作如下：

- 1. 选择“视图” > “其他窗口” > “数据源”以在 IDE 左侧显示“数据源”窗口，然后在该窗口中单击“添加新数据源...”链接以显示“数据源配置向导”。
- 2. 实体数据模型类用于创建表示数据库中表的对象，因此我们将使用对象数据源。在对话框中，选择对象，然后单击“下一步 >”。按图 22.19 所示展开树视图，并确保已选中 Author。此类的一个对象将是此应用的数据源。
- 3. 单击完成。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_950_0.png)

图 22.19 | 将实体数据模型类 Author 选为数据源。

数据库中的 Authors 表现在是一个数据源，可以绑定到自动获取作者数据的 GUI 控件。在“数据源”窗口（图 22.20）中，你可以看到在上一步中添加的 Author 类。我们展开了节点以显示 Author 的属性，这些属性表示数据库 Authors 表的列，以及表示数据库 Authors 表和 Titles 表之间关系的 Titles 导航属性。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_950_1.png)

图 22.20 | “数据源”窗口显示作为数据源的已展开 Author 类。

### 步骤 2：创建 GUI 元素

接下来，你将使用设计视图创建一个可显示 Authors 表数据的 DataGridView 控件。具体操作如下：

- 1. 切换到 DisplayAuthorsTable 类的设计视图。




- 匿名类型的所有属性都是公共且只读的。
- 你通过隐式类型的局部变量引用匿名类型的对象。
- 匿名类型自动生成的 Equals 方法比较调用该方法的匿名对象和作为参数接收的匿名对象的属性。

## Section 22.8 Creating a Master/Detail View App

- 在主从视图中，GUI 的一部分（主视图）允许你选择一个条目，另一部分（详细信息视图）显示该条目的详细信息。
- IDE 允许你在将对象从“数据源”窗口拖放到窗体时，指定其将创建的控件类型。为此，请在“数据源”窗口中单击数据源对象的节点——它应会变为下拉列表，你可从中选择要在 GUI 上使用的控件。“详细信息”选项表示 IDE 应生成表示数据源对象每个列的 Label–TextBox 对。
- 从“数据源”窗口中的数据源对象拖动导航属性，将为与该数据源对象关联的另一个表中的项创建一个 BindingSource 和 GUI。此第二个 BindingSource 中的项将根据当前选定的主对象自动更新。

## Section 22.9 Address Book Case Study

- 无法将 LINQ to Entities 查询的结果直接绑定到 BindingSource 的 DataSource。
- 当你将查询结果转换为 List 时，DbContext 只跟踪 DbContext 中现有记录的更改——在查看 List 中的筛选数据时添加或删除的任何记录都将丢失。

## Terminology

- ADO.NET Entity Framework
- 自动生成的数据库列
- BindingNavigator 类
- BindingSource 类
- 数据库表的列
- 复合键
- 到数据库的连接
- 数据绑定
- “数据源”窗口
- “数据源配置向导”窗口
- 数据库
- 数据库管理系统 (DBMS)
- 数据库架构
- 数据库表
- DataGridView 类
- BindingSource 类的 DataSource 属性
- DbContext 类
- BindingSource 类的 EndEdit 方法
- 实体数据模型
- 实体-关系 (ER) 图
- Enumerable 类
- 数据库表中的字段
- 外键
- Func 委托
- 数据库表中的标识列
- IQueryable<T> 接口
- 连接数据库表
- LINQ to Entities
- DbExtensions 类的 Load 扩展方法
- 多对多关系
- 主从视图
- Microsoft SQL Server Express
- BindingSource 类的 MoveFirst 方法
- 导航属性
- 对象数据源
- ObservableCollection<T> 类
- 一对多关系
- Queryable 类的 OrderBy 扩展方法
- 主键
- 查询
- Queryable 类
- 关系数据库
- 行对象
- 数据库表的行
- DbContext 的 SaveChanges 方法
- 智能标记菜单
- 结构化查询语言 (SQL)
- System.Data.Entity
- 数据库中的表
- Queryable 类的 ThenBy 扩展方法
- Queryable 类的 Where 扩展方法

## Self-Review Exercises

- 22.1 在以下每个语句中填空：
- a) 关系数据库中的表由存储值的______和______组成。
- b) ______ 唯一标识关系数据库表中的每一行。
- c) 可通过 ______ 的派生类对象使用 ADO.NET Entity Framework 操作关系数据库，该对象包含用于访问数据库中每个表的属性。
- d) ______ 控件（本章介绍）以行和列显示数据，这些行和列对应于数据源的行和列。
- e) 将多个关系数据库表的数据合并称为对数据进行______。
- f) ______ 是关系数据库表中的一个列（或一组列），它与另一个表中的主键列（或主键列组）匹配。
- g) ______ 对象在数据源及其对应的数据绑定 GUI 控件之间充当中介。
- h) 控件的 ______ 属性指定它从哪里获取要显示的数据。

- 22.2 判断以下每项是否正确。如果错误，请说明原因。
- a) 在多行中为外键提供相同的值会导致 DBMS 报错。
- b) 提供在另一个表中不作为主键值出现的外键值是错误的。
- c) 查询结果可以按升序或降序排序。
- d) BindingNavigator 对象可以从数据库中提取数据。
- e) DbContext 会自动将所做更改保存回数据库。

## Answers to Self-Review Exercises

22.1 a) 行，列。b) 主键。c) DbContext。d) DataGridView。e) 连接。f) 外键。g) BindingSource。h) DataSource。

22.2 a) 错误。多行可以具有相同的外键值。在多行中提供相同的主键值会导致 DBMS 报错，因为重复的主键将阻止每行被唯一标识。b) 正确。c) 正确。d) 错误。BindingNavigator 允许用户浏览和操作另一个 GUI 控件显示的数据。DbContext 可以从数据库中提取数据。e) 错误。必须调用 DbContext 的 SaveChanges 方法才能将所做更改保存回数据库。

## Exercises

### 22.3 (Display Authors Table App Modification)

修改第 22.5 节中的应用，使其包含一个 TextBox 和一个 Button，允许用户按姓氏搜索特定作者。包含一个 Label 来标识 TextBox。使用第 22.9 节介绍的技术，创建一个 LINQ 查询，并更改 authorsBindingSource 的 DataSource 属性，使其仅包含指定的作者。此外，提供一个 Button，使用户能够返回浏览完整的作者集。

### 22.4 (Display Query Results App Modification)

修改第 22.6 节中的应用，使其包含一个 TextBox 和一个 Button，允许用户搜索 Books 数据库 Titles 表中的图书标题。使用 Label 标识 TextBox。当用户单击 Button 时，应用应执行并显示查询结果，该查询选择 TextBox 中用户输入的搜索词出现在 Title 列任何位置的所有行。例如，如果用户输入搜索词“Visual”，DataGridView 应显示 Visual Basic 2012 How to Program 和 Visual C# How to Program 的行。如果用户输入“Swift”，DataGridView 应仅显示 iOS 8 for Programmers: An App-Driven Approach with Swift 和 Swift for Programmers 的行。[提示：使用 String 类的 Contains 方法。] 此外，提供一个 Button，使用户能够返回浏览完整的标题集。

### 22.5 (Joining Tables with LINQ Query Modification)

创建一个类似于第 22.7 节中应用的应用，它使用 Books 数据库并显示以下查询的结果：

- a) 获取所有标题及其作者的列表。按标题对结果进行排序。
- b) 获取所有标题及其作者的列表。按标题对结果进行排序。对于每个标题，按姓氏然后按名字对作者进行字母顺序排序。
- c) 获取按标题分组并按标题排序的所有作者列表；对于给定的标题，按姓氏然后按名字对作者名称进行字母顺序排序。

### 22.6 (Baseball Database App)

构建一个应用，该应用针对本章示例 Databases 文件夹中包含的 Baseball 数据库的 Players 表执行查询。在 DataGridView 中显示表，并添加 TextBox 和 Button，允许用户按姓氏搜索特定球员。使用 Label 标识 TextBox。单击 Button 应执行相应的查询。此外，提供一个 Button，使用户能够返回浏览完整的球员集。

### 22.7 (Baseball Database App Modification)

修改练习 22.6，以允许用户查找特定范围内打击率的球员。添加一个 minimumTextBox 用于最小打击率（默认值为 0.000）和一个 maximumTextBox 用于最大打击率（默认值为 1.000）。使用 Label 标识每个 TextBox。添加一个 Button 来执行查询，该查询从 Players 表中选择 BattingAverage 列大于或等于指定最小值且小于或等于指定最大值的行。


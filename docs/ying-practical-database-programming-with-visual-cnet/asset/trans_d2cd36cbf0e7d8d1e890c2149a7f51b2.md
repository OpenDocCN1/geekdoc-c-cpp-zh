

![](img/11be9e4dde15044cb2e8250d8afd8922_296_0.png)

图 5.33 查询生成窗口。

窗格。所选列将在第二个图形窗格中显示，如图 5.33 所示。

由于我们要为 LogIn 表构建动态 SQL 查询，我们想要做的是如下。当项目运行时，用户输入用户名和密码，这两个项目将被嵌入到发送到数据源（基本上是 Login 表）的 SQL SELECT 语句中，以检查用户输入的用户名和密码是否可以从 Login 表中找到。如果找到匹配项，该匹配记录将通过 TableAdapter 从 DataSet 读回到 BindingSource，然后反映到 Visual C# 2008 窗体窗口上的绑定文本框控件中。

问题在于，当我们构建此查询时，不知道用户名和密码的值，这些值将在项目运行时由用户输入。换句话说，这两个参数是动态参数。因此，为了构建带有两个动态参数的动态查询，我们需要在 SQL SELECT 语句中使用两个问号 (?) 来暂时替换这两个参数。我们通过在第二个图形窗格中 user_name 和 pass_word 行的 Filter 列中输入一个问号来实现此操作，如图 5.33 所示。当你完成输入两个问号并按键盘上的 Enter 键后，这两个问号将分别变成由 @Param1 和 @Param2 表示的两个动态参数。这是 SQL Server 数据库查询中使用的动态参数的典型表示方法。

现在让我们转到文本窗格，你可以发现 SELECT 语句末尾附加了一个 WHERE 子句，如图 5.33 所示。该子句

```
WHERE [user_name = @Param1] AND [pass_word = @Param2]
```

TableAdapter 配置向导
选择要生成的方法
TableAdapter 方法在你的应用程序和数据库之间加载和保存数据。
你想要添加到 TableAdapter 的方法是什么？
[x] 填充 DataTable
创建一个方法，该方法将 DataTable 或 DataSet 作为参数，并执行在上一页中输入的 SQL 语句或 SELECT 存储过程。
FillDataTableByUserNamePassWord
[ ] 返回 DataTable
创建一个方法，该方法返回一个新的 DataTable，其中填充了在上一页中输入的 SQL 语句或 SELECT 存储过程的结果。
GetData
[ ] 创建方法直接将更新发送到数据库 (generatedDBDirectMethods)
创建 Insert、Update 和 Delete 方法，这些方法可以调用以将单个行更改直接发送到数据库。
< 上一步   下一步 >   完成   取消

图 5.34 选择要生成的方法窗口。

该子句用于为此 SELECT 语句设置动态条件。两个动态参数 Param1 和 Param2 将在项目运行时由用户输入的实际用户名和密码替换。你可以将 @ 符号视为 C++ 中的 *，它用作地址。因此，我们留下两个地址，这些地址将在项目运行时由两个动态参数（用户名和密码）稍后填充。

单击 OK 按钮继续下一步。下一窗口以文本格式显示我们从上一步构建的完整查询以供你确认，如果需要，你可以进行任何修改。单击 Next 按钮进入下一步。

下一窗口为你提供三个选项；第一个选项允许你修改 Fill() 方法以满足应用程序的指定查询。第二个选项允许你修改 GetData() 方法，该方法返回一个新的数据表，其中填充了上述 SQL 语句的执行结果。第三个选项允许你添加其他 SQL 语句，例如 Insert、Update 和 Delete 方法。

对于此应用程序，我们只需要使用和修改 Fill() 方法。为此，如图 5.34 所示，在方法名称文本框中将单词 ByUserNamePassWord 附加到 Fill 方法的末尾。此外，取消选中以下两个复选框：返回 DataTable 和创建，以直接将更新发送到数据库。我们将在项目中使用此修改后的 Fill() 方法来运行我们在上一步构建的动态 SQL 语句。单击 Next 按钮进入下一页。

下一窗口显示你的 TableAdapter 配置结果。如果一切顺利，所有语句和方法都应成功创建和修改，如图 5.35 所示。单击 Finish 按钮关闭此配置。

在开始编码之前，我们需要将数据绑定到 LogIn 窗体上的控件，以建立窗体上每个控件与数据源中每个数据之间的连接。

![](img/11be9e4dde15044cb2e8250d8afd8922_298_0.png)

图 5.35 TableAdapter 配置向导的结果。

## 5.7 将数据绑定到 LogIn 窗体中的关联控件

打开解决方案资源管理器窗口，从该窗口中选择 LogIn 窗体，然后单击查看设计器按钮以打开其图形用户界面。现在我们想要使用 BindingSource 将 LogIn 窗体中的控件（即用户名和密码文本框）绑定到数据源中 LogIn 表的关联数据字段。

单击用户名文本框，然后转到属性窗口顶部区域中位于的 DataBindings 属性。展开该属性以显示各个项目，然后选择 Text 项目。单击下拉箭头以展开以下项目：

- 其他数据源
  - 项目数据源
    - CSE_DATADataSet
    - Login
    - user_name

展开结果如图 5.36 所示。

然后通过单击选择 user_name 列。这样一来，我们就完成了数据绑定，并在 LogIn 窗体上的用户名文本框控件与 LogIn 数据表中的 user_name 列之间建立了连接。

完成此绑定后，你可以发现三个对象 CSE_DATADataSet、LoginBindingSource 和 LoginTableAdapter 已添加到项目中，并显示在窗口底部。

嗯，很简单吗？是的。对密码文本框执行类似操作，将其与数据源中 LogIn 表的 pass_word 列绑定。但你需要注意的一点是：当我们对用户名文本框执行数据绑定时，

![](img/11be9e4dde15044cb2e8250d8afd8922_299_0.png)

图 5.36 DataBindings 属性。

![](img/11be9e4dde15044cb2e8250d8afd8922_299_1.png)

图 5.37 新创建的 BindingSource 对象。

没有预构建或默认的 BindingSource 对象可用，因为我们之前没有执行过任何数据绑定，而且用户名是你想要绑定的第一个控件。但是，完成第一个绑定后，会创建一个新的 BindingSource 对象 loginBindingSource。你需要使用此创建的 BindingSource 对象来处理 LogIn 窗体上所有其他控件的所有其他数据绑定任务。

> 当你执行第一个数据绑定时，由于之前没有执行过任何绑定，因此没有可用的默认 BindingSource 对象。你可以浏览到所需的数据列并选择它以完成此绑定。完成第一个绑定后，会创建一个新的 BindingSource 对象，所有后续数据绑定都应使用此新创建的 BindingSource 来执行所有数据绑定。

现在让我们对密码文本框执行数据绑定。

单击密码文本框将其选中，然后转到 DataBindings 属性，选择 Text 项目，然后单击下拉箭头。这次你会发现一个新的 BindingSource 对象 loginBindingSource 出现（图 5.37）。展开这个新对象，并通过单击选择 pass_word 列。数据绑定已完成。

一些读者可能已经注意到，当我们调用 FillByUserNamePassWord() 方法时，我们使用 LogIn 表中的四个列（user_name、pass_word、faculty_id 和 student_id）填充 LogIn 窗体。事实上，我们只使用 LogIn 表中的两个关联列（user_name 和 pass_word）填充窗体上的两个文本框控件（txtUserName 和 txtPassWord）。我们只需要知道是否可以从 LogIn 表中找到用户输入的匹配用户名和密码。如果可以从 LogIn 表中找到两个匹配项，则登录成功，我们可以继续下一步。窗体上的两个绑定控件（txtUserName 和 txtPassWord）将填充 LogIn 表中存储的相同值。这看起来似乎没有意义。事实上，我们不想从 LogIn 表中检索任何列。相反，我们只想从 LogIn 表中找到用户名和密码的匹配项。如果可以找到匹配的用户名和密码，我们不关心是否填充 faculty_id 和 student_id。如果找不到匹配项，这意味着登录失败，应显示警告消息。

在继续编码之前，我们需要指出文本框控件 txtPassWord 中密码的显示样式。通常，当用户在项目运行时输入密码时，密码字母将由一系列星号 (*) 表示。为了在我们的项目中实现这一点，我们需要将文本框 txtPassWord 的 PasswordChar 属性设置为星号 (*)。

> 要从数据源中检查用户输入的匹配用户名和密码，可以使用“返回单个值”来查询 LogIn 表的数据。但在这里，为了简化此检查，我们使用 Fill() 方法在 DataSet 中的映射数据表中填充四个列。然后我们可以检查此 Fill() 是否成功。如果成功，则已找到匹配的数据项。否则，未找到匹配的数据项。

现在是时候开发与我们在前面步骤中创建的对象（例如 BindingSource 和 TableAdapter）相关的代码，以完成动态查询了。LogIn 窗体的操作序列如下：

- 1. 当项目运行时，用户需要在两个文本框控件（txtUserName 和 txtPassWord）中输入用户名和密码。
- 2. 然后用户将单击窗体上的登录按钮以执行登录按钮单击方法。
- 3. 登录按钮单击方法将首先创建一些用于数据查询的局部变量或对象，以及用于下一个窗体的新对象。
- 4. 然后该方法将调用 FillByUserNamePassWord() 方法来填充 LogIn 窗体。
- 5. 如果此 Fill 成功，这意味着已从 LogIn 表中找到用户名和密码的匹配数据项，则将显示下一个窗体窗口 SelectionForm 以进行下一步。
- 6. 否则，将显示警告消息。


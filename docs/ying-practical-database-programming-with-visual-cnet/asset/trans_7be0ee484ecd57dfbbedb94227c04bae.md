

在创建表之间关系的过程中，有时可能会显示错误消息，指示某些表正被其他用户使用且未锁定，以允许你执行此关系创建。在这种情况下，只需保存当前结果，关闭数据库，然后退出 Access。当你重新启动 Access 并再次打开数据库时，此错误将得到解决。原因是，当你完成这些表的创建并继续在它们之间创建关系时，某些表被视为正由你使用。

![](img/11be9e4dde15044cb2e8250d8afd8922_73_0.png)

图 2.21 已完成的表关系。

## 2.10 创建 Microsoft SQL Server 2005 示例数据库

安装完 SQL Server Management Studio Express（参阅附录 B）后，即可开始使用它连接到服务器并构建数据库。要开始，请转到 **开始|所有程序|Microsoft SQL Server 2005** 并选择 **SQL Server Management Studio Express**。将打开一个连接对话框，如图 2.22 所示。你的计算机名后跟服务器名应显示在“服务器名:”框中。在此示例中，它是 YBAI\SQLXPRESS55。通过从“身份验证”框中选择 **Windows 身份验证** 方法来使用 Windows NT 默认安全引擎。“用户名”框包含你注册计算机时输入的名称。单击 **连接** 按钮将客户端连接到服务器。

![](img/11be9e4dde15044cb2e8250d8afd8922_74_0.png)

图 2.22 连接到 SQL Server 2005。

![](img/11be9e4dde15044cb2e8250d8afd8922_74_1.png)

图 2.23 已打开的服务器管理工作室。

完成此连接后，将打开服务器管理工作室，如图 2.23 所示。

要创建新数据库，请在“对象资源管理器”窗口中右键单击“数据库”文件夹，并从弹出菜单中选择“新建数据库”项。在“新建数据库”对话框的“数据库名”框中输入 CSE_DEPT 作为我们的数据库名称，保持所有其他设置不变，然后单击“确定”按钮。你可以

![](img/11be9e4dde15044cb2e8250d8afd8922_75_0.png)

图 2.24 新建表窗口。

你会发现名为 CSE_DEPT 的新数据库已创建，并且位于“对象资源管理器”窗口的“数据库”文件夹下。

然后你需要创建数据表。对于此示例数据库，你需要创建五个数据表：Login、Faculty、Course、Student 和 StudentCourse。通过单击其旁边的加号展开 CSE_DEPT 数据库文件夹。右键单击“表”文件夹并选择“新建表”项，将显示一个新表窗口，如图 2.24 所示。

### 2.10.1 创建 Login 表

如图 2.24 所示，将创建一个名为 dbo.Table_1 的默认数据表。此新表中显示三个列：列名、数据类型和允许空值，它们允许你为每个列输入名称、数据类型并勾选复选框。如果允许该列为空，可以勾选复选框；否则，如果希望该列包含有效数据，则不要勾选。通常，对于已选为主键的列，不应勾选与该列关联的复选框。

第一个表是 Login 表，它有四个列，列名分别为：user_name、pass_word、faculty_id 和 student_id。将这四个名称输入到四个“列名”列中。这四个列的数据类型均为 nvarchar(50)，这意味着这是一种最大字符数为 50 的可变字符类型。将这些数据类型输入到每个“数据类型”列中。第一列 user_name 被选为主键，因此该列的复选框留空，并勾选其他三个复选框。

要将第一列 user_name 设为主键，请单击第一行，然后转到工具栏并选择主键（显示为钥匙）工具。这样，主键符号将显示在该行左侧，如图 2.24 所示。

在继续完成此 LogIn 表之前，我们需要先保存并命名此表。转到“文件|保存 Table_1”，并输入 LogIn 作为此新表的名称。单击“确定”按钮完成保存。名为 dbo.LogIn 的新表将添加到“对象资源管理器”窗口的“表”文件夹下的新数据库中。

要向此 LogIn 表添加数据，请右键单击此表，并从弹出菜单中选择“打开表”项。将表 2.18 中显示的所有登录数据输入到此表中。你完成的 LogIn 表应与图 2.25 所示的一致。

表 2.18 LogIn 表中的数据

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|
| abrown | america | B66750 | NULL |
| ajade | tryagain | NULL | A97850 |
| awoods | smart | NULL | A78835 |
| banderson | birthday | AS2990 | NULL |
| bvalley | see | NULL | B92996 |
| dangles | tomorrow | A77587 | NULL |
| hsmith | try | NULL | H10210 |
| jerica | excellent | NULL | J77896 |
| jherry | test | H99118 | NULL |
| jking | goodman | K69880 | NULL |
| shballa | india | B86590 | NULL |
| sjohnson | jeremy | J33486 | NULL |
| ybal | reback | B78880 | NULL |

![](img/11be9e4dde15044cb2e8250d8afd8922_76_0.png)

图 2.25 已完成的 LogIn 表。

需要注意的是，在此 Login 表中，对于任何没有值的字段，必须放置 NULL，因为这与 Microsoft Access 和 SQL Server 数据库之间的空白字段不同。转到“文件|保存所有”项以保存此表。现在让我们继续创建第二个表 Faculty。

### 2.10.2 创建 Faculty 表

右键单击 CSE_DEPT 数据库文件夹下的“表”文件夹，并选择“新建表”项以打开新表的设计视图，如图 2.26 所示。

对于此表，我们有七个列：faculty_id、faculty_name、office、phone、college、title 和 email。faculty_id 的数据类型为 nvarchar(50)，所有其他数据类型均为 text，因为它们都是字符串变量。我们选择 nvarchar(50) 作为 faculty_id 的数据类型的原因是，主键可用于此数据类型，但不可用于 text。Faculty 表的完成设计视图应与图 2.26 所示一致。

由于我们选择 faculty_id 列作为主键，请单击该行，然后转到工具栏并选择主键工具。这样，faculty_id 即被选为此表的主键，如图 2.26 所示。

现在转到“文件”菜单项，选择“保存 Table_1”，并在“选择名称”对话框的框中输入 Faculty 作为此表的名称；单击“确定”保存此表。

接下来，你需要将数据输入到此 Faculty 表中。为此，首先在“对象资源管理器”窗口中右键单击 CSE_DEPT 数据库文件夹下的 dbo.Faculty 文件夹，然后选择“打开表”项以打开此表。将表 2.19 中显示的数据输入到此 Faculty 表中。你完成的 Faculty 表应与图 2.27 所示一致。

![](img/11be9e4dde15044cb2e8250d8afd8922_77_0.png)

图 2.26 Faculty 表的设计视图。

表 2.19 Faculty 表中的数据

| faculty_id | faculty_name | office | phone | college | title | email |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A52990 | Black Anderson | MTC-218 | 750-378-9987 | Virginia Tech | Professor | banderson@college.edu |
| A77587 | Debby Angles | MTC-320 | 750-330-2276 | University of Chicago | Associate Professor | dangles@college.edu |
| B66750 | Alice Brown | MTC-257 | 750-330-6650 | University of Florida | Assistant Professor | abrown@college.edu |
| B78880 | Ying Bai | MTC-211 | 750-378-1149 | Florida Atlantic University | Associate Professor | ybai@college.edu |
| B86590 | Satsai Bhatia | MTC-214 | 750-378-1061 | University of Notre Dame | Associate Professor | sbhatia@college.edu |
| H99118 | Jeff Henry | MTC-336 | 750-330-8650 | Ohio State University | Associate Professor | jhenry@college.edu |
| J33486 | Steve Johnson | MTC-118 | 750-330-1116 | Harvard University | Distinguished Professor | sjohnson@college.edu |
| K69880 | Jenny King | MTC-324 | 750-378-1230 | East Florida University | Professor | jking@college.edu |

![](img/11be9e4dde15044cb2e8250d8afd8922_78_0.png)

图 2.27 已完成的 Faculty 表。

现在转到“文件”菜单项并选择“保存所有”以保存此已完成的 Faculty 数据表。你完成的 Faculty 数据表将显示为名为 dbo.Faculty 的表，该表已添加到“对象资源管理器”窗口的“表”文件夹下的新数据库 CSE_DEPT 中。

### 2.10.3 创建其他表

以类似方式，你需要创建三个更多表：Course、Student 和 StudentCourse。为这三个表分别选择 course_id、student_id 和 s_course_id 作为主键（参阅表 2.20、2.21 和 2.22）。对于数据类型选择，请按照以下说明进行：

Course 表的数据类型选择：

- course_id—nvarchar(50)（主键）
- credit—float
- enrollment—int
- faculty_id—nvarchar(50)
- 所有其他列—nvarchar(50) 或 text


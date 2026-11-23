

![](img/2f1aa64dd495785f02701c4a6de4cd61_294_0.png)

### 图 6.7：在文件资源管理器中查看的数据库文件

对于 SQL Server CE 数据库，必须使用 SqlCeEngine 类的 Compact 方法。

## 6.3.2 SQL Server CE 语法

SQL Server CE 编程比 SQL Server 编程更简单，因为 SQL Server CE 支持的 SQL 语言是 SQL Server 提供的 SQL 的子集。例如，由于 SQL Server CE 数据库是单用户数据库，其安全性由文件密码控制，因此不需要 GRANT、DENY 和 REVOKE 语句。

还缺少 SQL Server 的 Transact-SQL 扩展：没有存储过程、触发器、多语句批处理，或 DECLARE、SET、IF 或 WHILE 语句。甚至一些标准 SQL 也被省略了；例如，不支持视图。并非所有 SQL Server 数据类型都包含在内，但大部分缺失的情况可以转换为现有的类型。例如，Windows CE 本身仅支持 Unicode，因此 Unicode 是唯一的字符数据类型（nchar、nvarchar、ntext）。

SQL Server CE 确实提供了对表、索引、默认值和参照完整性的支持。它还具有使用标准 SQL 数据操作语言 (DML) 在这些表中添加、修改和删除行的功能。因此，您的应用程序可以通过连接到数据库文件并向数据库提交 INSERT、UPDATE 和 DELETE 语句来操作 SQL Server CE 中的数据。您可以自己编写这些 DML 语句，也可以让 ADO.NET 在将数据集更新同步到数据库的一个步骤中为您编写它们。另外，SQL 语法使用单引号来界定字面量，这在您在代码中引用该 SQL 时非常方便——它消除了引用引号的需要。

基于 SQL Server CE 的应用程序可能比您从典型 SQL Server 应用程序中期望的更基础，但它应提供足够的功能以在移动场景中有用。考虑到典型 Windows CE 设备的可用内存，缺少完整的 Transact-SQL 语法是不可避免的限制。尽管如此，SQL Server CE 提供了一套足够的 SQL 命令，足以应对您可能需要的几乎任何基于 Windows CE 的应用程序。

表 6.5 和 6.6 分别列出了 SQL Server CE 中不支持和支持的 SQL Server 功能。

### ANSI 标准 SQL

SQL 语法的规范是由美国国家标准学会 (ANSI) 标准委员会制定的标准。SQL Server 和 SQL Server CE 均高度符合 ANSI 92 标准。SQL Server 有一些选项可在 ANSI 合规性与旧版 SQL Server 合规性之间进行选择。这些选项在 SQL Server CE 中不受支持；ANSI 合规性是 SQL Server CE 中的唯一选择。

### 表 6.5：SQL Server CE 中不支持的 SQL Server 功能

| 功能 | 注释 |
| --- | --- |
| DCL GRANT, REVOKE, DENY | 单用户数据库不需要这些 |
| DDL 视图、触发器、存储过程、用户定义函数、用户定义数据类型 | 其中大部分是 SQL Server Transact-SQL 对 ANSI 功能的扩展。这是可以驻留在 SQL Server 上的逻辑。使用 SQL Server CE 时，必须将其编码到应用程序中 |
| DML: IF...ELSE, WHILE, DECLARE, SET | 其中大部分是 SQL Server Transact-SQL 对 ANSI 功能的扩展 |
| INFORMATION_SCHEMA 表 | 由 MSysObjects 和 MSysConstraints 表替换 |

- a. 数据控制语言。
- b. 数据定义语言。
- c. 数据操作语言。

### 表 6.6：SQL Server CE 中支持的 SQL Server 功能

| 功能 | 注释 |
| --- | --- |
| DDL 数据库、表、数据类型、索引、约束 | 仅支持 Unicode 字符类型 |
| DML SELECT, INSERT, UPDATE, DELETE | |
| 函数 聚合、数学、日期时间、字符串、系统 | |
| 事务 | 事务隔离级别始终为 READ COMMITTED。嵌套限制为 5。独占锁粒度为表级，并在事务期间保持。仅允许单阶段提交作为提交类型 |

SQL Server CE 对语法比 SQL Server 更挑剔一些。占用空间更小意味着可用于“推断”您意图的代码更少。因此，以下 SQL（缺少 ANSI 92 规范要求的最后一个列定义与约束定义之间的逗号）在 SQL Server 中按预期执行，但在 SQL Server CE 中会产生语法错误：

```
CREATE TABLE Products
(
 ProductID integer not null primary key
 ,ProductName nchar(28) not null
 ,CategoryID integer not null
 CONSTRAINT FKProductCategory foreign key (CategoryID)
  references Categories(CategoryID)
)
```

### 约束

数据库有两种主要约束：主键和外键。主键约束指定表中禁止重复值且要求非空值的列或列组。产品表中的产品 ID 和订单表中的订单号都是主键的示例。外键是数据库中其他位置作为主键存在的值。例如，订单表中的客户编号列是外键的示例，因为其值也必须存在于客户表中。

列名可以在 SELECT 语句中设置别名。这些别名默认会传播到数据对象和绑定控件。因此，用于填充绑定到 DataGrid 控件的 DataTable 对象的以下 SELECT 语句，将提供图 6.8 中所示的结果：

```
SELECT P.ProductID as ID
 , P.ProductName as Name
 , C.CategoryName as Category
 FROM Products P
 JOIN Categories C on C.CategoryID = P.CategoryID
```

使用列别名的主要原因是为计算列和字面量提供列名，或消除歧义名称；它不是指定 DataGrid 列列标题的首选方法。相反，使用第 4 章中介绍的 DataGridColumnStyle 对象是设置 DataGrid 列名的首选方法，因为它与底层 SELECT 语句无关。

## 6.3.3 SQL Server CE 查询分析器

查看和查询 SQL Server CE 数据库的主要实用工具是 SQL Server CE 查询分析器。与 SQL Server 的对应工具一样，SQL Server CE 查询分析器提供了一种创建和提交临时查询的便捷方式。

![](img/2f1aa64dd495785f02701c4a6de4cd61_298_0.png)

### 图 6.8：带有别名列名的 DataGrid 控件

SQL Server CE 查询分析器的安装取决于安装 SQL Server CE 的开发环境。安装 SQL Server CE 时，查询分析器不会默认安装在设备上。一旦查询分析器（为简洁起见，在其余讨论中我们将 CE 版本称为查询分析器）安装在设备上，您可以直接从“开始”菜单或其安装目录运行可执行文件 Isqlw20.exe。从文件资源管理器中单击数据库文件也会打开查询分析器。

查询分析器允许您查看数据库的结构信息（如图 6.9 所示）并向该数据库提交查询（如图 6.10 所示）。

查询分析器窗体显示最小化框，而不是关闭框。如果您使用查询分析器检查数据库，然后单击最小化框，查询分析器将消失但不会关闭，也不会关闭其正在显示的数据库。任何其他尝试访问该数据库的应用程序都无法做到，除非您在查询分析器中关闭数据库连接（在“对象”选项卡中，单击带有数据库名称的树节点，然后单击工具栏上的“停止”按钮）或关闭查询分析器本身（选择“工具 | 退出”）。

为帮助解释 ADO.NET 类，本章将创建一系列示例应用程序。我们从数据库创建以及表和索引创建开始；然后探索检索、显示和更新数据


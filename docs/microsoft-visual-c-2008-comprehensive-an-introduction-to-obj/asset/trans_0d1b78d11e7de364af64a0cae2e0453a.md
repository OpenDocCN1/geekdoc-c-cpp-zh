

## 第十四章

表中包含五条记录。图 14-4 列出了可与 tblInventory 一起使用的几个典型 SQL SELECT 语句，并对每个语句进行了说明。

| 项目编号 | 描述 | 库存数量 | 价格 |
|---|---|---|---|
| 144 | 12 盒装派对盘子 | 250 | $14.99 |
| 231 | 氦气球 | 180 | $2.50 |
| 267 | 纸彩带 | 68 | $1.89 |
| 312 | 一次性桌布 | 20 | $6.99 |
| 383 | 20 盒装餐巾 | 315 | $2.39 |

图 14-3 tblInventory 表

| SQL 语句 | 说明 |
|---|---|
| SELECT itemNumber, price FROM tblInventory | 仅显示所有五条记录的项目编号和价格。 |
| SELECT * FROM tblInventory WHERE price > 5.00 | 仅显示价格大于 $5.00 的记录中的所有字段——项目 144 和 312。 |
| SELECT itemNumber FROM tblInventory WHERE quantityInStock > 200 AND price > 10.00 | 显示项目编号 144——这是唯一库存数量大于 200 且价格大于 $10.00 的记录。 |
| SELECT description, price FROM tblInventory WHERE description = "Pkg 12 party plates" OR itemNumber < 200 | 显示 12 盒装派对盘子和 20 盒装餐巾的描述和价格字段。每个选定的记录只需满足两个条件中的一个即可。 |
| SELECT itemNumber FROM tblInventory WHERE NOT price < 14.00 | 显示价格不小于 $14.00 的唯一记录的项目编号——项目 144。 |

图 14-4 示例 SQL 语句及说明

## 两真一谎：创建 SQL 查询

- 1. 查询是一个问题，它会导致数据库软件从表中提取适当的字段和记录。
- 2. 数据库管理员用于访问其表中数据的最常见语言是结构化查询语言，即 SQL。
- 3. 从表中检索选定记录的 SQL 命令的基本形式是 RETRIEVE-FROM-SELECTION。

## 创建 Access 数据库

Microsoft Office Access 是 Microsoft Office 2007 系统某些版本中包含的关系数据库。它将关系 Microsoft Jet 数据库引擎与 GUI 用户界面和其他工具相结合。Access 并非市场上唯一的数据库，但由于它与某些版本的 Microsoft Office 捆绑在一起，因此对许多用户来说很方便。正确高效地使用 Access 需要花一些时间来学习；在大多数大学，你可以至少修读两个学期的课程来彻底学习 Access。本节将以 Access 作为典型数据库的示例向你介绍。

> **注释** Access 曾是早期一款失败的 Microsoft 通信产品的名称，该公司在 1992 年开发其数据库软件时重新使用了该名称。

> **注释** 其他流行的数据库包包括 Microsoft SQL、MySQL、Borland Paradox、FileMaker Pro、Lotus Approach、Oracle XE 和 Sun StarBase。

> **注释** 在本章末尾的“你来做”部分中，你可以逐步了解创建自己的数据库的具体步骤。

> **建议** 当你打开随学生文件提供的 Cartman College 数据库文件时，如果未立即看到图 14-5 所示的设计视图，可以单击“开始”选项卡，单击“视图”旁边的下拉箭头，然后单击“设计视图”。

图 14-5 显示了在 Access 中设计数据库表的环境。假设 Cartman College 想在数据库中跟踪一些学生数据。为使示例保持简单，假设学院只想为每个学生存储 ID 号、名和姓以及 GPA。在 Access 中，数据库开发人员可以键入要存储的数据的字段名，并为每个字段分配适当的数据类型。在图 14-5 中，定义了 tblStudents 表，包括 ID、LastName、FirstName 和 GradePointAverage 字段。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_659_0.png)

图 14-5 Access 中 tblStudents 表的设计视图

> **注释** 图 14-5 显示 ID 字段类型被选择为 AutoNumber，这意味着 Access 将在输入每条新记录时自动分配连续编号。

完成表的设计后，用户可以向表中输入数据。图 14-6 显示了 Access 的数据表视图中的 tblStudents 表，用户可以在其中像在电子表格中键入数据一样键入数据。数据表中的列标题会根据在设计视图中选择的名称自动提供。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_660_0.png)

图 14-6 Access 中 tblStudents 表的数据表视图

在学院实际使用的数据库中，每个学生将存储更多字段，并将为课程、教师等创建其他表。但是，这个小型数据库提供了足够的数据来演示使用 C# 访问存储的数据。

## 两真一谎：创建 Access 数据库

- 1. Microsoft Office Access 是 Microsoft Office 2007 系统的一部分的关系数据库。
- 2. Access 是唯一可与 C# 一起使用的流行商业数据库。
- 3. 在 Access 中，用户通过选择字段和数据类型来设计表；然后用户可以向表中输入数据。

错误的陈述是 #2。Access 并非市场上唯一的数据库，也不是唯一可以在 C# 中访问的数据库。由于它包含强大的 Microsoft Office 库，因此对许多用户来说很方便。

## 理解隐式类型变量

隐式类型变量是 C# 3 中的新功能。隐式类型变量具有一个数据类型，该类型从用于初始化变量的表达式中推断得出。要创建隐式类型变量，请使用 var 作为数据类型的变量声明。使用隐式类型变量时，C# 编译器会为你确定数据类型。此过程称为类型推断。使用隐式类型变量时，对象允许的属性和方法集合在编写代码时并非固定不变，而是在程序执行时确定。

> 提示 使用 var 创建隐式类型变量也称为鸭子类型，因为它符合“如果它走起路来像鸭子，叫起来也像鸭子，那我就称它为鸭子”这一说法。该说法归功于美国作家兼诗人詹姆斯·惠特科姆·赖利（James Whitcomb Riley），他生于 1849 年，卒于 1916 年。

例如，在以下语句中，money 被隐式类型化为 double，因为分配给变量的值是 double：

```
var money = 1.99;
```

因为 money 是 double，所以你可以例如对其进行算术运算。如果声明是 var money = “a dollar ninety-nine”;，则 money 将是 string，你无法对其进行算术运算。语句 var money = 1.99; 的含义与以下语句完全相同：

```
double money = 1.99;
```

为隐式类型变量赋值的其他示例包括：

- var age = 30; 与 int age = 30; 含义相同；
- var name = "Roxy"; 与 string name = "Roxy"; 含义相同；
- var book = new Book(); 与 Book book = new Book(); 含义相同；
- var emp = new Employee(101, "Smith", 15.00); 与 Employee emp = new Employee(101, "Smith", 15.00); 含义相同；

> 注释 虽然 var 的每种用法在技术上都是有效的，但你不应仅仅为了避免声明数据类型而使用 var。var 关键字应仅在特定情况下使用，例如与 LINQ 语句一起使用。

在第 5 章中，你学习了如何使用 foreach 语句处理数组元素。例如，以下代码显示 payRate 数组中的每个 double：

```
double[] payRate = {6.00, 7.35, 8.12, 12.45, 22.22};
foreach(double money in payRate)
Console.WriteLine("{0}", money.ToString("C"));
```

在此示例中，money 被声明为 double，并用作迭代变量——即用于保存数组中每个连续值的变量。或者，你可以在 foreach 语句中将迭代变量声明为隐式类型局部变量。在此


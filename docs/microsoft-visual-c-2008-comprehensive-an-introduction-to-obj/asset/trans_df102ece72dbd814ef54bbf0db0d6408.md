
- 3. 执行项目。当窗体出现时，单击按钮。输出如图 14-40 所示。列表中出现五辆汽车。

- 4. 关闭窗体。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_685_0.png)

## 允许用户提供选择条件

在接下来的步骤中，你将提供一个 TextBox 以使应用程序更加灵活。不再列出价格低于 20,000 美元的汽车，用户将能够输入一个截止价格。

### 为用户提供选择条件：

- 1. 在 Form1.cs 设计视图中，重新排列现有组件并添加新的 Label 和 TextBox，如图 14-41 所示。将 TextBox 命名为 priceTextBox。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_685_1.png)

- 2. 修改 `recordsButton_Click()` 方法，如图 14-42 中阴影部分所示。删除常量 `HIGHPRICE` 的声明，并用一条语句替换它，该语句从 `TextBox` 接收输入的文本并将其转换为 `int`。将选择条件从小于常量 `HIGHPRICE` 更改为小于或等于用户输入的值。另外，将价格添加到 `ListBox` 的输出中，这样可以更容易地确认为 `inexpensiveCars` 集合选择了正确的汽车。

```
private void recordsButton_Click(object sender, EventArgs e)
{
    int highprice = Convert.ToInt32(priceTextBox.Text);
    this.tblCarsTableAdapter.Fill(
    this.honestRalphsUsedCarsDataSet.tblCars);
    var inexpensiveCars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    where c.Price <= highprice
    select c;
    foreach (var c in inexpensiveCars)
    inexpensiveCarsBox.Items.Add(
    c.ID + " - " + c.ModelYear + " " + c.Make +
    " $" + c.Price);
}
```

图 14-42 允许用户输入数据的 `recordsButton_Click()` 方法

- 3. 保存并执行程序。根据你在 `TextBox` 中键入的值，输出将类似于图 14-43。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_686_0.png)

图 14-43 包含图 14-42 中方法的应用程序的典型执行

- 4. 如果在当前项目中多次单击按钮，ListBox 列表会被追加而不是替换。要解决此问题，关闭窗体并返回代码。在 recordsButton_Click() 方法开头附近添加以下语句，在向 inexpensiveCarsBox 添加任何项之前：

inexpensiveCarsBox.Items.Clear();

- 5. 保存并再次运行应用程序。如果输入不同的值并多次单击按钮，现在汽车列表会被每次新选择替换。

- 6. 关闭窗体并再次运行应用程序，在搜索中输入较低的最大价格，例如 3500 美元。单击按钮时，ListBox 为空，这正是预期结果，因为表中没有汽车的价格低于该值。但是，不提供反馈可能会让用户感到困惑或沮丧，用户可能认为应用程序无法正常工作。要解决此问题，可以在没有汽车符合搜索条件时显示一条消息。在 recordsButton_Click() 方法的右花括号之前，添加以下内容：

```
if (inexpensiveCars.Count() == 0)
{
    inexpensiveCarsBox.Items.Add("Sorry - there are no cars");
    inexpensiveCarsBox.Items.Add("less than or equal to $" + highprice);
}
```

此代码使用 Count() 聚合运算符来确定 inexpensiveCars 集合中的记录数。当计数为 0 时，用户会看到一条适当的消息。

- 7. 保存并执行程序。当输入的价格过低时，用户会看到一条消息，确认程序正常工作，但没有记录符合搜索条件。请参见图 14-44。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_687_0.png)

图 14-44 AccessCars 应用程序在没有汽车符合选择条件时的输出

## 对数据进行分组

在接下来的步骤中，你将对输出记录进行分组，以便用户更轻松地查看和检查。

- 1. 打开一个名为 CarsGroupByMake 的新 Visual Studio C# 项目。

- 2. 如图 14-45 所示，将窗体的 Text 属性更改为 Honest Ralph's Used Cars。向窗体添加一个按钮，将其 Name 更改为 carsButton，并将其 Text 属性更改为 View Cars。向窗体添加一个 ListBox 并将其名称更改为 carsList。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_688_0.png)

图 14-45 CarsGroupByMake 项目的窗体设计

- 3. 将 HonestRalphsUsedCars.accdb 添加到项目中，将 tblCars 表拖动到窗体上，并从窗体中删除自动提供的网格。

- 4. 双击按钮，并在自动生成的 Click() 方法中添加以下 LINQ 查询：

```
var cars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    group c by c.Make;
```

此语句按每个 Make 字段中的值对汽车进行分组。

- 5. 在 LINQ 查询之后，添加一个嵌套的 foreach 循环，为每个组显示汽车品牌，然后列出每个组中每辆汽车的年份和价格。

```
foreach(var group in cars)
{
    carsList.Items.Add("Make: " + group.Key);
    foreach(var c in group)
        carsList.Items.Add(" " + c.ModelYear + " $" + c.Price);
}
```

- 6. 保存并执行项目。单击窗体上的按钮。输出如图 14-46 所示。表中每辆汽车的年份和价格均显示。每辆汽车都与相同品牌的其他汽车分组，每个组前面都有一个显示品牌的标题。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_689_0.png)

- 7. 在图 14-46 中，每个组中汽车列出的顺序不一致。例如，雪佛兰汽车按从旧到新的顺序列出，而凯迪拉克汽车按从新到旧的顺序列出。要使每个组中的汽车始终按从新到旧的顺序显示，请在 LINQ 查询中插入 orderby 子句，如下所示：

```
var cars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    orderby c.ModelYear descending
    group c by c.Make;
```

- 8. 保存项目并再次执行。单击按钮时，输出如图 14-47 所示。汽车在每个组内按型号年份顺序列出。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_689_1.png)

- 9. 图 14-47 的输出仅包含 10 辆汽车，分为仅六个不同的品牌分组。但是，如果汽车更多，可能很难找到特定汽车。要按字母顺序显示 Make 组，请向 LINQ 查询中指定的排序顺序添加一个条件，如下所示：

```
var cars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    orderby c.Make, c.ModelYear descending
    group c by c.Make;
```

- 10. 保存并执行程序。单击窗体上的按钮时，输出如图 14-48 所示。每个品牌按字母顺序列出，每辆汽车在其品牌组内按型号年份降序列出。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_690_0.png)

图 14-48 CarsGroupByMake 项目的输出，按字母顺序排列的 Make 组内按 ModelYear 排序

- 11. 关闭窗体并退出 Visual Studio。

## 章节摘要

- 数据库包含组织为支持其应用程序所需的一组文件。在数据库中，文件通常称为表，因为你可以将其内容按行和列排列。唯一标识记录的值称为主键，或简称键。数据库管理软件（或数据库管理系统）是一组程序，允许用户创建表描述、识别键、在表中添加、删除和更新记录、按不同字段对表中的记录进行排序、编写选择表中特定记录以供查看的查询，并执行其他任务。

- 创建有用的数据库需要大量的规划和分析。你必须决定存储什么数据、这些数据如何在表之间划分以及表之间如何相互关联。对于每个表，你必须决定需要哪些列、为它们提供名称并输入数据。

- 在为数据库创建的大多数表中，你希望将一个列（或可能是多个列的组合）标识为表的键列或字段（也称为主键）。表中的主键是使每条记录与其他所有记录不同的列。

- 描述表的简写方法是使用表名，后跟包含所有字段名的括号，主键下划线。

- 查询是导致数据库软件从表中提取适当记录并指定要查看的字段的问题。数据库管理员用于访问表中数据的最常用语言是结构化查询语言（SQL）。从表中检索选定记录的 SQL 命令的基本形式是 SELECT-FROM-WHERE。

- Microsoft Office Access 是 Microsoft Office 2007 系统的一部分的关系数据库。在 Access 中，数据库开发人员可以键入将要存储的数据的字段名，并为每个字段分配适当的数据类型。表设计完成后，用户可以将数据输入表中。

- 隐式类型变量的数据类型是从用于初始化变量的表达式中推断出来的。使用隐式类型变量时，对象允许的属性和方法集在编写代码时并非固定不变，而是在程序执行时确定。隐式类型变量在 LINQ 语句中经常使用，LINQ 语句用于访问存储在数据库中的数据。

- LINQ（语言集成查询）项目提供了一组通用标准运算符，允许使用易于理解的语法构建查询。该语法类似于 SQL，编译器可以检查其中的错误。LINQ 中定义的运算符可用于查询数组、可枚举类、XML、关系数据库和其他源。LINQ 词汇中的一些关键字包括 select、from 和 where。

- 要将数据库表添加到 Windows 窗体项目中，必须执行两组任务。从项目的主菜单中，选择“数据”，然后选择“添加新数据源”。接下来，浏览数据库并回答几个问题。然后将表拖动到窗体上。表的数据绑定到窗体，并提供一个网格，你可以在其中查看数据。

- 可以使用 LINQ 查询在满足特定条件时从表中选择一组数据。可以在 LINQ 语句中使用 AND 和 OR 表达式来限制条件。对于文本值，可以使用 StartsWith()、EndsWith() 和 Contains()。可以使用多个聚合运算符（即为一组数据生成统计信息的运算符），包括 Average()、Count()、Sum()、Max() 和 Min()。

- 可以使用 orderby 运算符根据一个或多个字段对一组数据进行排序。数据项也可以分组。查询主体必须以 select 子句或 group 子句结束。

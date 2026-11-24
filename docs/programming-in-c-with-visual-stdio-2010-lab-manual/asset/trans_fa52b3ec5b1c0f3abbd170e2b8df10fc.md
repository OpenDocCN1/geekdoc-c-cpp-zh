

- 5. 将“TODO - 构造指定 OrderBy 字段的注释”替换为代码，该代码从 itemBeingQueried 变量指定的项中检索 property 变量指定的值。为此，请调用静态 Expressions.Expression.MakeMemberAccess 方法，并将 itemBeingQueried 表达式树和 property 对象作为参数传递给此方法。

- 6. 将“TODO - 创建 UnaryExpression 对象以将 sortKey 对象转换为 ValueType 的注释”替换为代码，该代码通过调用静态 Expressions.Expression.Convert 方法创建名为 convert 的新 UnaryExpression 对象。将 sortKey 对象和 ValueType 类型的类型作为参数传递给方法调用。此步骤是必要的，因为可能的排序键都是值类型，并且必须将它们转换为 ValueType 对象才能使排序正确运行。

- 7. 将“TODO - 创建 OrderBy lambda 表达式的注释”替换为代码，该代码使用静态 Expression.Lambda 泛型方法将包含排序键的转换后一元表达式与 itemBeingQueried 变量组合为 lambda 表达式。将类型 Func<TestResult, ValueType> 指定为 Lambda 方法的类型参数；生成的 lambda 表达式将 TestResult 对象作为参数并返回 ValueType 对象。

- 8. 生成项目并更正任何错误。

## Task 7: 检查 CreateQuery 方法

- 在任务列表中，找到“TODO - 检查 CreateQuery 方法”任务，然后双击此任务。此任务位于 CreateQuery 方法中。

此方法是 lambda 表达式生成的起点。该方法接受参数，指示 lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构造包含查询条件的 lambda 表达式。然后，它调用 BuildLambdaExpressionForOrderBy 方法来构造定义检索数据排序顺序的 lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，则这些表达式中的任何一个仍可能为 null。

在方法创建表达式对象后，它会创建一个基于 TestResult 类型的名为 query 的 `IEnumerable` 泛型集合，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 lambda 表达式不为 null，则该方法会通过在集合上调用 `Where` LINQ 扩展方法来筛选 `IEnumerable` 集合中的数据。传递给 `Where` 方法的参数是包含查询条件的 lambda 表达式。请注意，`Expression<TDelegate>` 对象的 `Compile` 方法将表达式树转换为 CLR 可执行的已编译 lambda 表达式。

如果定义排序顺序的 lambda 表达式不为 null，则此方法会使用 `OrderBy` LINQ 扩展方法将此 lambda 表达式应用到 `IEnumerable` 集合。与之前一样，`Compile` 方法将定义排序键的表达式树转换为可由 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则会将 `Take` LINQ 扩展方法应用到 `IEnumerable` 集合，并使用用户指定的限制。

最后，`IEnumerable` 集合将返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 `DisplayResults_Click` 方法中，当代码调用 `IEnumerable` 集合的 `Count` 方法时。

## Task 8: 测试解决方案

- 1. 运行应用程序。

- 2. 在 Stress Data Analyzer 窗口中，单击 **显示** 以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

> **注意：** 此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用了包含所有属性条件的 lambda 表达式，而此测试不使用任何条件。因此，操作速度应更快。

- 3. 选择 **测试日期** 和 **温度** 复选框，将搜索条件修改为以下表中的值，然后再次单击 **显示**。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下部框中的内容。搜索应返回 1,676 个值，如练习 1 中的测试一样。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。

- 5. 清除测试日期和温度复选框，然后选择 **限制？** 复选框。将限制值设置为 2,000，然后单击显示。请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“按以下排序”部分中，选择温度，然后再次单击显示。请注意，当表达式中包含排序键时，表达式执行所需的时间会大幅延长。

- 7. 关闭 Stress Data Analyzer 窗口，然后返回到 Visual Studio。

- 8. 关闭 Visual Studio。

## Module 15

## 实验说明：将 Visual C# 代码与动态语言和 COM 组件集成

## 内容：

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中 4

- 练习 2：从 Visual C# 应用程序使用 COM 组件 13

## 实验：将 Visual C# 代码与动态语言和 COM 组件集成

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

- 练习 2：从 Visual C# 应用程序使用 COM 组件

## 登录信息

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

## 目标

完成本实验后，您将能够：

- 实例化使用动态语言定义的对象，并从 Visual C# 应用程序调用其方法。

- 实例化 COM 组件，并从 Visual C# 应用程序调用其方法。

## 简介

在本实验中，您将使用 DLR 从 Visual C# 应用程序访问在 IronRuby 或 IronPython 脚本中定义的对象。您还将使用 COM 互操作从 Visual C# 应用程序实例化和使用 COM 组件。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd

![](img/58e665958d3e4db56638a29e85f2aad9_307_0.png)

## 实验场景

Fabrikam, Inc. 使用除 Visual C# 以外的技术和编程语言来驱动其开发的一些设备。此外，Fabrikam, Inc. 将 Microsoft Office 等软件产品的功能集成到其某些应用程序中。您已被要求将使用这些技术编写的某些组件集成到支持各种设备的 Visual C# 软件中。

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 场景

Fabrikam, Inc. 拥有大量包含经过验证和彻底测试的代码的 Python 和 Ruby 脚本。尽管 Visual C# 现在是 Fabrikam, Inc. 的首选开发语言，但使用 Visual C# 重新实现并完全测试这些脚本将耗费大量成本和时间。相反，您已被要求将这些脚本提供的功能直接集成到您的 Visual C# 应用程序中。

您将使用 DLR 调用 IronRuby 脚本和 IronPython 脚本（两种语言的脚本均已提供），使用这些脚本中定义的类型创建对象，并调用这些对象公开的方法。

本练习的主要任务如下：

- 1. 检查 Python 和 Ruby 代码。

- 2. 打开入门项目。

- 3. 创建 Python 对象并调用 Python 方法。

- 4. 测试 Python 代码。

- 5. 创建 Ruby 对象并调用 Ruby 方法。

- 6. 测试 Ruby 代码。

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Visual Studio 2010。

- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件。

- 4. 在记事本中，检查 Python 代码。

Shuffler.py 文件包含名为 Shuffler 的 Python 类，该类提供名为 Shuffle 的方法。Shuffle 方法接受名为 data 的参数，该参数包含项的集合。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项。

Python 类还公开名为 CreateShuffler 的函数，该函数创建 Shuffler 类的新实例。您将从 Visual C# 使用此方法来创建 Shuffler 对象。

- 5. 关闭记事本。

- 6. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件。

- 7. 在记事本中，检查 Ruby 代码。

Trapezoid.rb 文件包含名为 Trapezoid 的 Ruby 类，该类模拟简单的梯形。构造函数期望左下角顶点的角度，


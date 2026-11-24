

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 7：检查 CreateQuery 方法

- 在任务列表中，找到“TODO - 检查 CreateQuery 方法”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

此方法是 Lambda 表达式生成的起点。该方法接受参数，指示 Lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构建包含查询条件的 Lambda 表达式。然后它调用 BuildLambdaExpressionForOrderBy 方法来构建定义检索数据排序顺序的 Lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，则这些表达式中的任何一个仍可能为 null。

在该方法创建表达式对象后，它会创建一个基于 TestResult 类型的名为 query 的 IEnumerable 泛型集合，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 Lambda 表达式不为 null，则该方法将通过对集合调用 Where LINQ 扩展方法来筛选 IEnumerable 集合中的数据。Where 方法的参数是包含查询条件的 Lambda 表达式。请注意，Expression<TDelegate> 对象的 Compile 方法将表达式树转换为公共语言运行库 (CLR) 可执行的已编译 Lambda 表达式。

如果定义排序顺序的 Lambda 表达式不为 null，则该方法将使用 OrderBy LINQ 扩展方法将此 Lambda 表达式应用于 IEnumerable 集合。如上所述，Compile 方法将定义排序键的表达式树转换为可使用 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则将 Take LINQ 扩展方法应用于带有用户指定限制的 IEnumerable 集合。

最后，IEnumerable 集合将返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 DisplayResults_Click 方法中，当时代码调用 IEnumerable 集合的 Count 方法。

## 任务 8：测试解决方案

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。
- 2. 在“压力数据分析器”窗口中，单击“显示”以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

注意：此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用包含所有属性条件的 Lambda 表达式，而此测试不使用任何条件。因此，操作速度应更快。

- 3. 选择“测试日期”和“温度”复选框，将搜索条件修改为下表中的值，然后再次单击“显示”。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下半部分框中的内容。搜索应返回 1,676 个值，如练习 1 中的测试所示。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。

- 5. 清除“测试日期”和“温度”复选框，然后选择“限制？”复选框。将限制值设置为 2,000，然后单击“显示”。

请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“Order By”部分中，选择“温度”，然后再次单击“显示”。

请注意，当表达式中包含排序键时，表达式执行所需的时间会长得多。

- 7. 关闭“压力数据分析器”窗口，然后返回到 Visual Studio。

- 8. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 将 Visual C# 代码与动态语言和 COM 组件集成

## 实验 15：将 Visual C# 代码与动态语言和 COM 组件集成

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$word。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。
- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件：
  - a. 使用 Windows® 资源管理器，移动到 E:\Labfiles\Lab 15\Python 文件夹。
  - b. 右键单击 Shuffler.py，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“打开方式”对话框中，单击“记事本”，然后单击“确定”。

在记事本中，检查 Python 代码。

Shuffler.py 文件包含一个名为 Shuffler 的 Python 类，该类提供一个名为 Shuffle 的方法。Shuffle 方法接受一个名为 data 的参数，该参数包含一组项目。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项目。

Python 类还公开一个名为 CreateShuffler 的函数，用于创建 Shuffler 类的新实例。您将从 Microsoft Visual C# 使用此方法来创建 Shuffler 对象。

- 4. 关闭记事本。
- 5. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件：
  - a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15\Ruby 文件夹。
  - b. 右键单击 Trapezoid.rb，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“打开方式”对话框中，单击“记事本”，然后单击“确定”。
- 6. 在记事本中，检查 Ruby 代码。

Trapezoid.rb 文件包含一个名为 Trapezoid 的 Ruby 类，用于建模简单的梯形。构造函数表示左下角顶点的角度、底边长度、上底长度和梯形的高。将计算剩余边和角度的长度。

> 注意：Trapezoid 类建模的是可能梯形的一个子集。底边长度必须大于上底长度，并且指定的顶点必须是锐角。

边长、每个顶点的角度和高度作为属性公开。

to_s 方法返回梯形的字符串表示形式。

> 注意：to_s 方法是 Microsoft .NET Framework 中 ToString 方法的 Ruby 等效项。动态语言运行库 (DLR) 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 7. 关闭记事本。

## 任务 2：打开启动项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。
  - a. 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹。
  - c. 单击 DynamicLanguageInterop.sln，然后单击“打开”。

## 任务 3：创建 Python 对象并调用 Python 方法

- 1. 检查 InteropTestWindow.xaml 文件：
  - 在解决方案资源管理器中，展开 DynamicLanguageInterop 项目，然后双击 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为“Python 测试”和“Ruby 测试”。

“Python 测试”选项卡允许您在 Data 框中键入值并指定这是文本还是数值数据。单击 Shuffle 时，数据将被打包成数组并传递给 Python Shuffler 对象的 Shuffle 方法。混乱后的数据将显示在 Shuffled Data 框中。

创建 Python 对象并调用 Shuffle 方法的功能尚未实现；您将在此任务中完成此操作。

- 2. 添加对下表所列程序集的引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
| :--- | :--- |
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |


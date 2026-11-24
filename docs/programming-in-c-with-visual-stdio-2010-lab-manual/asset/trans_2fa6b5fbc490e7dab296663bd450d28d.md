

梯形的底边长、上底长和高。剩余边和角的长度将被计算。

注意：Trapezoid 类模拟可能梯形的一个子集。底边长必须大于上底长，且指定顶点必须是锐角。

边长、各顶点角和高作为属性公开。

to_s 方法返回梯形的字符串表示。

注意：to_s 方法是 .NET Framework 中 ToString 方法的 Ruby 等效方法。DLR 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用。

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 8. 关闭记事本。

## Task 2: 打开入门项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。

## Task 3: 创建 Python 对象并调用 Python 方法

- 检查 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为 **Python 测试** 和 **Ruby 测试**。

**Python 测试** 选项卡允许您在 **数据** 框中键入值，并指定这是文本数据还是数值数据。当您单击 **混洗** 时，数据将被打包成一个数组，并传递给 Python Shuffler 对象的 **混洗** 方法。混洗后的数据将显示在 **已混洗数据** 框中。

创建 Python 对象并调用 **混洗** 方法的功能尚未实现；您将在本任务中完成此操作。

- 向下表列出的程序集添加引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |

- 查看任务列表。

- 在任务列表中，找到 "TODO: Add Namespaces containing IronPython and IronRuby runtime support and interop types" 任务，然后双击该任务。该任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 在注释之后，添加 using 语句以将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间带入作用域。

- 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。

pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。

pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 在任务列表中，找到 "TODO: Create an instance of the Python runtime, and add a reference to the folder holding the "random" module" 任务，然后双击该任务。该任务位于 ShuffleData 方法中。

shuffle_Click 方法在用户单击 **混洗数据** 按钮时调用 ShuffleData 方法。shuffle_Click 方法从窗体收集用户输入并将其解析为对象数组。然后它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler Python 对象，然后使用数组作为参数调用 **混洗** 方法。当 ShuffleData 方法完成时，shuffle_Click 方法将在 Windows Presentation Foundation (WPF) 窗口中显示混洗后的数据。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 使用 Python 类的静态 CreateEngine 方法创建一个名为 pythonEngine 的 ScriptEngine 对象。
  - 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。
  - 将 pythonLibPath 字符串中指定的路径添加到 paths 集合中。
  - 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

- 在注释 "TODO: Run the script and create an instance of the Shuffler class by using the CreateShuffler method in the script" 之后，添加执行以下任务的代码：

  - 创建一个名为 pythonScript 的 dynamic 对象。使用调用 pythonEngine 对象的 ExecuteFile 方法返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。

  此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，您可以使用该引用来调用在该脚本中定义的函数和访问类。

  - 创建另一个名为 pythonShuffler 的 dynamic 对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。

  此语句调用 Python 脚本中的 CreateShuffler 函数。该函数创建 Shuffler 类的一个实例并将其返回。pythonShuffler 对象随后保存对该对象的引用。

> 注意：pythonScript 变量是一个 dynamic 对象，因此 IntelliSense 不会显示 CreateShuffler 方法（或任何其他方法或属性）。

- 在注释 "TODO: Shuffle the data" 之后，添加调用 pythonShuffler 对象的 **混洗** 方法的代码。将数据数组作为参数传递给 **混洗** 方法。

此语句在 Python 对象中运行 **混洗** 方法。DLR 将 **数据** 数组封送到 Python 集合中，然后调用 **混洗** 方法。当方法完成时，DLR 将混洗后的集合封送回 **数据** 数组。

- 生成应用程序并更正任何错误。

## Task 4: 测试 Python 代码

- 运行应用程序。

- 在 **动态语言互操作测试** 窗口中，在 **Python 测试** 选项卡上，在 **数据** 框中，键入一些由空格分隔的随机单词。

- 单击 **文本** 选项按钮，然后单击 **混洗**。验证混洗后的数据是否出现在 **已混洗数据** 框中。

- 再次单击 **混洗**。数据应再次混洗并以不同的顺序出现。

- 将 **数据** 框中的文本替换为整数值，单击 **整数**，然后单击 **混洗**。验证数值数据是否已混洗。

- 关闭 **动态语言互操作测试** 窗口，然后返回到 Visual Studio。

## Task 5: 创建 Ruby 对象并调用 Ruby 方法

- 检查 InteropTestWindow.xaml 文件中的 **Ruby 测试** 选项卡。

**Ruby 测试** 选项卡允许您使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长、上底长和高）。当您单击 **可视化** 按钮时，应用程序将创建 Ruby **梯形** 类的一个实例，并在窗口下半部分的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；您将在本任务中完成此操作。

- 向下表列出的程序集添加引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

- 查看任务列表。

- 在任务列表中，找到 "TODO: Add Namespaces containing IronPython and IronRuby runtime support and interop types" 任务，然后双击该任务。

- 添加 using 语句以将 IronRuby 命名空间带入作用域。

- 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。

rubyCode 常量指定包含 Trapezoid 类的 Ruby 脚本的名称和位置。

- 在任务列表中，找到 "TODO: Retrieve the values specified by the user. These values are used to create the trapezoid" 任务，然后双击该任务。该任务位于 visualize_Click 方法中。当用户单击 **可视化** 按钮时（在用户指定了梯形数据之后）会调用此方法。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 创建一个名为 vertexAngleDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。

  提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此请使用强制转换将其转换为整数。此强制转换是安全的，因为滑块控件配置为在小范围内返回整数值，因此不会丢失任何数据。

  - 创建一个名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。

  - 创建一个名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。

  - 创建一个名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。




- 选择 IronPython.dll、IronPython.Modules.dll、Microsoft.Dynamic.dll 和 Microsoft.Scripting.dll，然后单击“确定”。

- 查看任务列表：

  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。

- 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。此任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 在注释之后，添加 using 语句，将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间引入作用域。你的代码应类似于以下代码示例。

```
// TODO: Add Namespaces containing IronPython and IronRuby runtime
support and interop types
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
...
```

- 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。

pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。

pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 在任务列表中，找到“TODO: 创建 Python 运行时实例，并添加对包含“random”模块的文件夹的引用”任务，然后双击该任务。此任务位于 ShuffleData 方法中。

当用户单击“Shuffle Data”按钮时，shuffle_Click 方法会调用 ShuffleData 方法。Shuffle_Click 方法从窗体收集用户输入并将其解析为对象数组。然后，它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler 对象，然后使用数组作为参数调用 Shuffle 方法。当 ShuffleData 方法完成时，shuffle_Click 方法会在 Windows Presentation Foundation (WPF) 窗口中显示混乱后的数据。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 使用 Python 类的静态 CreateEngine 方法创建名为 pythonEngine 的 ScriptEngine 对象。

  - 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。

  - 将 pythonLibPath 字符串中指定的路径添加到 paths 集合。

  - 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

你的代码应类似于以下代码示例。

```
private void ShuffleData(object[] data)
{
    // TODO: Create an instance of the Python runtime, and add a
    // reference to the folder holding the "random" module
    // The Python script references this module
    ScriptEngine pythonEngine = Python.CreateEngine();
    ICollection<string> paths = pythonEngine.GetSearchPaths();
    paths.Add(pythonLibPath);
    pythonEngine.SetSearchPaths(paths);
    ...
}
```

- 在注释“TODO: 使用脚本中的 CreateShuffler 方法运行脚本并创建 Shuffler 类的实例”之后，添加执行以下任务的代码：

  - 创建名为 pythonScript 的 dynamic 对象。使用调用 pythonEngine 对象的 ExecuteFile 方法返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。

此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，你可以使用该引用调用在该脚本中定义的函数和访问类。

  - 创建另一个名为 pythonShuffler 的 dynamic 对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。

此语句调用 Python 脚本中的 **CreateShuffler** 函数。此函数创建 **Shuffler** 类的实例并将其返回。**pythonShuffler** 对象随后持有对此对象的引用。

**注意：** **pythonScript** 变量是 **dynamic** 对象，因此 Microsoft IntelliSense® 不会显示 **CreateShuffler** 方法（或任何其他方法或属性）。

你的代码应类似于以下代码示例。

```
```csharp
private void ShuffleData(object[] data)
{
    ...
    // TODO: Run the script and create an instance of the Shuffler
    // class by using the CreateShuffler method in the script
    dynamic pythonScript = pythonEngine.ExecuteFile(pythonCode);
    dynamic pythonShuffler = pythonScript.CreateShuffler();
    ...
}
```
```

- 在注释 **TODO: 混乱数据** 之后，添加调用 **pythonShuffler** 对象的 **Shuffle** 方法的代码。将 **data** 数组作为参数传递给 **Shuffle** 方法。

此语句在 Python 对象中运行 **Shuffle** 方法。DLR 将 **data** 数组封送处理为 Python 集合，然后调用 **Shuffle** 方法。当方法完成时，DLR 将混乱后的集合封送处理回 **data** 数组。

你的代码应类似于以下代码示例。

```
```csharp
private void ShuffleData(object[] data)
{
    ...
    // TODO: Shuffle the data.
    pythonShuffler.Shuffle(data);
}
```
```

- 生成应用程序并更正任何错误：

  - 在 **“生成”** 菜单上，单击 **“生成解决方案”**。

## 任务 4：测试 Python 代码

- 运行应用程序：

  - 在“调试”菜单上，单击“启动但不调试”

- 在“动态语言互操作测试”窗口中，在“Python 测试”选项卡上，在“数据”框中，键入一些由空格分隔的随机单词。

- 单击“文本”选项按钮，然后单击“混乱”。验证混乱后的数据是否出现在“混乱后的数据”框中。

- 再次单击“混乱”。数据应再次被混乱，并以不同的顺序出现。

- 将“数据”框中的文本替换为整数值，单击“整数”，然后单击“混乱”。验证数值数据是否被混乱。

- 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 任务 5：创建 Ruby 对象并调用 Ruby 方法

- 检查 InteropTestWindow.xaml 文件中的“Ruby 测试”选项卡。

“Ruby 测试”选项卡允许你使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长度、顶边长度和高度）。当你单击“可视化”按钮时，应用程序将创建 Ruby Trapezoid 类的实例，并在窗口下半部分的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；你将在此任务中完成此操作。

  - 在“解决方案资源管理器”中，双击 InteropTestWindow.xaml 文件。

  - 单击“Ruby 测试”选项卡。

- 添加以下表中列出的程序集的引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

  - 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。

  - 在“添加引用”对话框中，单击“浏览”。

  - 移动到 C:\Program Files\IronRuby 1.0v4\bin\ 文件夹。

  - 选择 IronRuby.dll 和 IronRuby.Libraries.dll，然后单击“确定”。

- 查看任务列表：

  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。

- 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。

- 添加 using 语句，将 IronRuby 命名空间引入作用域。
你的代码应类似于以下代码示例。

```
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
using IronRuby;
...
```

- 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。

rubyCode 常量指定包含 Trapezoid 类的 Ruby 脚本的名称和位置。

- 在任务列表中，找到“TODO: 检索用户指定的值。这些值用于创建梯形”任务，然后双击该任务。此任务位于 visualize_Click 方法中。当用户单击“可视化”按钮后（在用户指定了梯形的数据之后），将调用此方法。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 创建名为 vertexAInDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。

提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此使用强制转换将其转换为整数。此强制转换是安全的，因为


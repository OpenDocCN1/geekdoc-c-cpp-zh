

```csharp
// Note: The ToString method invokes to_s.
builder.Append(trapezoid.ToString());
... 
}
```

- 20. 在注释 TODO: 使用梯形类的 area 方法计算梯形对象的面积之后，添加调用梯形变量的 area 方法、将结果转换为字符串并将该字符串追加到生成器对象末尾的代码。你的代码应类似于以下代码示例。

```csharp
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    ...
    // TODO: Calculate the area of the trapezoid object by using the
    // area method of the trapezoid class
    // and append it to the string holding the details of the
    // trapezoid
    builder.Append(String.Format("\nArea:\t{0}",
        trapezoid.area().ToString()));
    ...
}
```

- 21. 在注释 TODO: 在 TextBlock 控件中显示梯形的详细信息之后，添加一条语句，将 TextboxStatistics 控件的 Text 属性设置为生成器对象构建的字符串。你的代码应类似于以下代码示例。

```csharp
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    ...
    // TODO: Display the details of the trapezoid in the TextBlock
    control
    trapezoidStatistics.Text = builder.ToString();
}
```

- 22. 生成应用程序并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

### 任务 6：测试 Ruby 代码

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 2. 在“动态语言互操作测试”窗口中，单击“Ruby 测试”选项卡。

- 3. 将“顶点 A”滑块设置为 75，将“底边长度”滑块设置为 200，将“顶边长度”滑块设置为 100，将“高度”滑块设置为 150，然后单击“可视化”。

验证梯形的表示形式是否显示在窗口下半部分的画布中，并且梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

- 4. 尝试滑块控件的不同值，然后单击“可视化”。如果你指定的值超出了 Trapezoid 类可以建模的梯形集合的范围，则应显示一个消息框以指示问题。此错误消息由 Trapezoid 类中的构造函数引发。DLR 捕获该错误并将其转换为 .NET Framework 异常对象。Visualize_Click 方法捕获此异常并在消息框中显示错误。

- 5. 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 练习 2：从 Visual C# 应用程序使用 COM 组件

### 任务 1：检查数据文件

- 1. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹，然后验证该文件夹是否包含以下三个文本文件：
  - 298K.txt
  - 318K.txt
  - 338K.txt

- 2. 使用记事本，打开 298K.txt 文件：
  - 在 Windows 资源管理器中，右键单击 298K.txt 文件，然后单击“打开”。

  此文件包含钢梁在 298 开尔文温度下受到各种压力时的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力（以千牛顿 kN 为单位）和梁的挠度（以毫米为单位）。

- 3. 关闭记事本。

- 4. 使用记事本，打开 318K.txt 文件。

此文件与 298K.txt 文件的格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力时停止。

- 5. 关闭记事本。

- 6. 使用记事本，打开 338K.txt 文件。

此文件与另外两个文件类似。它包含在 338 开尔文温度下执行的挠度测试结果。测试在 800 kN 的力时停止。

- 7. 关闭记事本。

### 任务 2：打开启动项目并检查 StressData 类型

- 1. 使用 Visual Studio，打开 E:\Labfiles\Lab 15\Starter\GenerateGraph 文件夹中的 GenerateGraph 解决方案。
  - 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 15\Starter\GenerateGraph 文件夹。
  - 单击 GenerateGraph.sln，然后单击“打开”。

- 2. 打开 StressData.cs 文件：
  - 在“解决方案资源管理器”中，双击 StressData.cs。

StressData 类型充当给定温度的应力数据的容器。它包含以下公共属性：

- Temperature。这是一个 short 值，用于记录测试的温度。
- Data。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化的字符串，列出对象中存储的应力测试数据。

### 任务 3：检查 GraphWindow 测试外壳

- 1. 打开 GraphWindow.xaml 文件：
  - 在“解决方案资源管理器”中，双击 GraphWindow.xaml。

此窗口提供了一个简单的测试外壳，用于从数据文件读取数据并调用 Microsoft Office Excel® 使用这些数据生成图表。

当用户单击“获取数据”时，系统会提示其加载数据文件。该文件被读入到一个新的 StressData 对象中，文件内容将显示在占据窗口主体部分的 TreeView 控件中。用户可以多次单击“获取数据”并加载多个文件；所有文件都将被读取并显示。StressData 对象存储在 GraphWindow 类中名为 graphData 的私有字段所持有的 List 集合中。此代码已为你编写。

当用户单击“图表”时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将被传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

- 2. 打开 GraphWindow.xaml.cs 代码文件：
  - 在“解决方案资源管理器”中，展开 GraphWindow.xaml，然后双击 GraphWindow.xaml.cs。

- 3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取并解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

- 4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项显示在窗口的 TreeView 控件中。

此方法也已完成。

- 5. 找到 getData_Click 方法。

当用户单击“获取数据”按钮时，此方法将运行。它使用 OpenFileDialog 对象提示用户输入数据文件的名称，然后将文件名连同一个新的 StressData 对象传递给 populateFromFile 方法。然后，它将已填充的 StressData 对象添加到 graphData 集合中，再调用 displayData 方法将数据添加到窗口的 TreeView 控件中。此方法已完成。

- 6. 找到 generateGraph_Click 方法。

当用户单击“生成”按钮时，此方法将运行。它提示用户输入要创建的 Office Excel 工作簿的名称。然后，它将创建这个新工作簿，并将 graphData 集合中的数据复制到该工作簿中的工作表，再生成图表。

此方法未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

### 任务 4：将数据复制到 Office Excel 工作表

- 1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。这是实现 Office Excel 对象模型的 COM 对象库：
  - 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。
  - 在“添加引用”对话框中，单击 COM 选项卡。
  - 在 COM 组件列表中，向下滚动并单击 Microsoft Excel 12.0 对象库，然后单击“确定”。

- 2. 查看任务列表：
  - 如果任务列表不可见，请在“视图”菜单上单击“任务列表”。
  - 如果任务列表显示用户任务，请在下拉列表框中单击“注释”。

- 3. 在任务列表中，找到 TODO: 添加 Microsoft.Office.Interop.Excel 命名空间任务，然后双击此任务。此任务位于 GraphWindow.xaml.cs 文件的顶部附近。

- 4. 将 Microsoft.Office.Interop.Excel 命名空间引入作用域，并为其指定别名 Excel。此别名可帮助你区分此命名空间中的项目和


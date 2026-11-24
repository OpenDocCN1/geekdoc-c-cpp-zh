

- 9. 在注释 TODO: Call the CreateTrapezoid method and build a trapezoid object 之后，添加一条语句，创建名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

你将在后续步骤中实现 CreateTrapezoid 方法。该方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

- 10. 在注释 TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid 之后，添加一条语句，调用 DisplayStatistics 方法。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

你将在后续步骤中实现 DisplayStatistics 方法。该方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

- 11. 在注释 TODO: Display a graphical representation of the trapezoid 之后，添加一条语句，调用 RenderTrapezoid 方法。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

RenderTrapezoid 方法已完成。该方法查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下半部分的画布上绘制梯形的图形表示。

- 12. 在任务列表中，找到 TODO: Create an instance of the Ruby runtime task 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除抛出 NotImplementedException 异常的语句。在注释之后，添加一条语句，创建名为 rubyRuntime 的 ScriptRuntime 对象。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

- 14. 在注释 TODO: Run the Ruby script that defines the Trapezoid class 之后，添加一条语句，创建名为 rubyScript 的动态对象。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

此语句导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用它来调用在该脚本中定义的函数和访问类。

- 15. 在注释 TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object 之后，添加一条语句，创建名为 rubyTrapezoid 的动态对象。使用 rubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

此语句调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将指定的参数封送处理，并将其作为参数传递给 CreateTrapezoid 函数。此函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后保存对此对象的引用。

注意：rubyScript 变量是动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

- 16. 在注释 TODO: Return the trapezoid object 之后，添加一条语句，返回 rubyTrapezoid 变量中的值。

- 17. 在任务列表中，找到 TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid task 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条语句，创建名为 builder 的新 StringBuilder 对象。

- 19. 在注释 TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string 之后，添加一条语句，调用 trapezoid 变量的 ToString 方法，并将结果追加到 builder 对象的末尾。

DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串被反封送处理为 .NET Framework 字符串。

- 20. 在注释 TODO: Calculate the area of the trapezoid object by using the area method of the trapezoid class 之后，添加代码，调用 trapezoid 变量的 area 方法，将结果转换为字符串，并将此字符串追加到 builder 对象的末尾。

- 21. 在注释 TODO: Display the details of the trapezoid in the TextBlock control 之后，添加一条语句，将 trapezoidStatistics 控件的 Text 属性设置为由 builder 对象构建的字符串。

- 22. 生成应用程序并更正任何错误。

## Task 6: 测试 Ruby 代码

- 1. 运行应用程序。

- 2. 在 Dynamic Language Interop Tests 窗口中，单击 Ruby Test 选项卡。

- 3. 将 Vertex A 滑块设置为 75，将 Length of Base 滑块设置为 200，将 Length of Top 滑块设置为 100，将 Height 滑块设置为 150，然后单击 Visualize。

验证窗口下半部分的画布中是否显示梯形的图形表示，以及梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

- 4. 尝试滑块控件的不同值，然后单击 Visualize。如果你指定的值超出了 Trapezoid 类可以建模的梯形集合的范围，应显示一个消息框以指示问题。此错误消息由 Trapezoid 类中的构造函数引发。DLR 捕获错误并将其转换为 .NET Framework 异常对象。visualize_Click 方法捕获此异常并在消息框中显示错误。

- 5. 关闭 Dynamic Language Interop Tests 窗口，然后返回到 Visual Studio。

## Exercise 2: 从 Visual C# 应用程序使用 COM 组件

### 场景

分析从测量设备检索到的数据的 WPF 应用程序之一需要使用这些数据来绘制一系列图表。与其编写自己的例程来绘制和绘图，不如使用 Office Excel 中已提供的广泛图表功能。

你将使用来自 Visual C# 应用程序的 COM interop 来调用 Office Excel，并使用 Visual C# 应用程序提供的数据生成图表。

本练习的主要任务如下：

- 1. 检查数据文件。
- 2. 打开启动项目并检查 StressData 类型。
- 3. 检查 GraphWindow 测试 harness。
- 4. 将数据复制到 Office Excel 工作表。
- 5. 生成 Office Excel 图表。
- 6. 完成测试 harness。
- 7. 测试应用程序。

## Task 1: 检查数据文件

- 1. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹，然后验证该文件夹是否包含以下三个文本文件：
    - 298K.txt
    - 318K.txt
    - 338K.txt
- 2. 使用记事本，打开 298K.txt 文件。
  此文件包含钢梁在 298 开尔文温度下受到各种压力时的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力，以千牛顿（kN）为单位，以及梁的挠度，以毫米为单位。
- 3. 关闭记事本。
- 4. 使用记事本，打开 318K.txt 文件。
  此文件与 298K.txt 文件格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力时停止。
- 5. 关闭记事本。
- 6. 使用记事本，打开 338K.txt 文件。


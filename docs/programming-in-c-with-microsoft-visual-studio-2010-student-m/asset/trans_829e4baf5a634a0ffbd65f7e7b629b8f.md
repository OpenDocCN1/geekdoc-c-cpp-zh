

OnNewMeasurementTaken 方法会引发你之前定义的 NewMeasurementTaken 事件。你将修改 UI 以订阅此事件，以便在引发该事件时，UI 可以更新显示的信息。

## 任务 8：调用 GetMeasurements 方法以开始收集测量值

- 1. 在任务列表中，找到 TODO - 调用 GetMeasurements 方法任务，然后双击该任务。该任务位于 StartCollecting 方法中。
- 2. 删除 TODO - 调用 GetMeasurements 方法注释，并添加一行代码来调用 GetMeasurements 方法。

## 任务 9：调用 CancelAsync 方法以停止收集测量值

- 1. 在任务列表中，找到 TODO - 取消数据收集器任务，然后双击该任务。该任务位于 StopCollecting 方法中。
- 2. 删除 TODO - 取消数据收集器注释，并添加代码以执行以下操作：
    - a. 检查 dataCollector 成员是否不为 null。
    - b. 如果 dataCollector 成员不为 null，则调用 CancelAsync 方法以停止 dataCollector BackgroundWorker 对象执行的工作。

## 任务 10：在销毁 MeasureDataDevice 对象时释放 BackgroundWorker 对象

- 1. 在任务列表中，找到 TODO - 释放数据收集器任务，然后双击该任务。该任务位于 MeasureDataDevice 类的 Dispose 方法中。
- 2. 删除 TODO - 释放数据收集器注释，并添加代码以执行以下操作：
    - a. 检查 dataCollector 成员是否不为 null。
    - b. 如果 dataCollector 成员不为 null，则调用 Dispose 方法以释放 dataCollector 实例。

## 任务 11：更新 UI 以处理测量事件

- 1. 在任务列表中，找到 TODO - 声明引用 NewMeasurementEvent 的委托任务，然后双击该任务。该任务位于 MainWindow.xaml 窗口的代码隐藏文件中。
- 2. 删除注释，并添加代码以定义名为 newMeasurementTaken 的 EventHandler 类型委托。
- 3. 在 startCollecting_Click 方法中，删除注释 TODO - 使用委托引用事件处理程序，并添加代码，使用基于名为 device_NewMeasurementTaken 的方法的新 EventHandler 委托初始化 newMeasurementTaken 委托。你将在下一个任务中创建 device_NewMeasurementTaken 方法。

注意：你无法使用 IntelliSense 自动生成 device_NewMeasurementTaken 方法的存根，就像在早期任务中所做的那样。

- 4. 在 startCollecting_Click 方法中，删除 TODO - 将事件处理程序挂钩到事件注释，并添加代码，将 newMeasurementTaken 委托连接到 device 对象的 NewMeasurementTaken 事件。device 对象是 MeasureMassDevice 类的实例，该类继承自 MeasureDataDevice 抽象类。

提示：若要将委托连接到事件，请在事件上使用 += 复合赋值运算符。

## 任务 12：实现 device_NewMeasurementTaken 事件处理方法

- 1. 在任务列表中，找到 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 任务，然后双击该任务。
- 2. 删除 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 注释，并添加一个名为 device_NewMeasurementTaken 的私有事件处理程序方法。该方法不应返回值，但应采用以下参数：
    - a. 名为 sender 的对象。
    - b. 名为 e 的 EventArgs 对象。
- 3. 在 device_NewMeasurementTaken 方法中，添加代码以检查 device 成员是否不为 null。如果 device 成员不为 null，则执行以下任务：
    - a. 使用 device.MostRecentMeasure 属性的值更新 mostRecentMeasureBox 文本框的 Text 属性。

    **提示：** 使用 ToString 方法将 device.MostRecentMeasure 属性返回的值从整数转换为字符串。

    - b. 使用 device.MetricValue 方法返回的值更新 metricValueBox 文本框的 Text 属性。
    - c. 使用 device.ImperialValue 方法返回的值更新 imperialValueBox 文本框的 Text 属性。
    - d. 将 rawDataValues.ItemsSource 属性重置为 null。
    - e. 将 rawDataValues.ItemsSource 属性设置为 device.GetRawData 方法返回的值。

    **注意：** 最后两个步骤都是必需的，以确保 WPF 窗口上原始数据框使用的数据绑定机制能正确更新显示。

## 任务 13：断开事件处理程序连接

- 1. 在任务列表中，找到 TODO - 断开事件处理程序连接任务，然后双击该任务。该任务位于 stopCollecting_Click 方法中，该方法在用户单击“停止收集”按钮时运行。
- 2. 删除 TODO - 断开事件处理程序连接注释，并添加代码，将 newMeasurementTaken 委托从 device.NewMeasurementTaken 事件断开连接。

**提示：** 若要从事件断开委托连接，请在事件上使用 -= 复合赋值运算符。

## 任务 14：测试解决方案

- 1. 生成项目并更正任何错误。
- 2. 启动应用程序。
- 3. 单击“开始收集”，并验证测量值开始出现在原始数据框中。

应用程序使用的 MeasureMassDevice 对象会采集公制测量值并将其存储，然后再引发 NewMeasurementTaken 事件。该事件会调用用最新信息更新 UI 的代码。继续观察原始数据列表框，以查看缓冲区如何填充数据，然后开始覆盖较早的值。

- 4. 单击“停止收集”，并验证 UI 不再更新。
- 5. 再次单击“开始收集”。验证原始数据列表框已清除，并且新的测量数据已被捕获并显示。
- 6. 单击“停止收集”
- 7. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2：使用 Lambda 表达式指定代码

在本练习中，你将声明一个新的委托类型和一个新的 EventArgs 类型以支持 HeartBeat 事件。你将修改 IMeasuringDevice 接口和 MeasureDataDevice 类，以使用 BackgroundWorker 对象生成心跳。你将使用 Lambda 表达式指定在新线程上运行的代码。

在 ReportProgress 事件处理程序中，你将使用另一个 Lambda 表达式指定用于通知客户端应用程序的代码。

你将在 WPF 应用程序中使用 Lambda 表达式处理 HeartBeat 事件。

本练习的主要任务如下：

- 1. 打开 Events 解决方案。
- 2. 定义一个新的 EventArgs 类以支持心跳事件。
- 3. 声明一个新的委托类型。
- 4. 更新 IEventEnabledMeasuringDevice 接口。
- 5. 将 HeartBeat 事件和 HeartBeatInterval 属性添加到 MeasureDataDevice 类。
- 6. 使用 BackgroundWorker 对象生成心跳。
- 7. 当 MeasureDataDevice 对象开始运行时，调用 StartHeartBeat 方法。
- 8. 在销毁 MeasureDataDevice 对象时，释放 heartBeatTimer BackgroundWorker 对象。
- 9. 更新 MeasureMassDevice 类的构造函数。
- 10. 在 UI 中处理 HeartBeat 事件。
- 11. 测试解决方案。

### 任务 1：打开 Events 解决方案

- 在 E:\Labfiles\Lab 11\Ex2\Starter 文件夹中打开 Events 解决方案。

> 注意：Ex2 文件夹中的 Events 解决方案在功能上与你在练习 1 中完成的代码相同；但是，它包含一个更新的任务列表，以使你能够完成本练习。

### 任务 2：定义一个新的 EventArgs 类以支持心跳事件

- 1. 在 MeasuringDevice 项目中，添加一个名为 HeartBeatEvent.cs 的新代码文件。
- 2. 在代码文件中，添加 using 指令以将 System 命名空间引入作用域。
- 3. 在 MeasuringDevice 命名空间中定义一个名为 HeartBeatEventArgs 的新类。该类应扩展 EventArgs 类。

> 注意：自定义事件参数类可以包含任意数量的属性；这些属性在引发事件时存储信息，从而使事件处理程序在处理事件时能够接收特定于事件的信息。

- 4. 在 HeartBeatEventArgs 类中，添加一个名为 TimeStamp 的只读自动 DateTime 属性。


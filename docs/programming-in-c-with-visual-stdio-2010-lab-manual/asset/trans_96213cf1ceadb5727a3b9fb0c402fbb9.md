

- 14. 单击 Get Raw Data，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置）。
- 15. 单击 Stop Collecting
- 16. 关闭 Exercise 2 Test Harness 窗口。

## 练习 3：创建抽象类

在本练习中，您将定义一个名为 MeasureMassDevice 的类，该类也实现 IMeasuringDevice 接口。您会注意到，虽然 MetricValue 和 ImperialValue 方法的实现与 MeasureLength 类略有不同，但 StartCollecting、StopCollecting、GetRawData 和 GetMeasurements 方法是相同的。代码重复从来都不是好事，可能导致维护困难。因此，您将创建一个名为 MeasureDataDevice 的抽象类，为重复的方法提供默认实现。学生将修改 MeasureLengthDevice 和 MeasureMassDevice 类，使其从此类继承。

本练习的主要任务如下：

- 1. 打开启动项目。
- 2. 创建 MeasureMassDevice 类。
- 3. 更新测试 harness。
- 4. 使用测试 harness 测试 MeasureMassDevice 类。
- 5. 创建 MeasureDataDevice 抽象类。
- 6. 修改 MeasureLengthDevice 和 MeasureMassDevice 类，使其从 MeasureDataDevice 抽象类继承。
- 7. 使用测试 harness 测试这些类。

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 8\Ex3\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 2 中的已完成接口以及练习 3 的框架代码。

### 任务 2：创建 MeasureMassDevice 类

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 MeasureMassDevice.cs 文件。
- 3. 使用名为 MeasureMassDevice 的公共类替换 TODO 注释。
- 4. 修改 MeasureMassDevice 类声明以实现 IMeasuringDevice 接口。
- 5. 使用“实现接口”向导为 IMeasuringDevice 接口中的每个方法生成方法存根。
- 6. 将 DeviceControl 命名空间引入作用域。

MeasuringDevice 项目已包含对 DeviceController 项目的引用。该项目实现 DeviceController 类型，用于访问测量设备模拟器。

- 7. 在 Visual Studio 添加的方法存根之后，添加下表中显示的字段。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 8. 修改 measurementType 字段，使其成为常量，并将其初始化为 Device.Type.MASS。
- 9. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段作为参数传递给 StartDevice 方法。
- 10. 添加代码以调用 GetMeasurements 方法。该方法不采用任何参数且不返回值。您将在下一步中添加 GetMeasurements 方法。

- 11. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

注意：可用名为 Mod8GetMeasurementsMethod 的代码片段，您可以使用它来添加此方法。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
            controller.TakeMeasurement() : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];

            x++;
            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

这与您为 MeasureLengthDevice 类定义的方法相同。

- 12. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加仅在 controller 对象不为 null 时运行的条件代码块。

- 13. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。

- 14. 找到 GetRawData 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以返回 dataCaptured 数组。

- 15. 找到 MetricValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是公制单位，则返回 mostRecentMeasure 字段中的值。如果当前单位是英制单位，则返回将 mostRecentMeasure 字段乘以 0.4536 的结果。

- 16. 找到 ImperialValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是英制单位，则返回 mostRecentMeasure 字段中的值。如果当前单位是公制单位，则返回将 mostRecentMeasure 字段乘以 2.046 的结果。

- 17. 向类中添加一个构造函数，该构造函数采用 Units 参数，并将 unitsToUse 字段设置为此参数指定的值。

- 18. 生成解决方案并更正任何错误。

### 任务 3：更新测试 harness

本实验中的测试 harness 应用程序是您在练习 2 中使用的 WPF 应用程序的修改版本。它旨在测试 MeasureLengthDevice 和 MeasureMassDevice 类的功能。它不包含任何异常处理，以确保不会隐藏您开发的类引发的任何异常。

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 使用任务列表中的第一个 TODO 项（“使用新的 MeasureMassDevice 类实例化设备字段”）打开 MainWindow.xaml.cs 文件。

- 3. 在 createInstance_Click 方法中，将两个 TODO 注释替换为代码，以将设备字段实例化为 MeasureMassDevice 类的实例。必须使用 Units 枚举的适当成员作为 MeasureMassDevice 构造函数的参数。

- 4. 生成解决方案并更正任何错误。

### 任务 4：使用测试 harness 测试 MeasureMassDevice 类

- 1. 将 Exercise3TestHarness 项目设置为默认启动项目。

- 2. 启动 Exercise3TestHarness 应用程序。

- 3. 选择“Imperial”，选择“Mass Device”，然后单击“Create Instance”。此按钮运行您添加的用于实例化使用英制测量的设备字段的代码。

- 4. 单击“Start Collecting”。此按钮运行 MeasureMassDevice 对象的 StartCollecting 方法。

- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。

- 6. 单击“Get Metric Value”和“Get Imperial Value”。您应能看到最近生成的测量值的公制值和英制值。

- 7. 单击“Get Raw Data”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置）。

- 8. 单击“Stop Collecting”

- 9. 选择“Metric”，然后单击“Create Instance”。此操作将创建使用公制测量的设备模拟器的新实例。

- 10. 单击“Start Collecting”。此按钮启动新的设备对象。

- 11. 等待 10 秒。

- 12. 单击“Get Metric Value”和“Get Imperial Value”以显示设备获取的最新测量值的公制值和英制值。

- 13. 单击“Get Raw Data”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置）。

- 14. 单击“Stop Collecting”

- 15. 关闭 Exercise 3 Test Harness 窗口。

### 任务 5：创建 MeasureDataDevice 抽象类

您已开发两个类，MeasureLengthDevice 和 MeasureMassDevice。这些类的许多功能是共用的。此代码重复是不必要的，并且存在引入错误的风险。为减少所需代码量和引入错误的风险，您将创建一个将包含共用功能的抽象类。

- 1. 打开 MeasureDataDevice.cs 文件。

- 2. 删除 TODO 注释并添加名为 MeasureDataDevice 的抽象类。

- 3. 修改 MeasureDataDevice 类声明以实现 IMeasuringDevice 接口。




emulator reports measurements, they are added to this array. When the array is full, it wraps around and starts overwriting data, beginning with the oldest measurement.

- 7. 单击“获取公制值”和“获取英制值”。您应该能看到最近生成的测量值的公制值和英制值。请注意，自您单击“获取原始数据”按钮以来，可能已进行了新的测量。

- 8. 单击“获取原始数据”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 9. 单击“停止收集”。

- 10. 选择“公制”，然后单击“创建 MeasureLengthDevice 实例”。此操作将创建使用公制测量的设备模拟器的新实例。

- 11. 单击“开始收集”。此按钮启动新的设备对象。

- 12. 等待 10 秒。

- 13. 单击“获取公制值”和“获取英制值”以显示设备进行的最新测量的公制值和英制值。

- 14. 单击“获取原始数据”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 15. 单击“停止收集”。

- 16. 关闭“练习 2 测试 harness”窗口。

## 练习 3：创建抽象类

### 任务 1：打开启动项目

- • 打开 E:\Labfiles\Lab 8\Ex3\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 2 中的已完成接口和练习 3 的骨架代码：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，在“文件名”框中，移至 E:\LabFiles\Lab 8\Ex3\Starter 文件夹，单击 Module8.sln，然后单击“打开”。

### 任务 2：创建 MeasureMassDevice 类

- 1. 查看任务列表：

  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 MeasureMassDevice.cs 文件：

  在“解决方案资源管理器”中，双击 MeasureMassDevice.cs。

- 3. 使用名为 MeasureMassDevice 的公共类替换 TODO 注释。您的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public class MeasureMassDevice
    {
    }
}
```

- 4. 修改 MeasureMassDevice 类声明以实现 IMeasuringDevice 接口。您的代码应类似于以下代码示例。

```
public class MeasureMassDevice : IMeasuringDevice
{
}
```

- 5. 使用“实现接口向导”为 IMeasuringDevice 接口中的每个方法生成方法存根：

  右键单击 IMeasuringDevice，指向“实现接口”，然后单击“实现接口”。

- 6. 将 DeviceControl 命名空间引入作用域：

  在文件开头，在现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

The MeasuringDevice project already contains a reference to the DeviceController project. This project implements the DeviceController type, which provides access to the measuring device emulator.

- 7. 在 Visual Studio 添加的方法存根之后，添加以下表中显示的字段。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

Your code should resemble the following code example.

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

- 8. 修改 measurementType 字段，使其成为常量，并将其初始化为 DeviceType.MASS。

Your modified code should resemble the following code example.

```
private const DeviceType measurementType = DeviceType.MASS;
```

- 9. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段作为参数传递给 StartDevice 方法。

Your code should resemble the following code example.

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}
```

- 10. 添加代码以调用 GetMeasurements 方法。该方法不采用参数且不返回值。您将在下一步中添加 GetMeasurements 方法。您的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 11. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

Note: A code snippet is available, called **Mod8GetMeasurementsMethod**, that you can use to add this method.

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
            if (x == 10)
            {
                x = 0;
            }
        } });
}
```

- 若要使用 Mod8GetMeasurementsMethod 代码片段，请在 StartCollecting 方法的右大括号后立即添加一个空行，键入 Mod8GetMeasurementsMethod，然后按 TAB 键。

This is the same method that you defined for the MeasureLengthDevice class.

- 12. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加仅在 controller 对象不为 null 时运行的条件代码块。

Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
    }
}
```

- 13. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。

Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 14. 找到 GetRawData 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以返回 dataCaptured 数组。

Your code should resemble the following code example.

```
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 15. 找到 MetricValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是公制，则返回 **mostRecentMeasure** 字段的值。如果当前单位是英制，则返回将 **mostRecentMeasure** 字段乘以 0.4536 的结果。

Your code should resemble the following code example.

```
public decimal MetricValue()
{
    decimal metricMostRecentMeasure;
    if (unitsToUse == Units.Metric)
    {
        metricMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    }
    else
    {
        // Imperial measurements are in pounds.
        // Multiply imperial measurement by 0.4536 to convert from
        // pounds to kilograms.
        // Convert from an integer value to a decimal.
        decimal imperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 0.4536M;
        metricMostRecentMeasure =
            imperialValue * conversionFactor;
    }
    return metricMostRecentMeasure;
}
```

- 16. 找到 **ImperialValue** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。添加代码以检查当前单位，如果是英制，则返回 **mostRecentMeasure** 字段的值。如果当前单位是公制，则返回将 **mostRecentMeasure** 字段乘以 2.2046 的结果。

Your code should resemble the following code example.

```
public decimal ImperialValue()
{
    decimal imperialMostRecentMeasure;
    if (unitsToUse == Units.Imperial)
    {
        imperialMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
```


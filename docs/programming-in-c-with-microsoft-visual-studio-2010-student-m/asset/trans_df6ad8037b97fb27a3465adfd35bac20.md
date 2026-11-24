

请注意，测量数据默认记录到 E:\Labfiles\Lab 9\LogFile.txt 文件中。

- 3. 应用程序使用模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 使用记事本打开 E:\Labfiles\Lab 9 文件夹中的 LogFile.txt 文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 5. 查看 LogFile.txt 文件的内容。

文件为空。虽然应用程序已从模拟设备检索值并将其写入日志文件，但 TextWriter 对象会在内存中缓存数据，并在刷新或关闭时将其写入底层文件系统。当您关闭应用程序时，您处置了 TextWriter 对象，但未将其内存缓存刷新到日志文件，这就是文件为空的原因。

- 6. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 7. 再次运行 Exercise2 Test Harness 应用程序，单击“获取测量值”，然后等待数据出现：
  - a. 在 Visual Studio 中，在“调试”菜单上，单击“开始调试”。
  - b. 在 Exercise 2 窗口中，单击“获取测量值”。

- 8. 应用程序使用模拟设备的数据填充文本框后，再次单击“获取测量值”。

应用程序将引发未经处理的 IOException 异常。引发异常的原因是，每次单击“获取测量值”时，您都会创建 MeasureMassDevice 类的新实例。MeasureMassDevice 类的每个实例都会创建自己的 TextWriter 类实例来记录测量值。测试 harness 当前在“获取测量值”按钮运行的代码完成后不会处置 MeasureMassDevice 对象。这意味着该对象未关闭，因此保留对日志文件的锁定。当您尝试创建使用同一日志文件的 MeasureMassDevice 类的第二个实例时，该实例无法访问该文件，因为它仍由第一个实例使用。

- 9. 停止 Exercise 2 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 任务 3：修改测试 harness 以正确处置对象

- 1. 在 Visual Studio 中，打开 Exercise2 Test Harness 项目中的 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，展开 Exercise2 Test Harness 项目，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

- 2. 在 createInstance_Click 方法中，删除 MainWindow.xaml.cs 文件中的 TODO: Modify this method 注释。修改 createInstance_Click 方法，以确保在方法完成时使用 using 块处置 device 字段。

您的代码应类似于以下代码示例。

```
private void createInstance_Click(object sender, RoutedEventArgs e)
{
    using (MeasureMassDevice device =
        new MeasureMassDevice(Units.Metric,
        @"E:\LabFiles\Lab 9\LogFile.txt")
    {
        device.StartCollecting();
        loggingFileNameBox.Text = device.GetLoggingFile();
        System.Threading.Thread.Sleep(20000);
        metricValueBox.Text = device.MetricValue().ToString();
        imperialValueBox.Text = device.ImperialValue().ToString();
        rawDataValues.ItemsSource = device.GetRawData();
        device.StopCollecting();
    }
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：验证对象是否已正确处置

- 1. 运行 Exercise2 Test Harness 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 2. 单击“获取测量值”，然后等待数据出现。

- 3. 应用程序使用模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 打开记事本并检查日志文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 5. 查看日志文件的内容。
文件现在包含窗体上显示的值以及打开和关闭文件时生成的状态消息。当“获取测量值”按钮的代码完成时，它现在会处置 MeasureMassDevice 实例，这会强制 TextWriter 对象将其内存缓存刷新到文件，然后关闭 TextWriter。

- 6. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 7. 再次运行 Exercise2 Test Harness 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 8. 单击“获取测量值”，然后等待数据出现。

- 9. 在 Exercise 2 窗口中，再次单击“获取测量值”。应用程序将再暂停 20 秒。
这次，应用程序不会引发异常。这是因为每次单击“获取测量值”时，资源都会被正确处置。当您关闭 TextWriter 对象时，您会释放对文件的锁定，TextWriter 类的新实例现在可以使用同一日志文件而不会引发异常。

- 10. 打开记事本并检查日志文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 11. 查看日志文件的内容。
文件包含窗体上显示的最新值。

- 12. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 13. 关闭 Exercise 2 窗口。

- 14. 关闭 Visual Studio：
  - 在“文件”菜单上，单击“退出”。

## 封装数据和定义重载运算符

### 实验室 A：创建和使用属性

## 练习 1：在接口中定义属性

## 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”列表中，选择 Visual C#。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 10\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module10 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

## 任务 2：向 IMeasuringDeviceWithProperties 接口添加属性

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 打开 IMeasuringDeviceWithProperties.cs 文件：
  - 在“解决方案资源管理器”中，双击 IMeasuringDeviceWithProperties.cs。

- 3. 删除注释 TODO: Add properties to the interface.：
  - 删除以下代码行。

```
// TODO: Add properties to the interface.
```

- 4. 向接口添加一个名为 UnitsToUse 的 Units 类型的只读属性。您的代码应类似于以下代码示例。

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
}
```

- 5. 向接口添加一个名为 DataCaptured 的 int[] 类型的只读属性。您的代码应类似于以下代码示例。

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
    int[] DataCaptured { get; }
}
```

- 6. 向接口添加一个名为 MostRecentMeasure 的 int 类型的只读属性。您的代码应类似于以下代码示例。


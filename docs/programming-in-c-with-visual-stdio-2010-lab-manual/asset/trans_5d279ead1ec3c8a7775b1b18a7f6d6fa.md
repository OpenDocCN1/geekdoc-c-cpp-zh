

## 实验环境设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名: Student

- 密码: Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_153_0.png)

Fabrikam, Inc. 生产的测量设备系列的第一个版本将数据记录到设备上的本地循环缓冲区，该缓冲区通过数组实现。但是，此数组具有固定的有限大小。如果用户不足够频繁地从设备检索数据，则测量值将被覆盖和丢失。您已被要求开发驱动这些设备增强版本的软件。新版本支持将数据记录到文件和内存中的缓冲区。这应可防止数据丢失。

## 练习 1: 实现 IDisposable 接口

### 场景

在此练习中，您将创建一个名为 **ILoggingMeasuringDevice** 的新接口，该接口扩展 **IMeasuringDevice** 接口并添加以下方法：

- GetLoggingFile。此方法将返回设备记录数据到的文件的名称。

您将修改 **MeasureDataDevice** 抽象类并添加以下私有字段：

- loggingFileName。此字段将包含设备将记录数据到的文件的名称。

您将在抽象类中实现 GetLoggingFile 方法以返回 loggingFileName 字段中的文件名。

在抽象类的 StartCollecting 方法中，您将添加代码以打开文件并在将测量值写入缓冲区时记录它们。在 StopCollecting 方法中，您将添加代码以关闭文件。

然后，您将扩展抽象类以实现 IDisposable 接口。在 Dispose 方法中，您将添加代码以确保在销毁对象时正确关闭文件并将其内容刷新到磁盘。

您将修改继承自 MeasureDataDevice 抽象类的 MeasureMassDevice 类的构造函数，并包含一个参数，该参数使应用程序能够指定文件名。构造函数将使用此文件名来填充 loggingFileName 字段。

此练习的主要任务如下：

- 1. 打开启动项目。
- 2. 创建 ILoggingMeasuringDevice 接口。
- 3. 修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口。
- 4. 修改 MeasureDataDevice 类以实现 IDisposable 接口。
- 5. 修改 MeasureMassDevice 类以使用日志记录。

## 任务 1: 打开启动项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 9\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 9\Ex1\Starter 文件夹中的 Module9 解决方案。

## 任务 2: 创建 ILoggingMeasuringDevice 接口

在此任务中，您将开发 ILoggingMeasuringDevice 接口。您将开发此新接口，它继承自现有的 IMeasuringDevice 接口，而不是编辑现有接口，以确保与现有代码的兼容性。

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 ILoggingMeasuringDevice.cs 文件。
- 3. 删除 TODO 注释并声明名为 ILoggingMeasuringDevice 的接口。该接口必须可从不同程序集中的代码访问。
- 4. 修改接口以继承自 IMeasuringDevice 接口。
- 5. 向接口添加名为 GetLoggingFile 的方法，该方法返回字符串值。该方法不应采用任何参数。此方法的目的是返回设备使用的日志文件的文件名。添加一个 XML 注释来总结方法的用途。
- 6. 生成解决方案并更正任何错误。

## 任务 3: 修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口

在此任务中，您将修改现有的 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口。您将添加代码以启用日志记录并修改现有方法以使用日志记录功能。

- 1. 打开 MeasureDataDevice.cs 文件。
- 2. 删除 MeasureDataDevice 类上方的注释 TODO: Modify this class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface。修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口，而不是 IMeasuringDevice 接口。
- 3. 在任务列表中，找到注释 TODO: Add fields necessary to support logging。双击此项以转到 MeasureDataDevice.cs 文件中的相关行。
- 4. 删除 TODO 注释并添加名为 loggingFileName 的字符串字段。此字段必须可从此类继承的类访问。此字段将存储日志文件的文件名和路径。
- 5. 添加名为 loggingFileWriter 的 TextWriter 字段。此字段应仅可从此类中的代码访问。您将使用此对象向文件写入内容。

- 6. 在任务列表中，找到注释 TODO: Add methods to implement the ILoggingMeasuringDevice interface。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 7. 删除 TODO 注释并添加 ILoggingMeasuringDevice 接口中定义的 GetLoggingFile 方法。该方法不应采用任何参数并返回 loggingFileName 字段中的值。

- 8. 在任务列表中，找到注释 TODO: Add code to open a logging file and write an initial entry。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 9. 删除 TODO 注释并添加以下代码以实例化 loggingFileWriter 字段。您可以手动键入此代码，也可以使用 Mod9InstantiateLoggingFileWriter 代码片段。

```
// New code to check the logging file is not already open.
// If it is already open then write a log message.
// If not, open the logging file.
// If (loggingFileWriter == null)
{
    // Check if the logging file exists - if not create it.
    if (!(File.Exists(loggingFileName)))
    {
        loggingFileWriter = File.CreateText(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Created");
        loggingFileWriter.WriteLine("Collecting Started");
    }
    else
    {
        loggingFileWriter = new StreamWriter(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Opened");
        loggingFileWriter.WriteLine("Collecting Started");
    }
}
else
{
    loggingFileWriter.WriteLine
    ("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
}
```

该代码检查 loggingFileWriter 对象是否已实例化。如果未实例化，则代码通过检查 loggingFileName 字段指定的文件是否已存在来实例化它。如果文件存在，则代码打开该文件；如果不存在，则代码创建一个新文件。

- 10. 在任务列表中，找到注释 TODO: Add code to write a message to the log file。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 11. 删除 TODO 注释并添加代码以向日志文件写入消息。您的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

- 12. 在任务列表中，找到注释 TODO: Add code to log each time a measurement is taken。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 13. 删除 TODO 注释并添加代码以向日志文件写入消息。您的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

- 14. 生成解决方案并更正任何错误。

## 任务 4: 修改 MeasureDataDevice 类以实现 IDisposable 接口

在此任务中，您将修改现有的 MeasureDataDevice 类以实现 IDisposable 接口。您将添加代码以确保在 MeasureDataDevice 类的实例被释放时，用于向日志文件写入消息的 TextWriter 对象被正确关闭。

- 1. 在 MeasureDataDevice 类顶部，删除注释 TODO: Modify this class to implement the IDisposable interface，然后修改 MeasureDataDevice 类以实现 IDisposable 接口，同时还要实现 ILoggingMeasuringDevice 接口。

- 2. 使用“实现接口”向导为 IDisposable 接口中的每个方法生成方法存根。

- 3. 移动到 MeasureDataDevice 类的末尾。在向导添加的 Dispose 方法之后，添加一个重载的虚拟 void Dispose 方法，该方法实现释放模式。此方法应采用名为 disposing 的布尔参数并执行以下任务：

- a. 检查 disposing 参数是否设置为 true。如果不是，则在不释放任何内容的情况下完成。

- b. 如果 loggingFileWriter 对象不为 null，则向日志文件写入消息 "Object disposed"，刷新 loggingFileWriter 对象的内容，关闭它，并将 loggingFileWriter 变量设置为 null。


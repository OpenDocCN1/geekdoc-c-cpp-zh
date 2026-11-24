

- 11. 取消注释文件中其余的代码。

注意，代码尝试将 James 的工资设置为负值。提醒学生，该属性阻止了负值。

- 12. 以非调试模式运行应用程序。

- 13. 当应用程序暂停时，强调应用程序已按预期工作，并且两名员工的详细信息显示正确，然后按 ENTER。

- 14. 当应用程序暂停时，强调应用程序已按预期工作，并且 James 的工资已被设置为 0 而不是负值，然后按 ENTER。

- 15. 关闭 Visual Studio。

**问题：** 如果在构造函数中设置了属性，并在实例化对象时使用命名属性设置同一属性，哪个优先级更高：构造函数中的值还是命名属性？

## 实验 A：创建和使用属性

- 练习 1：在接口中定义属性
- 练习 2：在类中实现属性
- 练习 3：使用类公开的属性

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：25 分钟

## 目标

完成本实验后，您将能够：

- 在接口中定义属性。
- 在类中实现属性。
- 使用类公开的属性。

## 简介

在本实验中，您将在接口中定义属性，然后在类中实现这些属性。您还将使用测试应用程序验证属性是否按预期工作。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_33_0.png)

您被要求增强由 Fabrikam, Inc. 生产的多种科学设备驱动软件的功能。

之前实验中开发的测量设备软件必须通过使用属性来改进和简化，以便对 MeasureDataDevice 抽象类的私有数据成员提供受控访问。这样一来，其他开发人员可以编写软件以多种方式操作这些设备公开的数据。因此，这些开发人员将不再受该类当前提供的有限访问方法的限制。

在本实验中，您将修改 IMeasuringDevice 接口并添加以下属性：

- UnitsToUse：基于 Units 枚举的只读属性，公开 unitsToUse 字段。
- DataCaptured：公开 dataCaptured 字段的只读整数数组属性。
- MostRecentMeasure：公开 mostRecentMeasure 字段的只读整数属性。

- LoggingFileName：公开 loggingFileName 字段的读/写字符串属性。

您将保留 IMeasuringDevice 接口中的现有方法不变，因为更新后的软件必须支持仍然使用这些方法的旧应用程序。

您将修改之前实验中的 MeasureDataDevice 抽象类并实现这些属性。LoggingFileName 属性的 set 访问器将关闭现有的日志文件（如果已打开），然后使用指定名称打开一个新文件。其余属性将简单地返回基础字段的值。您将使用 MeasureMassDevice 类测试新功能。

## 练习 1：在接口中定义属性

### 场景

在本练习中，您将定义一个名为 IMeasuringDeviceWithProperties 的接口，包含以下公共属性：

- UnitsToUse。此只读属性将返回模拟设备使用的单位。
- DataCaptured。此只读属性将返回测量设备捕获的所有最近数据的副本。
- MostRecentMeasure。此只读属性将返回设备进行的最近一次测量。
- LoggingFileName。此读/写属性将返回并更新设备使用的日志文件的名称。

IMeasuringDeviceWithProperties 接口将继承自 IMeasuringDevice 接口；实现新接口的类始终需要实现 IMeasuringDevice 接口。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 IMeasuringDeviceWithProperties 接口添加属性。

## 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module 10 解决方案。

## 任务 2：向 IMeasuringDeviceWithProperties 接口添加属性

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 IMeasuringDeviceWithProperties.cs 文件。
- 3. 删除注释 TODO：向接口添加属性。
- 4. 向接口添加一个名为 UnitsToUse 且类型为 Units 的只读属性。
- 5. 向接口添加一个名为 DataCaptured 且类型为 int[] 的只读属性。
- 6. 向接口添加一个名为 MostRecentMeasure 且类型为 int 的只读属性。
- 7. 向接口添加一个名为 LoggingFileName 且类型为 string 的读/写属性。
- 8. 生成解决方案并更正任何错误。

## 练习 2：在类中实现属性

### 场景

在本练习中，您将修改现有的 MeasureDataDevice 类（当前实现 IMeasuringDevice 接口）以实现 IMeasuringDeviceWithProperties 接口。在实现 LoggingFileName 属性时，您将在 set 访问器中实现逻辑，以检查日志文件是否打开，如果已打开，则关闭文件并使用更新后的名称打开一个新日志文件。

本练习的主要任务如下：

- 1. 打开入门项目。

- 2. 更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

## 任务 1：打开入门项目

注意：仅在您无法完成练习 1 时才执行此任务。如果您已成功定义 IMeasuringDeviceWithProperties 接口，请直接继续执行任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

打开 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹中的 Module 10 解决方案。此解决方案包含 IMeasuringDeviceWithProperties 接口的已完成版本。

## 任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 MeasureDataDevice.cs 文件。

- 3. 删除注释 TODO：实现 IMeasuringDeviceWithProperties 接口。

- 4. 修改类声明以实现 IMeasuringDeviceWithProperties 接口，而不是 ILoggingMeasuringDevice 接口。

IMeasuringDeviceWithProperties 接口继承自 ILoggingMeasuringDevice 接口，因此修改声明不会破坏与现有应用程序的兼容性；该类仍可以转换为 ILoggingMeasuringDevice 接口的实例。

- 5. 删除注释 TODO：添加 IMeasuringDeviceWithProperties 接口指定的属性。

您将在下一步中使用“实现接口”向导添加属性。

- 6. 使用“实现接口”向导为 IMeasuringDeviceWithProperties 接口中的每个方法生成方法存根。

- 7. 找到 **UnitsToUse** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **UnitsToUse** 属性的 **get** 访问器添加代码以返回 **unitsToUse** 字段。

- 8. 找到 **DataCaptured** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **DataCaptured** 属性的 **get** 访问器添加代码以返回 **dataCaptured** 字段。

- 9. 找到 **MostRecentMeasure** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **MostRecentMeasure** 属性的 **get** 访问器添加代码以返回 **mostRecentMeasure** 字段。

- 10. 找到 **LoggingFileName** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **LoggingFileName** 属性的 **get** 访问器添加代码以返回 **loggingFileName** 字段。

- 11. 按以下代码示例所示修改 **LoggingFileName** 属性的 set 访问器。

**注意：** 有一个名为 Mod10LoggingFileNamePropertySetAccessor 的代码片段可用，您可以使用它来添加此代码。

```
if (loggingFileWriter == null)
{
    // If the file has not been opened, simply update the file name.
    loggingFileName = value;
}
else
{
    // If the file has been opened, close the current file first,
    // and then update the file name and open the new file.
    loggingFileWriter.WriteLine("Log File Changed:");
    loggingFileWriter.WriteLine("New Log File: {0}", value);
    loggingFileWriter.Close();

    // Now update the logging file and open the new file.
    loggingFileName = value;

    // Check whether the logging file exists-if not, create it.
    if (!File.Exists(loggingFileName))
    {
        loggingFileWriter = File.CreateText(loggingFileName);
}
```


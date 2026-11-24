

- 1. 将测试 harness 添加到解决方案中。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹中。

- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目。

### Task 2: 更新测试 harness

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 查看测试应用程序的用户界面。

测试 harness 应用程序包括功能，使您能够测试在上一练习中开发的属性。**开始收集** 按钮创建 **MeasureMassDevice** 对象的新实例，并开始从模拟设备收集测量值。该应用程序包括显示应用程序输出的文本框。它还包括 **更新** 按钮，使您能够更新日志文件的文件名。最后，测试 harness 包括一个按钮，用于停止从模拟设备收集测量值并释放该对象。

- 3. 打开 MainWindow.xaml.cs 文件。

> 注意：在以下步骤中，您将把值存储在 WPF 窗口中 **TextBox** 控件的 **文本** 属性中。这是一个 **字符串** 属性。在某些步骤中，您可能需要调用 **ToString** 方法将属性转换为 **字符串**。

- 4. 删除注释 TODO: 添加代码以将 unitsBox 设置为当前单元。

- 5. 找到以下代码行。

```
unitsBox.Text = "";
```

- 6. 更新您在上一步中找到的代码，以将 unitsBox 对象的 **文本** 属性设置为 device 对象的 UnitsToUse 属性。

- 7. 删除注释 TODO: 添加代码以将 mostRecentMeasureBox 设置为来自 device 的值。

- 8. 找到以下代码行。

```
mostRecentMeasureBox.Text = "";
```

- 9. 更新您在上一步中找到的代码，以将 **mostRecentMeasureBox** 对象的 **文本** 属性设置为 device 对象的 **最近测量** 属性。

- 10. 删除注释 TODO: 更新以使用 **日志文件名** 属性。

- 11. 找到以下代码行。

```
loggingFileNameBox.Text = device.GetLoggingFile().Replace(labFolder, "");
```

- 12. 更新您在上一步中找到的代码，以将 **loggingFileNameBox** 对象的 **文本** 属性设置为 device 对象的 **日志文件名** 属性。您的代码应以与正在更新的代码相同的方式调用 **字符串** 类的 **Replace** 方法。

- 13. 删除注释 TODO: 更新以使用 **已捕获的数据** 属性。

- 14. 找到以下代码行。

```
rawDataValues.ItemsSource = device.GetRawData();
```

- 15. 更新您在上一步中找到的代码，以将 **rawDataValues** 对象的 **项源** 属性设置为 device 对象的 **已捕获的数据** 属性。

- 16. 在 **updateButton_Click** 方法中，删除注释 TODO: 添加代码以更新 device 的日志文件名属性，并添加代码将 device 对象的 **日志文件名** 属性设置为 **labFolder** 字段与 **loggingFileNameBox** 框的 **文本** 属性的连接。

- 17. 生成解决方案并更正任何错误。

### ▶ Task 3: 使用测试 harness 测试属性

- 1. 启动 Exercise3TestHarness 应用程序。

- 2. 单击 **开始收集**。此操作会导致应用程序暂停 10 秒，同时生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。

- 3. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证默认日志文件 LogFile.txt 已被创建。

- 4. 返回到 Exercise3TestHarness 窗口。至少再等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

- 5. 将日志文件更改为 **LogFile2.txt**，然后单击 **更新**。

**更新** 按钮调用您添加的代码以设置 device 的 **日志文件名** 属性；因为设备正在运行，因此正在将值记录到日志文件，该代码将关闭当前日志文件并打开一个您指定名称的新文件。

- 6. 至少等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

- 7. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证新日志文件 LogFile2.txt 已被创建。

- 8. 返回到 Exercise3TestHarness 窗口，然后单击 **停止收集 / 释放对象**。

- 9. 关闭 Exercise3TestHarness 窗口。

- 10. 关闭 Visual Studio。

- 11. 使用记事本，打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile.txt 文件。

- 12. 查看 LogFile.txt 文件的内容。

该文件包括测试 harness 中最初显示的值以及一些未显示的值。然后该文件指示日志文件已更改，并给出新日志文件的名称。

- 13. 打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile2.txt 文件。

- 14. 查看 LogFile2.txt 文件的内容。

该文件指示日志文件已成功更改。然后该文件包括日志文件更改后采集的任何测量值，最后指示采集已停止且对象已被释放。

- 15. 关闭记事本。

## Lab B: 创建和使用索引器

- 练习 1: 实现索引器以访问控制寄存器中的位
- 练习 2: 使用类公开的索引器

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：25 分钟**

### 目标

完成本实验后，您将能够：

- 实现索引器以提供对类中项的访问。
- 使用索引器查询和修改数据。

### 简介

在本实验中，您将向类添加一个索引器。然后，您将使用测试应用程序验证索引器是否正确运行。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名: Student
  - 密码: Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_176_0.png)

驱动某些设备的软件提供对这些设备内部使用的控制寄存器的访问。您之前已了解如何通过将寄存器中保存的整数数据转换为二进制字符串来显示这些寄存器中的数据。现在，您被要求提供对寄存器中各个位的读/写访问。

在本实验中，您将定义一个名为 ControlRegister 的新结构，它包含以下成员：

- registerData: 表示控制寄存器值的私有整数字段。
- RegisterData: 公开 registerData 字段的读/写属性。
- 一个索引器，它通过使用类似数组的表示法提供对 registerData 字段中各个位的读/写访问。例如，如果 DeviceRegister 是 ControlRegister 结构的实例，则语句 DeviceRegister[2] = 1 将 registerData 字段的位 2 设置为值 1，语句 x = DeviceRegister[3] 将返回 registerData 字段中位 3 的值。索引器必须确保分配的所有值均为 0 或 1。

在本实验中，您将使用二进制运算符来访问控制寄存器中的位。您将使用左移运算符 (<<)、右移运算符 (>>)、NOT 运算符 (~)、AND 运算符 (&) 和 OR 运算符 (|)。

以下代码示例展示了如何使用 AND 运算符和左移运算符来检查控制寄存器中的第五位是 0 还是 1。

```
registerData & (1 << index)
If registerData = 3 and index = 5:
1
1 << 5 : 0 0 0 0 0 0 0 1
registerData : 0 0 0 1 1 0 0 0
registerData : 0 0 0 0 0 0 1 1
registerData & (1 << 5) : 0 0 0 0 0 0 0 0
```

结果为 0，因此该位为 0。如果寄存器中的第五位为 1，则结果将是非 0 值。

### 练习 1: 实现索引器以访问控制寄存器中的位

### 场景

在本练习中，您将向表示控制寄存器的 ControlRegister 类添加一个索引器。该类将在整数字段中存储控制寄存器的值，您将使用二进制运算符来检索和更新寄存器中的位。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 ControlRegister 类添加一个索引器。

### Task 1: 打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。


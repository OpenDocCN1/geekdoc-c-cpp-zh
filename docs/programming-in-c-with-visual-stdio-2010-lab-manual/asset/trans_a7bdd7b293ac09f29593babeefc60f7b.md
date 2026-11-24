

### 任务 3：使用测试 harness 测试属性

- 1. 启动 Exercise3TestHarness 应用程序：
  - 在“调试”菜单上，单击“不启动调试”。

- 2. 单击“开始收集”。此操作会导致应用程序暂停 10 秒，期间生成一些测量数据并显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。

- 3. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证默认日志文件 LogFile.txt 是否已创建：
  - a. 在任务栏上，单击 Windows 资源管理器图标。
  - b. 在 Windows 资源管理器中，移动到 E:\Labfiles\Lab 10\Lab A 文件夹。

- 4. 返回到 Exercise3TestHarness 窗口。至少再等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

- 5. 将日志文件更改为 LogFile2.txt，然后单击“更新”：
  - 在“日志文件”框中，键入 LogFile2.txt，然后单击“更新”。

  “更新”按钮会调用你添加的代码，用于设置设备的 LoggingFileName 属性；因为设备正在运行，因此正在向日志文件记录值，该代码将关闭当前日志文件并打开一个新文件，其名称为你指定的名称。

- 6. 至少等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

- 7. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证新日志文件 LogFile2.txt 是否已创建。

- 8. 返回到 Exercise3TestHarness 窗口，然后单击“停止收集 / 释放对象”。

- 9. 关闭 Exercise3TestHarness 窗口。

- 10. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

- 11. 使用记事本，打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile.txt 文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，单击 LogFile.txt，然后单击“打开”。

### 12. 查看 LogFile.txt 文件的内容。

该文件包括测试 harness 中最初显示的值以及一些未显示的值。然后，该文件指示日志文件已更改，并给出新日志文件的名称。

### 13. 打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile2.txt 文件：

- a. 在“文件”菜单上，单击“打开”。
- b. 在“打开”对话框中，在“文件名”框中，单击 LogFile2.txt，然后单击“打开”。

### 14. 查看 LogFile2.txt 文件的内容。

该文件指示日志文件已成功更改。然后，该文件包括日志文件更改后进行的任何测量，最后指示收集已停止且对象已被释放。

### 15. 关闭记事本：

- 在“文件”菜单上，单击“退出”。

## 实验 B：创建和使用索引器

### 练习 1：实现用于访问控制寄存器中位的索引器

### 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。

- 3. 打开 E:\Labfiles\Lab 10\Lab B\Ex1\Starter 文件夹中的 Module10 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 10\Lab B\Ex1\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：向 ControlRegister 类添加索引器

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示的是“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 ControlRegister.cs 文件：
  - 在“解决方案资源管理器”中，双击 ControlRegister.cs。

- 3. 删除注释 TODO: Add an indexer to enable access to individual bits in the control register，并向类添加一个公共索引器。索引器应接受名为 index 的 int 参数并返回一个 int。

你的代码应类似于以下代码示例。

```
public int this[int index]
{
}
```

- 4. 向索引器添加 get 访问器。在 get 访问器中，添加代码以确定 registerData 对象中由 index 参数指定的位是设置为 1 还是 0，并返回该位的值。

提示：使用逻辑 AND 运算符 (&) 和左移运算符 (<<) 来确定将 registerData 对象中的值左移 index 对象的值后的结果是否为零或非零。如果结果为零，则返回 0；否则，返回 1。你可以使用以下代码示例来协助完成此步骤。

```
// Incomplete-Use this as part of your solution.
// (registerData & (1 << index)) != 0
```

你的代码应类似于以下代码示例。

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
}
```

- 5. 向索引器添加 set 访问器。在 set 访问器中，添加代码以验证指定的参数是 1 或 0。如果不是这些值之一，则引发带有消息“Argument must be 1 or 0”的 ArgumentException 异常。

你的代码应类似于以下代码示例。

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
    set
    {
        if (value != 0 && value != 1)
        {
            throw new ArgumentException("Argument must be 1 or 0");
        }
    }
}
```

- 6. 在 set 访问器中，如果 value 为 1，则添加代码以将 registerData 字段中由 index 对象指定的位设置为 1；否则，将此位设置为 0。

提示：使用复合赋值运算符 |= 和 &= 将整数值中的指定位设置为 1 或 0。使用表达式 (1 << index) 来确定要在整数值中设置的哪一位。

你的代码应类似于以下代码示例。

```csharp
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
    set
    {
        if (value != 0 && value != 1)
        {
            throw new ArgumentException("Argument must be 1 or 0");
        }

        if (value == 1)
            registerData |= (1 << index);
        else
            registerData &= ~(1 << index);
    }
}
```

- 7. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 练习 2：使用类公开的索引器

### 任务 1：向解决方案添加测试 harness

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试你已向其添加索引器的 ControlRegister 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 向解决方案添加测试 harness。测试 harness 是一个名为 Exercise2TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab B\Ex2\Starter\Exercise2TestHarness 文件夹。
  - a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。
  - b. 在“添加现有项目”对话框中，移动到 E:\Labfiles\Lab 10\Lab B\Ex2\Starter\Exercise2TestHarness 文件夹，单击 Exercise2TestHarness 项目文件，然后单击“打开”。

- 2. 将 Exercise2TestHarness 项目设置为解决方案的启动项目：
  - 在“解决方案资源管理器”中，右键单击 Exercise2TestHarness，然后单击“设置为启动项目”。

### 任务 2：更新测试 harness

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示的是“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 Program.cs 文件：
  - 在“解决方案资源管理器”中，双击 Program.cs。

- 3. 删除 TODO 注释：
  - 删除以下代码行。

```
// TODO: Add code to test the ControlRegister class and indexer.
```

- 4. 添加代码以创建名为 register 的 ControlRegister 类的新实例。你的代码应类似于以下代码示例。

```
ControlRegister register = new ControlRegister();
```

- 5. 添加代码以将 register 对象的 RegisterData 属性设置为 8。你的代码应类似于以下代码示例。

```
ControlRegister register = new ControlRegister();
register.RegisterData = 8;
```


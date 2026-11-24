# Visual Studio 2010 C# 编程实验手册









## 实验：介绍 C# 和 .NET Framework

- 练习 1：构建简单的控制台应用程序
- 练习 2：构建 WPF 应用程序
- 练习 3：验证应用程序
- 练习 4：为应用程序生成文档

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，您将能够：

- 使用 Visual Studio 2010 和 C# 4.0 创建、生成和运行简单的控制台应用程序。
- 使用 Visual Studio 2010 创建、生成和运行基本的 WPF 应用程序。
- 使用 Visual Studio 2010 调试器设置断点、逐行执行代码并检查变量的值。
- 为应用程序生成文档。

### 简介

在本实验中，您将创建简单的控制台和 WPF 解决方案，以开始使用 Visual Studio 2010 和 C#。您还将配置项目、使用代码编辑功能并创建注释。您将熟悉调试器界面。您将编译、运行程序，并使用调试器逐行执行程序。最后，您将为应用程序生成文档。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名: Student
  - 密码: Pa$$w0rd

注：本课程实验的逐步说明可在提供的实验答案键中找到。虚拟机上每个实验练习的 Labfiles 文件夹下的 Solution 文件夹中提供了可运行的完整代码。

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_5_0.png)

Fabrikam, Inc. 生产一系列高灵敏度测量设备，可重复测量对象并捕获数据。您被要求编写一个 C# 应用程序，读取测量设备生成的一小组输入数据，格式化这些数据以使其更易读，然后显示格式化后的结果。

数据由文本数据组成，包含表示对象位置的 x 坐标和 y 坐标的数字对。每行文本包含一组坐标。以下代码示例类似于典型的数据集。

```
23.8976,12.3218
25.7639,11.9463
24.8293,12.2134
```

您被要求按以下代码示例格式化数据。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.2134
```

## 练习 1：构建简单的控制台应用程序

在本练习中，您将最初使用控制台 I/O 构建和测试应用程序。然后，您将使用 I/O 重定向运行应用程序，使用文件中保存的数据，并验证结果是否符合预期。

### 场景

作为原型，您决定实现一个控制台应用程序，从键盘读取输入并对其进行格式化。当您确信代码正常工作后，将运行代码并将输入重定向到包含要格式化数据的文件中。

本练习的主要任务如下：

- 1. 创建新的控制台应用程序项目。
- 2. 添加代码以读取用户输入并将输出写入控制台。
- 3. 修改程序以读取并回显文本，直到检测到文件末尾。
- 4. 添加代码以格式化数据并显示它。
- 5. 使用数据文件测试应用程序。

### 任务 1：创建新的控制台应用程序项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 计算机。
- 2. 打开 Visual Studio 2010。
- 3. 在 E:\Labfiles\Lab 1\Ex1\Starter 文件夹中创建名为 ConsoleApplication 的新控制台应用程序项目。

### 任务 2：添加代码以读取用户输入并将输出写入控制台

- 1. 在 Main 方法中，添加以下代码示例中以粗体显示的语句，这些语句从键盘读取一行文本并将其存储在名为 line 的字符串变量中。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;
    // Read a line of text from the keyboard
    line = Console.ReadLine();
}
```

此代码使用 Console.ReadLine 方法读取输入，并为每行代码包含指示其用途的注释。

- 2. 添加以下代码示例中以粗体显示的语句和注释，这些语句和注释使用 Console.WriteLine 方法将文本回显到控制台。

```
static void Main(string[] args)
{
// Buffer to hold a line as it is read in
string line;
// Read a line of text from the keyboard
line = Console.ReadLine();
// Write the results out to the console window
Console.WriteLine(line);
}
```

- 3. 生成应用程序。

- 4. 运行应用程序并验证其按预期工作。您应该能够输入一行文本，并看到该行回显到控制台。

### 任务 3：修改程序以读取并回显文本，直到检测到文件末尾

- 1. 在 Main 方法中，修改以下代码示例中以粗体显示的语句和注释，这些语句和注释从键盘读取一行文本。

```
static void Main(string[] args)
{
// Buffer to hold a line as it is read in
string line;
// Loop until no more input (Ctrl-Z in a console, or end-of-file)
while ((line = Console.ReadLine()) != null)
{
```



}
// Write the results out to the console window
// Console.WriteLine(line);
}

此代码将语句纳入 **while** 循环中，该循环会反复从键盘读取文本，直到 `Console.ReadLine` 方法返回 null 值（当 `Console.ReadLine` 方法检测到文件末尾，或用户键入 CTRL+Z 时会发生这种情况）。

- 2. 将 `Console.WriteLine` 语句移到以下代码示例中以粗体显示的 **while** 循环体内。此语句会回显用户输入的每一行文本。

```csharp
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

- 3. 生成应用程序。

- 4. 运行应用程序并验证其是否按预期工作。您应该能够反复输入文本行，并在控制台中看到这些行被回显。只有在按下 CTRL+Z 时，应用程序才会停止。

### 任务 4：添加代码以格式化数据并显示它

- 1. 在以下代码示例中，将以粗体显示的语句和注释添加到 **while** 循环体的 `Console.WriteLine` 语句之前。

```csharp
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(",", " y:");
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

此代码将从键盘读取的输入中逗号字符 "," 的每个出现替换为文本 " y:"。它使用 line 字符串变量的 Replace 方法。然后代码将结果重新赋值给 line 变量。

- 2. 将以下代码示例中以粗体显示的语句添加到 while 循环体中的代码中。

```csharp
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(",", " y:");
        line = "x:" + line;

        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

此代码在 Console.WriteLine 语句之前使用字符串连接运算符 + 向 line 变量添加前缀 "x:"。然后代码将结果重新赋值给 line 变量。

- 3. 生成应用程序。

- 4. 运行应用程序并验证其是否按预期工作。

应用程序期望的输入如下代码示例所示。

```
23.54367, 25.6789
```

您的代码应将输出格式化为如下代码示例所示。

```
x:23.54367 y:25.6789
```

### 任务 5：使用数据文件测试应用程序

- 1. 执行以下步骤，将包含示例数据的 DataFile.txt 文件添加到项目中。该文件位于 E:\Labfiles\Lab 1\Ex1\Starter 文件夹中。这些步骤指定，在生成项目时，应将该文件复制到存放已编译应用程序的文件夹：
  - a. 在“解决方案资源管理器”中，右键单击 ConsoleApplication 项目，指向“添加”，然后单击“现有项”。
  - b. 在“添加现有项 – ConsoleApplication”对话框中，移至 E:\Labfiles\Lab 1\Ex1\Starter 文件夹，在“文件名”文本框旁边的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。
  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为 None，然后将“复制到输出目录”属性更改为“始终复制”。

- 2. 重新生成应用程序。

- 3. 打开 Visual Studio 命令提示符窗口，然后移至 E:\Labfiles\Lab 1\Ex1\Starter\ConsoleApplication\bin\Debug 文件夹。

- 4. 运行 ConsoleApplication 应用程序，并将输入重定向为来自 DataFile.txt。

验证生成的输出如下代码示例所示。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.21334
```

在命令提示符窗口中，键入以下代码示例中的命令。

```
ConsoleApplication < DataFile.txt
```

- 5. 关闭命令提示符窗口，然后返回到 Visual Studio。

- 6. 修改项目属性，以在使用 Visual Studio 运行项目时将输入从 DataFile.txt 文件重定向。

- 7. 从 Visual Studio 在调试模式下运行应用程序。

应用程序将运行，但在生成输出后控制台窗口会立即关闭。这是因为仅在不调试的情况下运行程序时，Visual Studio 才会提示用户关闭控制台窗口。在调试模式下运行程序时，Visual Studio 会在程序结束后立即自动关闭控制台窗口。

- 8. 在 **Main** 方法末尾的右大括号上设置断点。

- 9. 再次在调试模式下运行应用程序。验证生成的输出与程序从命令行运行时生成的输出相同。

## 练习 2：生成 WPF 应用程序

在本练习中，您将生成一个简单的 WPF 应用程序，该应用程序提供与您在练习 1 中开发的控制台应用程序类似的功能。您将最初通过提供用户可键入数据的字段来测试显示格式。当您确信显示格式正确后，将修改应用程序以从控制台读取输入，并修改应用程序的调试属性，以将此输入重定向为来自与之前相同的文件。

### 场景

有人要求您更改应用程序，以更有用的方式生成数据。该应用程序应执行与控制台应用程序相同的任务，只不过输出显示在 WPF 窗口中。

本练习的主要任务如下：

- 1. 创建新的 WPF 应用程序项目。
- 2. 创建用户界面。
- 3. 添加代码以格式化用户输入的数据。
- 4. 修改应用程序以从文件读取数据。

### 任务 1：创建新的 WPF 应用程序项目

使用 WPF 应用程序模板，在 E:\Labfiles\Lab 1\Ex2\Starter 文件夹中创建名为 WpfApplication 的新项目。

### 任务 2：创建用户界面

- 1. 将 TextBox、Button 和 TextBlock 控件添加到 MainWindow 窗口。将它们放置在窗口中的任何位置。

- 2. 使用“属性”窗口，按照以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | testinput |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,12,0,0 |
| | VerticalAlignment | Top |
| | Width | 302 |
| Button | Name | testButton |
| | Content | Format Data |
| | Height | 23 |
| | HorizontalAlignment | Left |
| | Margin | 320,17,0,0 |
| | VerticalAlignment | Top |
| | Width | 80 |
| TextBlock | Name | formattedText |
| | Height | 238 |
| | HorizontalAlignment | Left |
| | Margin | 14,50,0,0 |
| | Text | blank |
| | VerticalAlignment | Top |
| | Width | 384 |

MainWindow 窗口应如下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_13_0.png)

### 任务 3：添加代码以格式化用户输入的数据

- 1. 为按钮的 Click 事件创建事件处理程序。

- 2. 将以下代码示例中以粗体显示的代码添加到事件处理程序方法中。

```csharp
private void testButton_Click(object sender, RoutedEventArgs e)
{
    // Copy the contents of the TextBox into a string
    // string line = testInput.Text;
    // Format the data in the string
    // line = line.Replace(",", " y:");
    line = "x:" + line;
    // Store the results in the TextBlock
    formattedText.Text = line;
}
```





此代码将 TextBox 控件的内容读入名为 line 的字符串变量，以与练习 1 中的控制台应用程序相同的方式格式化该字符串，然后在 TextBox 控件中显示格式化后的结果。请注意，可以通过使用 Text 属性来访问 TextBox 控件和 TextBlock 控件的内容。

- 3. 生成解决方案，然后更正任何错误。
- 4. 运行应用程序，验证其运行方式与练习 1 中的原始控制台应用程序类似。
- 5. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

### 任务 4：修改应用程序以从文件读取数据

- 1. 为 Window_Loaded 事件创建事件处理程序。应用程序启动后，当窗口即将显示时会发生此事件。

- 2. 在事件处理程序方法中，添加以下代码示例中以粗体显示的代码。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Buffer to hold a line read from the file on standard input
    // string line;
    // Loop until the end of the file
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data in the buffer
        line = line.Replace(",", " y:");
        line = "x:" + line + "\n";
        // Put the results into the TextBlock
        formattedText.Text += line;
    }
}
```

此代码从标准输入读取文本，以与练习 1 相同的方式对其进行格式化，然后将结果追加到 TextBlock 控件的末尾。它将继续从标准输入读取所有文本，直到检测到文件末尾。

请注意，可以使用 += 运算符将数据追加到 TextBlock 控件的 Text 属性，并且可以在行之间添加换行符 ("\n") 以进行格式化输出，确保每个项目在 TextBlock 控件中都显示在新行上。

- 3. 执行以下步骤以修改项目设置，将标准输入重定向到来自 DataFile.txt 文件。此文件的副本位于 E:\LabFiles\Lab 1\Ex2\Starter 文件夹中。

  - a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，指向“添加”，然后单击“现有项”。
  - b. 在“添加现有项 - WpfApplication”对话框中，移动到 E:\LabFiles\Lab 1\Ex2\Starter 文件夹，在“文件名”文本框旁边的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。
  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为 None，然后将“复制到输出目录”属性更改为 始终复制。
  - d. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”。
  - e. 在“调试”选项卡上，在“命令行参数：”文本框中，键入 < DataFile.txt
  - f. 在“文件”菜单上，单击“全部保存”。
  - g. 关闭 WpfApplication 属性窗口。

- 4. 在调试模式下生成并运行应用程序。验证应用程序启动时，它是否从 DataFile.txt 读取数据，并在 TextBlock 控件中显示以下代码示例中的结果。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.2134
```

- 5. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 3：验证应用程序

在本练习中，你将创建一些其他测试数据，并将其用作应用程序的输入。你将使用 Visual Studio 2010 调试器逐行执行代码并在运行时对其进行检查。

### 场景

你想验证 WPF 应用程序的代码是否完全按照你的要求运行。你决定创建一些其他测试数据，并使用 Visual Studio 2010 调试器逐行执行应用程序。

本练习的主要任务如下：

- 1. 修改 DataFile.txt 文件中的数据。
- 2. 使用 Visual Studio 2010 调试器逐行执行应用程序。

### 任务 1：修改 DataFile.txt 文件中的数据

- 按以下代码示例所示修改 DataFile.txt 文件的内容。

```
1.2543 0.342
32525.7639,99811.9463
24.8293, 12.2135
23.8976, 12.3218
25.7639, 11.9463
24.8293, 12.2135
```

注意：DataFile.txt 文件末尾必须有一个空行。

### 任务 2：使用 Visual Studio 2010 调试器逐行执行应用程序

- 1. 在 Window_Loaded 事件处理程序的开头设置断点。
- 2. 在调试模式下启动应用程序。
  当应用程序运行 Window_Loaded 事件处理程序时，它会到达断点并进入 Visual Studio。方法的左大括号会被高亮显示。
- 3. 逐语句执行 Window_Loaded 方法中包含可执行代码的第一条语句。
  while 语句应被高亮显示。这是因为声明 line 变量的语句不包含任何可执行代码。
- 4. 检查 `line` 变量的值。它应为 `null`，因为尚未为其赋值。
- 5. 逐语句执行下一条语句。
  光标将移动到 `while` 循环体开头的左大括号处。
- 6. 检查 `line` 变量的值。它应为 `1.2543 0.342`。这是 DataFile.txt 文件第一行的文本。`while` 语句中的 `Console.ReadLine` 语句从文件读取此文本。
- 7. 逐语句执行下一条语句。
  光标将移动到以下代码示例中的行。

  ```
  line = line.Replace(",", " y:");
  ```

- 8. 逐语句执行下一条语句。
- 9. 检查 `line` 变量的值。它现在应为 `1.2543 y:0.342`。这是调用 `Replace` 方法并将结果重新赋值给 `line` 的结果。
- 10. 逐语句执行下一条语句。
- 11. 检查 `line` 变量的值。它现在应为 `x:1.2543 y:0.342\n`。这是将文本 `x:` 作为前缀添加到 `line` 并添加换行符作为后缀的结果。
- 12. 逐语句执行下一条语句。
  光标将移动到 `while` 循环末尾的右大括号处。
- 13. 在“即时”窗口中，检查 `formattedText TextBlock` 控件的 `Text` 属性的值。它应包含与 `line` 变量相同的文本。

> **注意：** 如果“即时”窗口不可见，请按 CTRL+ALT+I。

- 14. 在 `while` 循环的末尾设置另一个断点。
- 15. 继续运行程序，进行 `while` 循环的下一次迭代。当到达循环末尾的断点时，它应停止。
- 16. 检查 line 变量的值。它现在应为 x:32525.7639 y:99811.9463\n。这是 DataFile.txt 第二行的数据。
- 17. 在“即时”窗口中，再次检查 formattedText TextBlock 控件的 Text 属性的值。它现在应包含 DataFile.txt 前两行的格式化结果。
- 18. 从 while 循环的末尾删除断点。
- 19. 继续运行程序。Window_Loaded 方法现在应运行完成并显示 MainWindow 窗口。TextBlock 控件应包含 DataFile.txt 中的所有数据，并已正确格式化。
- 20. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 4：为应用程序生成文档

在本练习中，你将向应用程序添加 XML 注释，并使用 Sandcastle 工具为应用程序生成文档。

### 场景

你必须确保应用程序有完整的文档，以便于维护。你决定向已添加到 WPF 应用程序的方法添加 XML 注释，并生成帮助文件。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向应用程序添加 XML 注释。
- 3. 生成 XML 注释文件。
- 4. 生成 .chm 文件。

### 任务 1：打开入门项目

- 在 Visual Studio 中，打开位于 E:\Labfiles\Lab 1\Ex4\Starter 文件夹中的 WpfApplication 解决方案。此解决方案是练习 2 中解决方案的工作副本。

### 任务 2：向应用程序添加 XML 注释

- 1. 显示 MainWindow.xaml.cs 文件。





- 2. 在以下代码示例中，在 MainWindow 类声明之前添加 XML 注释。

```
/// <summary>
/// WPF application to read and format data
/// </summary>
```

- 3. 在以下代码示例中，在 MainWindow 构造函数之前添加 XML 注释。

```
/// <summary>
/// Constructor for MainWindow
/// </summary>
```

- 4. 在以下代码示例中，在 testButton_Click 方法之前添加 XML 注释。

```
/// <summary>
/// Read a line of data entered by the user.
/// Format the data and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

- 5. 在以下代码示例中，在 Windows_Loaded 方法之前添加 XML 注释。

```
/// <summary>
/// After the Window has loaded, read data from the standard input.
/// Format each line and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

- 6. 保存 MainWindow.xaml.cs。

### 任务 3：生成 XML 注释文件

- 1. 设置项目属性，以便在生成项目时生成 XML 文档文件。

- 2. 生成解决方案，然后更正任何错误。

### 任务 4：生成 .chm 文件

- 1. 以管理员身份打开 Windows 命令提示符窗口。管理员密码是 Pa$$w0rd。

- 2. 移动到 E:\Labfiles\Lab 1\Ex4\HelpFile 文件夹。

- 3. 使用记事本编辑 builddoc.cmd 脚本，然后验证 input 变量是否设置为 "E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"。

- 4. 运行 builddoc.cmd 脚本。

- 5. 打开 builddoc.cmd 脚本生成的 test.chm 文件。

- 6. 浏览为您的应用程序生成的文档，然后关闭 test.chm。

## 实验：使用 C# 编程构造

- 练习 1：使用提高的精度计算平方根
- 练习 2：将整数数值数据转换为二进制
- 练习 3：乘以矩阵

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：90 分钟**

### 目标

完成本实验后，您将能够：

- 使用 C# 数据类型和表达式来帮助实现数值算法。
- 使用 C# 编程构造来执行常见的编程任务。
- 使用数组来存储和处理数据。

### 简介

在本实验中，您将创建几个实现常见算法的应用程序。这将帮助您熟悉使用 C# 语法，并学习许多核心 C# 编程构造。

> **重要：** 本练习以及本课程中其余练习的目的，不是让您熟悉数学算法或工程过程。相反，其目的是使您能够获取问题或算法的描述，并使用 C# 实现解决方案。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_24_0.png)

Fabrikam, Inc. 生产一系列高度敏感的测量设备，这些设备可以重复测量对象并捕获数据。您被要求实现几种科学仪器所需的某些嵌入式功能。您将编写 C# 应用程序来构建和测试您的实现。

## 练习 1：使用提高的精度计算平方根

在本练习中，您将编写一个程序，提示用户输入数值，然后使用牛顿法计算该数的平方根。您将显示结果，并将其与使用 .NET Framework 类库中的 Math.Sqrt 方法计算的 double 值进行比较。

### 场景

一些为执行科学分析的设备开发的软件要求应用程序以高精度执行计算。.NET Framework 使用 double 类型执行许多计算。double 类型具有非常大的范围，但精度并不总是足够。decimal 类型以较小的范围和增加的内存要求为代价，提供更高的精度。然而，这种精度很重要。一种科学计算需要能够以高精度计算平方根。您决定实现牛顿算法来估计并逐步改进平方根，但使用 decimal 类型生成结果。

牛顿用于计算 10 的平方根的过程如下：

- 1. 从初始猜测开始：使用您想要查找其平方根的值并除以 2。

  在这种情况下，10 / 2 的值为 5。

- 2. 通过将原始数除以前一个猜测，加上前一个猜测的值，然后将整个结果除以 2 来改进猜测：计算 ((number / guess) + guess) / 2。

  在此示例中，计算 ((10 / 5) + 5) / 2 = 3.5

  答案 3.5 然后成为下一个猜测。

- 3. 使用新猜测再次执行计算 ((number / guess) + guess) / 2

  在此示例中，计算 ((10 / 3.5) + 3.5) / 2 = 3.17857

  3.17857 然后是下一个猜测。

- 4. 重复此过程，直到后续猜测之间的差异小于某个预定义量。最终猜测是 10 的平方根，精度由该预定义量指定。

本练习的主要任务如下：

- 1. 创建新的 WPF 应用程序项目。

- 2. 创建用户界面。

- 3. 使用 .NET Framework 的 Math.Sqrt 方法计算平方根。

- 4. 使用牛顿法计算平方根。

- 5. 测试应用程序。

### 任务 1：创建新的 WPF 应用程序项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio® 2010。

- 3. 在 E:\Labfiles\Lab 2\Ex1\Starter 文件夹中，使用 Windows® Presentation Foundation (WPF) 应用程序模板创建名为 SquareRoots 的新项目。

### 任务 2：创建用户界面

- 1. 将 TextBox、Button 和两个 Label 控件添加到 MainWindow 窗口。将它们放在窗口中的任何位置。

- 2. 使用“属性”窗口，使用以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,12,0,0 |
| | Text | 0.00 |
| | VerticalAlignment | Top |
| | Width | 398 |
| Button | Name | calculateButton |
| | Content | 计算 |
| | Height | 23 |
| | HorizontalAlignment | Right |
| | Margin | 0,11,12,0 |
| | VerticalAlignment | Top |
| | Width | 75 |
| Label | Name | frameworkLabel |
| | Content | 0.00（使用 .NET Framework） |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,41,0,0 |
| | VerticalAlignment | Top |
| | Width | 479 |
| Label | Name | newtonLabel |
| | Content | 0.00（使用牛顿法） |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,75,0,0 |
| | VerticalAlignment | Top |
| | Width | 479 |





MainWindow 窗口应如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_28_0.png)

### 任务 3: 使用 .NET Framework 的 Math.Sqrt 方法计算平方根

- 1. 为按钮的 Click 事件创建事件处理程序。

- 2. 在 calculateButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 double 值。将 double 值存储在名为 numberDouble 的变量中。使用 double 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本“请输入一个 double。”的消息框，然后执行 return 语句退出方法。

> 注意: 可以使用 MessageBox.Show 方法在消息框中显示消息。

- 3. 检查用户输入的值是否为正数。如果不是，则显示包含文本“请输入一个正数，”的消息框，然后从方法中返回。

- 4. 使用 Math.Sqrt 方法计算 numberDouble 变量中值的平方根。将结果存储在名为 squareRoot 的 double 变量中。

- 5. 使用以下代码示例中显示的布局格式化 squareRoot 变量中的值，然后将其显示在 frameWorkLabel Label 控件中。

```
99.999 (Using the .NET Framework)
```

使用 string.Format 方法格式化结果。设置 Label 控件的 Content 属性以显示格式化后的结果。

- 6. 生成并运行应用程序以测试代码。使用以下表中显示的测试值，然后验证是否正确计算并显示了平方根（出于此测试目的，忽略“使用 Newton”标签）。

| 测试值 | 预期结果 |
|---|---|
| 25 | 5 |
| 625 | 25 |
| 0.0000001 | 0.0001 |
| -10 | 消息框显示消息“请输入一个正数” |
| Fred | 消息框显示消息“请输入一个 double” |
| 10 | 3.16227766016838 |
| 8.8 | 2.96647939483827 |
| 2.0 | 1.4142135623731 |
| 2 | 1.4142135623731 |

- 7. 关闭应用程序并返回到 Visual Studio。

### 任务 4: 使用 Newton 方法计算平方根

- 1. 在 calculateButton_Click 方法中，在上一任务中添加的代码之后，创建一个名为 numberDecimal 的 decimal 变量。使用用户在 inputTextBox TextBox 控件中输入的数据初始化此变量，但这次将其转换为 decimal（之前，您将其读取为 double）。如果用户输入的文本无效，则显示包含文本“请输入一个 decimal，”的消息框，然后执行 return 语句退出方法。

注意: 此步骤是必要的，因为 decimal 和 double 类型具有不同的范围。用户输入的有效 double 数字可能超出 decimal 类型的范围。

- 2. 声明一个名为 delta 的 decimal 变量，并将其初始化为表达式 Math.Pow(10, -28) 的值。这是 decimal 类型支持的最小值，您将使用此值来确定使用 Newton 方法生成的答案是否足够准确。当两个连续估计值之间的差小于此值时，您将停止。

注意: Math.Pow 方法返回一个 double。在将此值分配给 delta 变量之前，您需要使用 Convert.ToDecimal 方法将其转换为 decimal。

- 3. 声明另一个名为 guess 的 decimal 变量，并用平方根的初始猜测值对其进行初始化。此初始猜测值应为将 numberDecimal 中的值除以 2 的结果。

- 4. 声明另一个名为 result 的 decimal 变量。您将使用此变量基于上一次迭代的值为算法的每次迭代生成值。使用表达式 ((numberDecimal / guess) + guess) / 2 将 result 变量初始化为第一次迭代的值。

- 5. 添加一个 while 循环以生成进一步改进的猜测值。while 循环体应将 result 赋给 guess，并使用表达式 ((numberDecimal / guess) + guess) / 2 为 result 生成新值。当 result 和 guess 之间的差小于或等于 delta 时，while 循环应终止。

注意: 使用 Math.Abs 方法计算 result 和 guess 之间差值的绝对值。使用 Newton 算法时，随着差值减小，两个变量之间的差可能会在正负值之间交替。因此，如果不使用 Math.Abs 方法，算法可能会提前终止并产生不准确的结果。

- 6. 当 while 循环终止后，格式化并显示 result 变量中的值在 newtonLabel Label 控件中。以与上一任务类似的方式格式化数据。

### 任务 5: 测试应用程序

- 1. 在 Debug 模式下生成并运行应用程序以测试代码。使用以下表中显示的测试值，并验证是否正确计算并显示了平方根。比较两个标签中的值，然后验证使用 Newton 方法计算的平方根比使用 Math.Sqrt 方法计算的平方根更准确。

| 测试值 | .NET Framework | Newton 算法 |
|---|---|---|
| 25 | 5 | 5.00000000000000000000000000 |
| 625 | 25 | 25.0000000000000000000000000000 |
| 0.00000001 | 0.0001 | 0.000100000000000000000000000000 |
| 10 | 3.16227766016838 | 3.162277660168379331199889355444 |
| 8.8 | 2.96647939483827 | 2.9664793948382651794845589763 |
| 2.0 | 1.4142135623731 | 1.4142135623730950488016887242 |
| 2 | 1.4142135623731 | 1.4142135623730950488016887242 |

- 2. 作为最终测试，尝试值 0.000000000000000000000000000001（小数点后 27 个零）。您能解释结果吗？

- 3. 关闭应用程序并返回到 Visual Studio。

## 练习 2: 将整数数值数据转换为二进制

在本练习中，您将创建另一个应用程序，使用户能够输入一个整数值，生成一个包含该值的二进制表示形式的字符串，然后显示结果。

### 场景

另一台设备要求以二进制格式显示十进制数值数据。您被要求开发一些代码，这些代码可以将非负十进制整数值转换为包含该值的二进制表示形式的字符串。

将十进制值 6 转换为其二进制表示形式的过程如下：

- 1. 将整数除以 2，保存整数结果，并使用余数作为第一个二进制数字。

在此示例中，6 / 2 是 3 余 0。将字符“0”保存为二进制表示形式的第一个字符。

- 2. 将上一次除法的结果除以 2，保存结果，并使用余数作为下一个二进制数字。

在此示例中，3 / 2 是 1 余 1。将字符“1”保存为二进制表示形式的下一个字符。

- 3. 重复该过程，直到除法结果为零。

在此示例中，1 / 2 是零余 1。将字符“1”保存为二进制表示形式的最后一个字符。

- 4. 按相反顺序显示保存的字符。

在此示例中，字符按序列“0”、“1”、“1”生成，因此按顺序“1”、“1”、“0”显示它们。值 110 是十进制值 6 的二进制表示形式。

本练习的主要任务如下：

- 1. 创建一个新的 WPF 应用程序项目。

- 2. 创建用户界面。

- 3. 添加代码以生成整数值的二进制表示形式。

- 4. 测试应用程序。

### 任务 1: 创建一个新的 WPF 应用程序项目

- 使用 E:\Labfiles\Lab 2\Ex2\Starter 文件夹中的 WPF 应用程序模板创建一个名为 IntegerToBinary 的新项目。

### 任务 2: 创建用户界面

- 向 MainWindow 窗口添加 TextBox、Button 和 Label 控件。将它们放置在窗口中的任何位置。

- 使用属性窗口，使用以下表中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| | Height | 28 |
| | HorizontalAlignment | 左 |
| | Margin | 12,12,0,0 |
| | Text | 0 |
| | VerticalAlignment | 上 |
| | Width | 120 |
| Button | Name | convertButton |
| | Content | 转换 |
| | Height | 23 |
| | HorizontalAlignment | 左 |
| | Margin | 138,12,0,0 |
| | VerticalAlignment | 上 |
| | Width | 75 |





| 控件 | 属性 | 值 |
| :--- | :--- | :--- |
| 标签 | 名称 | binaryLabel |
| 标签 | 内容 | 0 |
| 标签 | 高度 | 28 |
| 标签 | 水平对齐方式 | 左 |
| 标签 | 边距 | 12,41,0,0 |
| 标签 | 垂直对齐方式 | 顶部 |
| 标签 | 宽度 | 120 |

MainWindow 窗口应如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_34_0.png)

### Task 3: 添加代码以生成整数值的二进制表示

- 1. 为按钮的 Click 事件创建事件处理程序。
- 2. 在 convertButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 int 类型。将整数值存储在名为 i 的变量中。使用 int 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本 "TextBox does not contain an integer" 的消息框，然后执行 return 语句退出方法。
- 3. 检查用户输入的值不是负数（整数到二进制转换算法不适用于负数）。如果是负数，则显示包含文本 "Please enter a positive number or zero" 的消息框，然后从方法返回。
- 4. 声明一个名为 remainder 的整数变量并将其初始化为零。在算法的每次迭代中，您将使用此变量保存将 i 除以 2 后的余数。
- 5. 声明一个名为 binary 的 StringBuilder 变量并实例化它。您将使用此变量构造表示 i 作为二进制值的位字符串。
- 6. 添加一个 do 循环，执行以下任务：
  - a. 计算将 i 除以 2 后的余数，然后将此值存储在 remainder 变量中。
  - b. 将 i 除以 2。
  - c. 将 remainder 变量的值作为前缀添加到 binary 变量正在构建的字符串开头。
  - 当 i 小于或等于零时，终止 do 循环。

> **注意:** 要将数据作为前缀插入 StringBuilder 对象，请使用 StringBuilder 类的 Insert 方法，然后在位置 0 插入数据的值。

- 7. 在 binaryLabel Label 控件中显示 binary 变量的值。

> **注意:** 使用 ToString 方法检索 StringBuilder 对象构造的字符串。设置 Label 控件的 Content 属性以显示此字符串。

### Task 4: 测试应用程序

- 1. 在调试模式下生成并运行应用程序以测试您的代码。使用以下表中显示的测试值，并验证二进制表示是否已生成并显示。

| 测试值 | 预期结果 |
|---|---|
| 0 | 0 |
| 1 | 1 |
| -1 | 消息框将显示消息 "Please enter a positive number or zero" |
| 10.5 | 消息框将显示消息 "TextBox does not contain an integer" |
| Fred | 消息框将显示消息 "TextBox does not contain an integer" |
| 4 | 100 |
| 999 | 1111100111 |
| 65535 | 1111111111111111 |
| 65536 | 10000000000000000 |

- 2. 关闭应用程序并返回到 Visual Studio。

## 练习 3: 乘以矩阵

在本练习中，您将创建另一个 WPF 应用程序。此 WPF 应用程序将提供一个用户界面，使用户能够提供两个矩阵的数据并将此数据存储在矩形数组中。该应用程序将计算这两个数组的乘积并显示它们。

### 场景

Fabrikam, Inc. 开发的一些设备执行涉及以矩阵形式存储的数据集的计算。您被要求实现执行矩阵乘法的代码。您决定通过构建一个 WPF 应用程序来测试您的代码，该应用程序使用户能够指定两个矩阵的数据、计算这些矩阵的乘积，然后查看结果。

矩阵乘法是一个迭代过程，涉及计算一个矩阵中每行的值与另一个矩阵中每列的值的乘积之和，如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_37_0.png)

此屏幕截图显示一个 3x4 矩阵乘以一个 4x5 矩阵。这将生成一个 3x5 矩阵。

> **注意:** 第一个矩阵的列数必须与第二个矩阵的行数匹配。本实验为您提供的入门代码确保始终如此。

要计算结果矩阵中每个元素 xa,b，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。例如，要计算放置在结果矩阵中 x3,2 处的值，您需要计算第一个矩阵中第 3 行的每个值与第二个矩阵中第 2 列的每个值的乘积之和：

```
(5x3)+(4x2)+(2x6)+(3x1) = 38
```

您需要对结果矩阵中的每个元素执行此计算。

本练习的主要任务如下：

- 1. 打开 MatrixMultiplication 项目并检查入门代码。
- 2. 定义矩阵数组并使用 Grid 控件中的数据填充它们。
- 3. 乘以两个输入矩阵并计算结果。
- 4. 显示结果并测试应用程序。

### 任务 1: 打开 MatrixMultiplication 项目并检查入门代码

- 1. 打开位于 E:\Labfiles\Lab 2\Ex3\Starter 文件夹中的 MatrixMultiplication 项目。
- 2. 检查 MainWindow 窗口定义的用户界面。

用户界面包含三个 Grid 控件、三个 ComboBox 控件和一个 Button 控件。

当应用程序运行时，第一个 Grid 控件（标记为 Matrix 1）表示第一个矩阵，第二个 Grid 控件（标记为 Matrix 2）表示第二个矩阵。用户可以使用 ComboBox 控件指定矩阵的维度，然后在其中的每个单元格输入数据。有几条规则管理可相互乘法的矩阵的兼容性，并且 Matrix 2 会根据 Matrix 1 中的列数自动配置为具有适当数量的行。

当用户单击 Calculate 按钮时，Matrix 1 和 Matrix 2 将相乘，结果将显示在标记为 Result Matrix 的 Grid 控件中。结果的维度由 Matrix 1 和 Matrix 2 的形状确定。

以下屏幕截图显示已完成的应用程序正在运行。用户已将一个 2x3 矩阵与一个 3x2 矩阵相乘，结果是一个 3x3 矩阵。

![](img/58e665958d3e4db56638a29e85f2aad9_38_0.png)

### 任务 2: 定义矩阵数组并使用 Grid 控件中的数据填充它们。

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 MainWindow.xaml.cs 文件。
- 3. 在 MainWindow 类的顶部，删除注释 TODO Task 2 declare variables，然后添加语句来声明三个名为 matrix1、matrix2 和 result 的二维数组。这些数组中元素的类型应为 double，但每个维度的大小应省略，因为数组将根据用户提供的输入动态调整大小。第一个维度将设置为列数，第二个维度将设置为行数。
- 4. 在任务列表中，双击任务 TODO Task 2 Copy data from input Grids。此任务位于 buttonCalculate_Click 方法中。
- 5. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 2 Copy data from input Grids。添加两条调用 getValuesFromGrid 方法的语句。此方法（在入门代码中提供）期望一个 Grid 控件的名称和一个用填充该 Grid 控件中的数据的数组的名称。在第一条语句中，指定该方法应使用 grid1 中的数据来填充 matrix1。在第二条语句中，指定该方法应使用来自 grid2 的数据来填充 matrix2。
- 6. 删除注释 TODO Task 2 Get the matrix dimensions。声明四个名为 m1columns、m2rows、m1rows 和 m2columns 的整数变量。使用数组第一个维度的 GetLength 方法，用 matrix1 数组中的列数初始化 m1columns 和 m2rows（这也是 matrix2 数组中的行数）。使用数组第二个维度的 GetLength 方法，用 matrix1 数组中的行数初始化 m1rows。用 matrix2 数组中的列数初始化 m2columns。

### 任务 3: 乘以两个输入矩阵并计算结果

- 1. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 3 Calculate the result。定义一个 for 循环，遍历 matrix1 数组中的所有行。数组的维度是整数，因此请使用名为 row 的整数变量作为此 for 循环的控制变量。保留 for 循环体为空；您将在下一步中向此循环添加代码。





- 2. 在 **for** 循环体中，添加一个嵌套的 **for** 循环，用于遍历 **matrix2** 数组中的所有列。使用名为 **column** 的整数变量作为该 **for** 循环的控制变量。保留该 **for** 循环的空循环体。

- 3. **result** 数组中每个单元格的内容是通过将 **matrix1** 中由行变量标识的行中的每个项与 **matrix2** 中由列变量标识的列中的每个项的乘积相加来计算的。您需要另一个循环来执行此计算，并需要一个变量来存储循环计算过程中的结果。

在内层 for 循环中，声明一个名为 **accumulator** 的 double 变量，然后将其初始化为零。

- 4. 在声明 accumulator 变量之后，添加另一个嵌套的 **for** 循环。该循环应遍历 **matrix1** 数组中当前行的所有列。使用名为 **cell** 的整数变量作为该 **for** 循环的控制变量。保留该 **for** 循环的空循环体。

- 5. 在该 **for** 循环体中，将 **matrix1[cell, row]** 中的值与 **matrix2[column, cell]** 中的值相乘，然后将结果加到 **accumulator** 中。

- 6. 在最内层 **for** 循环的右花括号之后，将 **accumulator** 中的值存储到 **result** 数组中。该值应存储在列变量和行变量所标识的单元格中。

### 任务 4：显示结果并测试应用程序

- 1. 在 **buttonCalculate_Click** 方法中，删除注释 **TODO 任务 4 显示结果**。入门代码包含一个名为 **initializeGrid** 的方法，该方法在 WPF 窗口的 **Grid** 控件中显示数组的内容。添加一条调用此方法的语句。指定该方法应使用 **grid3 Grid** 控件来显示 **result** 数组的内容。

- 2. 生成解决方案并更正任何错误。

- 3. 在调试模式下运行应用程序。

- 4. 在 **MainWindow** 窗口中，将 **Matrix 1** 定义为 3x2 矩阵，将 **Matrix 2** 定义为 3x3 矩阵。

注意：**Matrix 2** 矩阵的行数由 **Matrix 1** 矩阵的列数决定。

- 5. 按以下表格所示指定矩阵中单元格的值。

| Matrix 1 | | |
|---|---|---|
| 1 | 5 | -9 |
| 3 | -7 | 11 |

| Matrix 2 | | |
|---|---|---|
| 2 | -8 | 14 |
| 4 | -10 | 16 |
| 6 | -12 | 18 |

- 6. 单击 Calculate。验证 Result 矩阵是否显示以下表格中的值。

| Result | | |
|---|---|---|
| -32 | 50 | -68 |
| 44 | -86 | 128 |

- 7. 按以下表格所示更改 Matrix 2 中的数据。

| Matrix 2 | | |
|---|---|---|
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 1 |

- 8. 单击 Calculate。验证 Result 矩阵是否显示以下表格中的值。

| Result | | |
|---|---|---|
| 1 | 5 | -9 |
| 3 | -7 | 11 |

Matrix 2 是单位矩阵的一个示例。当将矩阵与单位矩阵相乘时，结果与原始矩阵定义的数据相同（它相当于常规算术中将值乘以 1 的矩阵等效）。在这种情况下，Result 矩阵中的值与 Matrix 1 中的值相同。

- 9. 按以下表格所示再次更改 Matrix 2 中的数据。

| Matrix 2 | | |
|---|---|---|
| -1 | 0 | 0 |
| 0 | -1 | 0 |
| 0 | 0 | -1 |

- 10. 单击 Calculate。验证 Result 矩阵是否显示以下表格中的值。

| Result | | |
|---|---|---|
| -1 | -5 | 9 |
| -3 | 7 | -11 |

这一次，Result 中的值与 Matrix 1 中的值相同，只是每个元素的符号都被反转了（Matrix 2 相当于常规算术中的 –1）。

- 11. 关闭 MainWindow 窗口。

- 12. 关闭 Visual Studio。

## 模块 3

### 实验说明：声明和调用方法

### 内容：

- 练习 1：使用欧几里得算法计算两个整数的最大公约数 4
- 练习 2：计算三个、四个或五个整数的最大公约数 8
- 练习 3：比较两种算法的效率 12
- 练习 4：以图形方式显示结果 18
- 练习 5：求解联立方程（可选）21

## 实验：声明和调用方法

- 练习 1：使用欧几里得算法计算两个整数的最大公约数
- 练习 2：计算三个、四个或五个整数的最大公约数
- 练习 3：比较两种算法的效率
- 练习 4：以图形方式显示结果
- 练习 5：求解联立方程（可选）

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：75 分钟**

### 目标

完成本实验后，您将能够：

- 创建和调用方法。
- 定义重载方法。
- 定义接受输出参数的方法。
- 定义接受可选参数的方法，并使用命名参数调用它们。

### 简介

在本实验中，您将创建方法来计算一对正整数的最大公约数 (GCD)。您将创建其中一个方法的重载版本，该版本最多可接受五个整数参数。您将修改方法以接受一个输出参数，该参数返回执行计算所需的时间。最后，您将使用带有可选参数的方法，通过显示简单图表来显示方法的相对性能。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_46_0.png)

Fabrikam, Inc. 生产一系列高灵敏度测量设备，这些设备可以重复测量对象并捕获数据。

各种科学仪器执行的某些计算依赖于使用素数生成的统计信息。您的一位同事实现了一个生成素数的方法，但其性能不足以满足将要使用它的设备的要求。软件分析人员已检查了代码，并确定可以通过使用更快的 GCD 计算算法来改进它。您被要求实现一个测试应用程序，该应用程序可以使用不同的知名算法计算一组数字的 GCD，并比较它们的相对性能。

### 练习 1：使用欧几里得算法计算两个整数的最大公约数

在本练习中，您将编写一个方法，该方法实现欧几里得算法来计算作为参数传递的两个整数的 GCD。您将使用 Windows® Presentation Foundation (WPF) 应用程序来测试此方法，该应用程序提示用户输入参数值并显示结果。您还将生成一个单元测试项目，以便自动化测试此方法。

### 场景

Fabrikam, Inc. 设备收集的某些数据必须出于安全目的进行加密。加密算法通常使用素数。生成素数的算法的一部分需要计算两个数字的 GCD。

两个数字的 GCD 是可以整除这两个数字的最大数字。例如，15 和 12 的 GCD 是 3。3 是可以整除 15 和 12 的最大整数。

使用欧几里得算法查找 2806 和 345 的 GCD 的过程如下。

- 1. 从 2806 中不断减去 345，直到剩余量小于 345，并存储余数。

  在这种情况下，2806 = (8 × 345) + 46，因此余数为 46。

- 2. 从 345 中不断减去余数 (46)，直到剩余量小于 46，并存储余数。

  345 = (7 × 46) + 23，因此余数为 23。

- 3. 从 46 中不断减去 23，直到剩余量小于 23，并存储余数。

  46 = (2 × 23) + 0

- 4. 余数为 0，因此 2806 和 345 的 GCD 是先前存储的余数的值，在此例中为 23。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 实现欧几里得算法。
- 3. 测试 FindGCD 方法。
- 4. 为 FindGCD 方法创建单元测试。

### 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。





- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 3\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 3\Ex1\Starter 文件夹中的 Euclid 解决方案。

### 任务 2：实现欧几里得算法

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 使用“任务列表”窗口导航到“TODO Exercise 1, Task 2”任务。该任务位于 GCDAlgorithms.cs 文件中。

- 3. 在 GCDAlgorithms 类中，删除“TODO Exercise 1, Task 2”注释，并声明一个名为 FindGCDEuclid 的公共静态方法。该方法应接受名为 a 和 b 的两个整数参数，并返回一个整数值。

- 4. 在 FindGCDEuclid 方法中，添加代码，使用欧几里得算法计算并返回参数 a 和 b 指定的值的最大公约数。
欧几里得算法的工作原理如下：
- a. 如果 a 为零，则 a 和 b 的最大公约数为 b。
- b. 否则，反复用 a 减去 b（当 a 大于 b 时）或用 b 减去 a（当 b 大于 a 时），直到 b 为零。
- c. 两个原始参数的最大公约数是 a 中的新值。

### 任务 3：测试 FindGCDEuclid 方法

- 1. 使用“任务列表”窗口导航到“TODO Exercise 1, Task 3”任务。该任务位于 MainWindow.xaml.cs 文件中。这是用于测试 FindGCDEuclid 方法并显示结果的 WPF 窗口的代码隐藏文件。

- 2. 删除“TODO Exercise 1, Task 3”注释，添加代码以调用 GCDAlgorithms 类的静态 FindGCDEuclid 方法，并在 resultEuclid 标签控件中显示结果。在方法调用中，使用 firstNumber 和 secondNumber 变量作为参数（这些变量包含用户在 WPF 窗口中输入的值）。最后，结果应按以下代码示例所示格式化。

```
Euclid : result
```

**提示：** 设置标签控件的 Content 属性以在标签中显示数据。使用 String.Format 方法创建格式化字符串。

- 3. 生成解决方案并更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在第一个文本框中键入 2806

- 6. 在第二个文本框中键入 345，然后单击“查找 GCD (2 个整数)”。应显示结果 23，如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_49_0.png)

- 7. 使用窗口计算以下表中指定的值的最大公约数，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 结果 |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 0 | 10 | 10 |
| 25 | 10 | 5 |
| 25 | 100 | 25 |
| 26 | 100 | 2 |
| 27 | 100 | 1 |

- 8. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：为 FindGCDEuclid 方法创建单元测试

- 1. 打开 GCDAlgorithms.cs 文件。
- 2. 在 GCDAlgorithms 类中，为 FindGCDEuclid 方法创建单元测试。创建一个名为 GCD Test Project 的新测试项目来保存单元测试。
- 3. 在 GCD Test Project 项目中，在 GCDAlgorithmsTest.cs 文件中，找到 FindGCDEuclidTest 方法。
- 4. 在 FindGCDEuclidTest 方法中，将 a 变量设置为 2806，将 b 变量设置为 345，将 expected 变量设置为 23，然后删除 Assert.Inconclusive 方法调用。
- 5. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示。
- 6. 运行 FindGCDEuclidTest 测试并验证测试是否成功运行。

## 练习 2：计算三个、四个或五个整数的最大公约数

在本练习中，您将创建此方法的重载版本，这些版本可以接受三个、四个或五个整数参数并计算所有这些参数的最大公约数。

### 场景

Fabrikam, Inc. 构建的设备使用的某些加密算法需要计算一组数字的最大公约数，而不仅仅是一对数字。您被要求提供可以计算三个、四个或五个整数的最大公约数的欧几里得算法实现。

查找三个数字 x、y 和 z 的最大公约数的过程很简单：

- 1. 使用两个数字的算法计算 x 和 y 的最大公约数，并将结果存储在变量 r 中。
- 2. 计算 r 和 z 的最大公约数。结果是 x、y 和 z 的最大公约数。

您可以应用相同的技术来计算四个或五个整数的最大公约数：

- GCD(w, x, y, z) = GCD(w, GCD(x, y, z))
- GCD(v, w, x, y, z) = GCD(v, GCD(w, x, y, z))

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 GCDAlgorithms 类添加重载方法。
- 3. 测试重载方法。
- 4. 为重载方法创建单元测试。

### 任务 1：打开入门项目

- 打开 E:\Labfiles\Lab 3\Ex2\Starter 文件夹中的 Euclid 解决方案。此解决方案包含练习 1 中代码的已完成副本。

### 任务 2：向 GCDAlgorithms 类添加重载方法

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 2”任务。
- 3. 在 GCDAlgorithms 类中，删除“TODO Exercise 2, Task 2”注释，然后声明 FindGCDEuclid 方法的一个重载版本。该方法应接受名为 a、b 和 c 的三个整数参数，并返回一个整数值。
- 4. 在新方法中，添加使用原始 FindGCDEuclid 方法的代码，以查找参数 a 和 b 的最大公约数。将结果存储在名为 d 的新变量中。
- 5. 向原始 FindGCDEuclid 方法添加第二次调用，以查找变量 d 和参数 c 的最大公约数。将结果存储在名为 e 的新变量中。
- 6. 添加代码，从 FindGCDEuclid 方法返回参数 e。
- 7. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c 和 d 的四个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载来查找这些参数的最大公约数并返回结果。
- 8. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c、d 和 e 的五个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载来查找这些参数的最大公约数并返回结果。

### 任务 3：测试重载方法

- 1. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 3”任务。该任务位于可用于测试代码的 WPF 窗口代码中。

- 2. 删除“TODO Exercise 2, Task 3”注释，找到 else if (sender == findGCD3) 块，并按如下方式修改将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句：

- a. 调用接受三个参数的 FindGCDEuclid 重载，并将变量 firstNumber、secondNumber 和 thirdNumber 作为参数传递。

- b. 在 resultEuclid 标签控件中显示结果。结果应按以下代码示例所示格式化。

```
Euclid: result
```

- 3. 找到 else if (sender == findGCD3) 块、else if (sender == findGCD4) 块和 else if (sender == findGCD5) 块，并修改将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句。使用 firstNumber、secondNumber、thirdNumber、fourthNumber 和 fifthNumber 变量作为参数调用相应的 FindGCDEuclid 重载。在 resultEuclid 标签控件中显示结果。

- 4. 生成解决方案并更正任何错误。

- 5. 运行 GreatestCommonDivisor 应用程序。

- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，键入值 7396 1978 1204 430 258，然后单击“查找 GCD (5 个整数)”。验证是否显示结果 86。

- 7. 使用窗口计算以下表中指定的值的最大公约数，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 第三个数字 | 第四个数字 | 第五个数字 | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2806 | 345 | 0 | 0 | 0 | 23 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 12 | 24 | 36 | 48 | 60 | 12 |
| 13 | 24 | 36 | 48 | 60 | 1 |
| 14 | 24 | 36 | 48 | 60 | 2 |
| 15 | 24 | 36 | 48 | 60 | 3 |
| 16 | 24 | 36 | 48 | 60 | 4 |
| 0 | 24 | 36 | 48 | 60 | 12 |

- 8. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：为重载方法创建单元测试

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 4”任务。
- 3. 删除“TODO Exercise 2, Task 4”注释并添加名为 FindGCDEuclidTest1 的测试方法。
- 4. 在 FindGCDEuclidTest1 方法中，声明名为 a、b、c 和 expected 的四个变量，并分别为它们赋值 7396、1978、1204 和 86。





- 5. 声明一个名为 actual 的变量，并将其赋值为对 FindGCD 方法调用的结果。使用变量 a、b 和 c 作为参数。

- 6. 调用 Assert 类的 AreEqual 静态方法，并将 expected 和 actual 变量作为参数传递。

- 7. 重复步骤 4-6 以创建两个更多测试方法来测试其他 FindGCD 方法重载。创建名为 FindGCDEuclidTest2 和 FindGCDEuclidTest3 的测试方法。对 FindGCDEuclidTest2 方法使用值 7396、1978、1204 和 430，对 FindGCDEuclidTest3 方法使用值 7396、1978、1204、430 和 258。两种情况下结果都应为 86。

- 8. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示。

- 9. 运行 FindGCDEuclidTest、FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 测试，并验证测试是否成功运行。

## 练习 3：比较两种算法的效率

在此练习中，您将编写另一个实现 Stein 算法的方法，用于计算两个整数参数的最大公约数。该方法将接受一个输出参数，其中包含执行计算所需的时间。您还将修改实现欧几里得算法以计算两个参数最大公约数的方法，使其接受一个输出参数，同样包含执行计算所需的时间。然后，您将修改 WPF 应用程序以测试方法的相对性能并显示所用时间。

### 场景

Stein 算法是查找两个数最大公约数的一种替代算法。您已被告知它比欧几里得算法更高效。一位同事之前已实现 Stein 算法，但您决定通过比较计算数对最大公约数所用时间与使用欧几里得算法所用时间来验证这一假设。

以下步骤描述了遵循 Stein 算法计算两个数 u 和 v 的最大公约数的过程：

- 1. gcd(0, v) = v，因为所有数都能被零整除，而 v 是能整除 v 的最大数。

同样，gcd(u, 0) = u。gcd(0, 0) 通常未定义，但设置 gcd(0, 0) = 0 很方便。

- 2. 如果 u 和 v 都是偶数，gcd(u, v) = 2 * gcd(u / 2, v / 2)，因为 2 是公约数。

同样，如果 u 是奇数且 v 是偶数，gcd(u, v) = gcd(u, v / 2)。

- 3. 如果 u 是偶数且 v 是奇数，gcd(u, v) = gcd(u / 2, v)，因为 2 不是公约数。

- 4. 如果 u 和 v 都是奇数，且 u >= v，gcd(u, v) = gcd((u - v) / 2, v)。

如果两者都是奇数且 u < v，gcd(u, v) = gcd((v - u) / 2, u)。

- 5. 重复步骤 3-5，直到 u = v，或（再多一步）直到 u = 0。

无论哪种情况，结果都是 2^k * v，其中 k 是步骤 2 中找到的公因数 2 的个数。

此练习的主要任务如下：

- 1. 打开入门项目。
- 2. 实现 Stein 算法。
- 3. 测试 FindGCDStein 方法。
- 4. 添加代码以测试算法的性能。

### 任务 1：打开入门项目

- 在 E:\LabFiles\Lab 3\Ex3\Starter 文件夹中打开 Stein 解决方案。

此解决方案包含练习 2 中代码的完整副本。

### 任务 2：实现 Stein 算法

- 1. 打开 GCDAlgorithms.cs 文件。
- 2. 在 GCDAlgorithms 类的末尾，删除 TODO 注释并声明一个名为 FindGCDStein 的公共静态方法。该方法应接受两个名为 u 和 v 的整数参数，并返回一个整数值。
- 3. 在 FindGCDStein 方法中，添加以下代码示例中的代码，该代码使用 Stein 算法计算并返回由参数 u 和 v 指定的值的最大公约数。您可以手动键入此代码，或使用 Mod03Stein 代码片段。

注意。出于此练习的目的，您无需理解此代码。但是，如果您有时间，可以将此方法与练习场景中描述的算法进行比较。请注意，此代码使用左移（<<）和右移（>>）运算符来执行快速乘以 2 和除以 2。如果将整数值左移一位，结果与将整数值乘以 2 相同。同样，如果将整数值右移一位，结果与将整数值除以 2 相同。此外，| 运算符在两个整数值之间执行按位 OR 操作。因此，如果 u 或 v 中有一个为零，表达式 u | v 是返回哪个变量非零值的快速方法，如果两者都是零则返回零。同样，& 运算符执行按位 AND 操作，因此表达式 u & 1 是快速确定 u 的值是奇数还是偶数的方法。

```csharp
static public int FindGCDStein(int u, int v)
{
    int k;

    // Step 1.
    // gcd(0, v) = v, because everything divides zero,
    // and v is the largest number that divides v.
    // Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
    // defined, but it is convenient to set gcd(0, 0) = 0.
    if (u == 0 || v == 0)
        return u | v;

    // Step 2.
    // If u and v are both even, then gcd(u, v) = 2 * gcd(u / 2, v / 2),
    // because 2 is a common divisor.
    for (k = 0; ((u | v) & 1) == 0; ++k)
    {
        u >>= 1;
        v >>= 1;
    }

    // Step 3.
    // If u is even and v is odd, then gcd(u, v) = gcd(u / 2, v),
    // because 2 is not a common divisor.
    // Similarly, if u is odd and v is even,
    // then gcd(u, v) = gcd(u, v / 2).
    while ((u & 1) == 0)
        u >>= 1;

    // Step 4.
    // If u and v are both odd, and u >= v,
    // then gcd(u, v) = gcd((u - v) / 2, v).
    // If both are odd and u < v, then gcd(u, v) = gcd((v - u) / 2, u).
    // If both are combinations of one step of the simple
    // Euclidean algorithm,
    // which uses subtraction at each step, and an application
    // of step 3 above.
    // The division by 2 results in an integer because the
    // difference of two odd numbers is even.
    do
    {
        while ((v & 1) == 0) // Loop x
            v >>= 1;

        // Now u and v are both odd, so diff(u, v) is even.
        // Let u = min(u, v), v = diff(u, v) / 2.
        if (u < v)
            v -= u;
        else
        {
            int diff = u - v;
            u = v;
            v = diff;
        }
        v >>= 1;
        // Step 5.
        // Repeat steps 3-4 until u = v, or (one more step)
        // until u = 0.
        // In either case, the result is (2^k) * v, where k is
        // the number of common factors of 2 found in step 2.
    } while (v != 0);

    u <<= k;
    return u;
}
```

### 任务 3：测试 FindGCDStein 方法

- 1. 打开 MainWindow.xaml.cs 文件。
- 2. 在 MainWindow 类中，在 FindGCD_Click 方法中，找到 TODO 练习 3，任务 2 注释。删除此注释，并替换设置 resultStein 标签的 Content 属性的语句，改为使用变量 firstNumber 和 secondNumber 作为参数调用 FindGCDStein 方法的代码。在 resultStein 标签控件中显示结果。结果应按以下代码示例所示格式化。

```
Stein: result
```

- 3. 生成解决方案并更正任何错误。
- 4. 运行 GreatestCommonDivisor 应用程序。
- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。验证两个标签中是否显示值 4。
- 6. 关闭 GreatestCommonDivisor 应用程序。
- 7. 打开 GCDAlgorithmsTest.cs 文件。
- 8. 在 GCDAlgorithmsTest 类的末尾，找到 TODO 练习 3，任务 2 注释，删除注释，然后添加一个名为 FindGCDSteinTest 的测试方法。
- 9. 在 FindGCDSteinTest 方法中，声明三个名为 u、v 和 expected 的变量，并分别为它们赋值 298467352、569484 和 4。
- 10. 声明一个名为 actual 的变量，并将其赋值为对 FindGCDStein 方法调用的结果。使用变量 u 和 v 作为参数。
- 11. 调用 Assert 类的静态 AreEqual 方法，并将 expected 和 actual 变量作为参数传递。
- 12. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示。
- 13. 运行 FindGCDSteinTest 测试，并验证测试是否成功运行。

### 任务 4：添加代码以测试算法的性能

- 1. 打开 GCDAlgorithms.cs 文件。
- 2. 在 GCDAlgorithms 类中，找到接受两个参数的 FindGCDEuclid 方法，并修改方法签名以接受名为 time 且类型为 long 的 out 参数。





- 3. 在 FindGCDEuclid 方法开始处，添加代码将 time 参数初始化为零，创建名为 sw 的新 Stopwatch 对象，并启动计时器。

Stopwatch 类适用于对代码进行计时。Start 方法启动内部计时器。随后，您可以使用 Stop 方法停止计时器，并通过查询 ElapsedMilliseconds 或 ElapsedTicks 属性来确定启动和停止计时器之间的间隔时长。

- 4. 在 FindGCDEuclid 方法结束处，在 return 语句之前，添加代码停止 Stopwatch 对象，并将 time 参数设置为 Stopwatch 对象的经过滴答数。

- 5. 注释掉其他 FindGCDEuclid 方法重载。

- 6. 修改 FindGCDStein 方法以包含 time 输出参数，并添加代码记录每个方法运行所需的时间。请注意，FindGCDStein 方法包含两个 return 语句，您应在每个语句之前记录时间。

- 7. 打开 MainWindow.xaml.cs 文件。

- 8. 在 FindGCD_Click 方法中，修改对 FindGCDEuclid 方法和 FindGCDStein 方法的每个调用，以使用更新的方法签名，如下所示：

  - a. 对于调用欧几里得算法，创建名为 timeEuclid 的 long 变量。
  - b. 对于调用 Stein 算法，创建名为 timeStein 的 long 变量。
  - c. 按以下代码示例所示格式化标签中显示的结果。

```
[Euclid]
Euclid: result, Time (ticks): result

[Stein]
Stein: result, Time (ticks): result
```

- 9. 注释掉调用 FindGCDEuclid 方法重载版本的代码。

- 10. 打开 GCDAlgorithmsTest.cs 文件。

- 11. 修改 FindGCDEuclidTest 和 FindGCDSteinTest 方法以使用新的方法签名。注释掉 FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 方法。

- 12. 生成解决方案并纠正任何错误。

- 13. 运行 GreatestCommonDivisor 应用程序。

- 14. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。应显示结果 4。欧几里得算法报告的时间应大约是 Stein 算法时间的三倍。

注意：两个值之间的差异越大，Stein 算法相对于欧几里得算法就越高效。如果有时间，请尝试使用不同的值进行实验。

- 15. 关闭 GreatestCommonDivisor 应用程序。

- 16. 打开 Test View 窗口，如果未列出单元测试，请刷新显示。

- 17. 运行 FindGCDEuclidTest 和 FindGCDSteinTest 方法，并验证测试是否成功运行。

## 练习 4：以图形方式显示结果

在本练习中，您将向应用程序添加一个方法，该方法使用条形图以图形方式显示结果。该方法的参数是两个耗时、图表的方向以及用于显示条形的颜色。图表方向和颜色参数将是可选参数。默认值将生成一个垂直条形图，第一个值为红色条形，第二个值为蓝色条形。

### 场景

您希望使用简单且可自定义的条形图以图形方式显示计时比较结果。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 以图形方式显示算法计时。
- 3. 修改 DrawGraph 方法。
- 4. 修改调用 DrawGraph 方法的代码。

### 任务 1：打开入门项目

- 打开 E:\\Labfiles\\Lab 3\\Ex4\\Starter 文件夹中的 Charting 解决方案。

此解决方案包含练习 3 中代码的完整副本。

### 任务 2：以图形方式显示算法计时

- 1. 打开 MainWindow.xaml.cs 文件。

- 2. 在 FindGCD_Click 方法中，找到 Call DrawGraph 注释，并添加对 DrawGraph 方法的调用，使用 timeEuclid 和 timeStein 变量作为参数。

- 3. 生成解决方案并纠正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。应显示结果 4。两种算法报告的时间应在窗口中以简单的条形图表示。

- 6. 关闭 GreatestCommonDivisor 应用程序。

### 任务 3：修改 DrawGraph 方法

- 1. 在 MainWindow 类中，找到 DrawGraph 方法并添加以下三个可选参数：

  - a. 一个名为 orientation 的参数，类型为 Orientation，默认值为 Orientation.Horizontal。
  - b. 一个名为 colorEuclid 的参数，类型为 string，默认值为 "Red"。
  - c. 一个名为 colorStein 的参数，类型为 string，默认值为 "Blue"。

- 2. 在 DrawGraph 方法中，找到 Use optional orientation parameter 注释，并删除 orientation 变量的现有声明。

- 3. 找到 Use optional color parameters 注释，并修改 bEuclid 和 bStein 变量的赋值，以使用方法签名中的可选参数。为此，您需要使用 BrushConverter 类和 ConvertFromString 实例方法，如以下代码示例所示。

```
...
private void DrawGraph(long euclidTime, long steinTime,
                         Orientation orientation = Orientation.Horizontal,
                         string colorEuclid = "Red",
                         string colorStein = "Blue")
{
    ...
    BrushConverter bc = new BrushConverter();
    Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
    Brush bStein = (Brush)bc.ConvertFromString(colorStein);
    ...
}
...
```

- 4. 生成解决方案并纠正任何错误。

- 5. 运行 GreatestCommonDivisor 应用程序。

- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。图表应与之前一样显示，只不过 DrawGraph 方法调用现在使用默认参数值，图表显示为一对红色和蓝色垂直条形。

- 7. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：修改调用 DrawGraph 方法的代码

- 1. 打开 MainWindow.xaml.cs 文件。

- 2. 在 FindGCD_Click 方法中，找到 Modify the call to DrawGraph to use the optional parameters 注释，并按以下方式修改 DrawGraph 方法调用以使用 orientation、colorEuclid 和 colorStein 可选参数：

  - a. orientation—设置为 chartOrientation 列表框的选定值。
  - b. colorEuclid—设置为 euclidColor 列表框的选定项。
  - c. colorStein—设置为 steinColor 列表框的选定项。

这些列表框已包含在用户界面中；它们出现在窗口的左下角。用户可以选择这些列表框中的值以更改显示图表的外观。

- 3. 生成解决方案并纠正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484

- 6. 在 Euclid 列表框中选择绿色，在 Stein 列表框中选择黑色，在 Orientation 框中选择水平，然后单击 Find GCD (2 Integers)。图表应使用指定的颜色和方向显示。

- 7. 关闭 GreatestCommonDivisor 应用程序。

## 练习 5：求解联立方程（可选）

在本练习中，您将编写一个方法来求解带有四个变量（w、x、y 和 z）的联立线性方程。您将使用 WPF 应用程序获取用户输入（w、x、y 和 z 的系数以及四个方程的结果）以模拟设备捕获的数据，并调用该方法。该方法将使用高斯消元法（求解联立线性方程的一种知名算法）生成 w、x、y 和 z 的解，并将其作为数组返回。WPF 应用程序随后将显示这些值。

### 场景

Fabrikam, Inc. 生产的一种工程应用程序的关键要求是能够根据各种测量设备捕获的部分数据求解联立线性方程。

假设您需要根据以下代码示例中的方程求解 x、y 和 z 的值。

| 2x + y - z = 8 | (方程 E1) |
| -3x - y + 2z = -11 | (方程 E2) |
| -2x + y + 2z = -3 | (方程 E3) |

求解这些方程的方法（称为高斯消元法）步骤如下。

- 1. 从方程 E2 和 E3 中消元 x：

  - 要从 E2 中消元 x，请计算 (3 + 2) × E1 + E2

    E2 中 x 的系数是 E1 中 x 系数的 -(3 + 2) 倍，因此将 E1 乘以 (3 + 2) 并加上 E2 可从 E2 中消去 x。

  - 要从 E3 中消去 x，请计算 E1 + E3





E3 中 x 的系数是 E1 中 x 系数的 -1 倍，因此将 E1 加到 E3 会从 E3 中消去 x。

结果如下面的代码示例所示。

```
2x + y - z = 8       (E1)
(1/2)y + (1/2)z = 1  (E2)
2y + z = 5           (E3)
```

- 2. 接下来，从 E3 中消去 y：
  - • 要从 E3 中消去 y，请计算 -4 x E2 + E3

E3 中 y 的系数是 E2 中 y 系数的四倍，因此将 E2 乘以 -4 并加上 E3 会从 E3 中消去 y。

结果如下面的代码示例所示。

```
2x + y - z = 8       (E1)
(1/2)y + (1/2)z = 1  (E2)
-z = 1               (E3)
```

方程现在处于三角形形式——第一个方程有三个未知数，第二个方程有两个，第三个方程有一个。

- 3. 求解 E3 并计算 z 的值，如下面的代码示例所示。

```
z = -1       (E3)
```

- 4. 将 z 的值代入 E2 以计算 y 的值，如下面的代码示例所示。

```
(1/2)y - 1/2 = 1   =>
(1/2)y = 3/2       =>
y = 3              (E2)
```

- 5. 将 z 和 y 的值代入 E1 以计算 x 的值，如下面的代码示例所示。

```
2x + 3 + 1 = 8     =>
2x = 4             =>
x = 2              (E1)
```

此过程称为回代。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 创建用于复制数组的方法。
- 3. 将方程转换为三角形形式。
- 4. 执行回代。
- 5. 测试解决方案。

## 任务 1：打开入门项目

- 1. 在 E:\Labfiles\Lab 3\Ex5\Starter 文件夹中打开 SimultaneousEquations 解决方案。

- 2. 打开 MainWindow.xaml 文件。

这是一个与之前练习所用应用程序不同的应用程序。它是一个 WPF 应用程序，使用户能够输入包含四个变量（w、x、y 和 z）的四个联立方程的系数，然后使用高斯消元法求解这些方程。结果显示在屏幕的下半部分。

## 任务 2：创建用于复制数组的方法

- 1. 打开 Gauss.cs 文件。

此文件包含一个名为 Gauss 的类，该类提供一个名为 SolveGaussian 的方法。该方法接受两个数组作为参数：

- 包含用户为每个方程指定的变量 w、x、y 和 z 的系数的双精度浮点数二维数组。
- 包含用户指定的每个方程结果的双精度浮点数数组（等号右侧的值）。

该方法返回一个双精度浮点数数组，该数组将填充提供这些方程解的 w、x、y 和 z 的值。

您将在本练习中实现此方法的主体。

- 2. 在 Gauss 类中，找到 TODO Exercise 5, Task 2 注释。删除此注释并声明一个名为 DeepCopy1D 的私有静态方法。该方法应接受并返回一个双精度浮点数数组。

SolveGaussian 方法将复制作为参数传入的数组，以避免更改用户提供的原始数据。

- 3. 在 DeepCopy1D 方法中，添加代码以创建传入方法的一维数组的深拷贝。您的代码应执行以下任务：

  - a. 创建并初始化一个与传入数组具有相同列数的数组。
  - b. 将作为参数传入的数组中的值复制到新数组中。
  - c. 返回新数组。

- 4. 在 Gauss 类中，声明另一个名为 DeepCopy2D 的私有静态方法。该方法应接受并返回一个双精度浮点数二维数组。

- 5. 在 DeepCopy2D 方法中，添加代码以创建传入方法的二维数组的深拷贝。您的代码应执行以下操作：

  - a. 创建并初始化一个与传入数组具有相同列数和行数的数组。
  - b. 将作为参数传入的数组中的值复制到新数组中。
  - c. 返回新数组。

## 任务 3：将方程转换为三角形形式

- 1. 在 SolveGaussian 方法中，使用 DeepCopy1D 和 DeepCopy2D 方法创建 rhs 和 coefficients 数组的深拷贝。

- 2. 找到 Convert the equation to triangular form 注释，并添加代码以将 coefficients 和 rhs 数组副本所代表的方程转换为三角形形式。

> 注意：Gauss 类定义了一个名为 numberOfEquations 的常量整数，用于指定应用程序可以求解的系数数量。

## 任务 4：执行回代

- 在 Gauss 类的 SolveGaussian 方法中，找到 Perform the back substitution and return the result 注释，然后添加代码以执行回代。为此，您需要从只有一个未知数的方程开始逆向求解，并代入每个阶段计算出的值来求解其余方程。

## 任务 5：测试解决方案

- 1. 打开 MainWindow.xaml.cs 文件。

- 2. 在 MainWindow 类中，找到 TODO Exercise 5, Step 5 注释，并添加代码以调用 SolveGaussian 方法。使用 coefficients 和 rhs 变量作为参数，并将 answers 数组设置为结果。

- 3. 运行 GaussianElimination 应用程序。

- 4. 在 GaussianElimination 应用程序的 MainWindow 窗口中，输入以下方程，然后单击 Solve。

注意：如果下面的方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

```
2w + x - y + z = 8
-3w - x + 2y + z = -11
-2w + x - 2y = -3
3w - x + 2y - 2z = -5
```

验证是否显示以下结果：

```
w = 4
x = -17
y = -11
z = 6
```

- 5. 尝试其他方程。请注意，并非所有方程组都有解。您的代码如何处理这种情况？

- 6. 关闭 MainWindow 窗口。

- 7. 关闭 Visual Studio。

## 模块 4

## 实验说明：处理异常

内容：

- 练习 1：使方法安全 4
- 练习 2：检测异常情况 8
- 练习 3：检查数值溢出 12

### 实验：处理异常

- 练习 1：使方法安全
- 练习 2：检测异常情况
- 练习 3：检查数值溢出

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：60 分钟

### 目标

完成本实验后，您将能够：

- 添加代码以使方法安全。
- 向方法添加代码以检测条件，如果满足该条件则引发异常。
- 添加代码以使用 checked 关键字来测试数值溢出。

### 简介

在本实验中，您将捕获和处理方法中可能发生的异常。您还将使用 finally 构造来实现即使发生异常也会运行的代码。您还将添加代码，如果在方法中检测到错误条件则引发异常。最后，您将在应用程序中启用整数溢出检查。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_71_0.png)

Fabrikam, Inc. 生产一系列高度敏感的测量设备，这些设备可以重复测量对象并捕获数据。

异常处理和资源管理是 Fabrikam, Inc. 开发的所有应用程序的关键部分。在驱动大型机器的软件中未能正确处理异常可能会导致危及生命的情况。即使在较小、不那么关键的科学设备中，未处理的异常也可能导致数据丢失并需要重复实验。

### 练习 1：使方法安全

在本练习中，您将向应用程序添加安全功能，以确保即使发生一个或多个异常，它仍能继续运行。代码本身位于充当测试框架的 Windows Presentation Foundation (WPF) 应用程序中。

### 场景

Fabrikam, Inc. 提供智能切换设备，可监控环境中的关键条件（例如温度超过指定



值)，并触发关闭操作。这些切换设备用于能源行业的应用中，以启动核反应堆的关闭。不言而喻，这些设备的正确运行至关重要。Fabrikam, Inc. 正在开发一种新型切换设备，并要求你编写控制其操作的部分软件。已为你提供执行关闭操作的代码。该代码包含若干步骤，且必须全部运行。如果任何步骤失败，代码必须报告失败，但继续执行下一步。

本练习的主要任务如下：

- 1. 打开 Failsafe 解决方案并运行应用程序。
- 2. 检查 Switch 类。
- 3. 处理 Switch 类抛出的异常。
- 4. 测试应用程序。

## 任务 1：打开 Failsafe 解决方案并运行应用程序

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 4\Ex1\Starter 文件夹中的 Failsafe 解决方案。
- 4. 运行 Failsafe 项目并反复单击关闭，直到发生异常。

> **注意：** Switch 类旨在随机抛出异常，因此您第一次单击按钮时可能不会遇到异常。反复单击关闭按钮，直到发生异常。

## 任务 2：检查 Switch 类

- 1. 如果尚未打开，请在 Visual Studio 中打开 Switch.cs 文件。
- 2. 检查 Switch 类。

请注意，该类包含多个方法，每个方法都可能根据随机数生成的结果抛出至少一个异常。请注意文件底部中 Switch 类可抛出的每个自定义异常的定义。这些是非常基本的异常类，仅封装一条错误消息。

## 任务 3：处理 Switch 类抛出的异常

SwitchTestHarness 项目包含对 SwitchDevice 类的引用，并调用 Switch 类中的每个方法以模拟轮询多个传感器和诊断设备。目前，该项目不包含异常处理，因此当发生异常时，应用程序将失败。您必须向 SwitchTestHarness 项目添加异常处理代码，以保护应用程序免受 Switch 类抛出的异常的影响。

- 1. 在 Visual Studio 中打开 MainWindow.xaml.cs 文件。

- 2. 在 MainWindow 类中，找到 Button1_Click 方法。当用户单击关闭按钮时，该方法将运行。

- 3. 删除注释 TODO - Add exception handling，然后找到注释 Step 1 - disconnect from the Power Generator 和 Step 2 - Verify the status of the Primary Coolant System。将这些注释之间的代码放入 try/catch 块中，以捕获 SwitchDevices.PowerGeneratorCommsException 异常。这是 DisconnectPowerGenerator 方法可能抛出的异常。

- 4. 在 catch 块中，添加代码以向 textBlock1 控件追加一行文本，消息为 "*** Exception in step 1."，然后是异常的 Message 属性的内容。Message 属性包含 Switch 对象抛出异常时指定的错误消息。

> **提示：** 要向 TextBlock 控件追加一行文本，请使用控件 Text 属性上的 += 运算符。

- 5. 将注释 Step 2 - Verify the status of the Primary Coolant System 和 Step 3 - Verify the status of the Backup Coolant System 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，遵循与步骤 3 相同的模式，在 textBlock1 控件中新行打印一条消息（请注意，这是关闭过程的步骤 2，而不是步骤 1）。

- 6. 将注释 Step 3 - Verify the status of the Backup Coolant System 和 Step 4 - Record the core temperature prior to shutting down the reactor 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 3）。

- 7. 将注释 Step 4 - Record the core temperature prior to shutting down the reactor 和 Step 5 - Insert the control rods into the reactor 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 4）。

- 8. 将注释 Step 5 - Insert the control rods into the reactor 和 Step 6 - Record the core temperature after shutting down the reactor 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.RodClusterReleaseException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 5）。

- 9. 将注释 Step 6 - Record the core temperature after shutting down the reactor 和 Step 7 - Record the core radiation levels after shutting down the reactor 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 6）。

- 10. 将注释 Step 7 - Record the core radiation levels after shutting down the reactor 和 Step 8 - Broadcast "Shutdown Complete" message 之间的代码放入 try/catch 块中，以捕获 SwitchDevices.CoreRadiationLevelReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 7）。

- 11. 将注释 Step 8 - Broadcast "Shutdown Complete" message 之后的两条语句放入 try/catch 块中，以捕获 SwitchDevices.SignallingException 异常。在每个异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 8）。

- 12. 生成解决方案并更正任何错误。

## 任务 4：测试应用程序

运行应用程序，然后单击 **关闭** 按钮。检查 MainWindow 窗口中显示的消息，并验证现在已捕获并报告异常。

> **注意：** **Switch** 类会像之前一样随机生成异常，因此您第一次单击按钮时可能看不到任何异常消息。重复单击按钮并检查输出的过程，直到出现异常消息。

## 练习 2：检测异常条件

在此练习中，您将修改一个方法，以便在使用包含错误或无效数据的参数调用它时，该方法会抛出 **ArgumentException** 异常。

## 场景

Fabrikam, Inc. 生产的一种工程设备执行涉及矩阵的多个计算。这些矩阵表示多维网格范围内一组点的坐标。设备本身收集这些点的数据并构建矩阵。然后，它使用 **C#** 方法将它们相乘以生成一组新的数据点。在正常操作下，任何矩阵中的任何数据项都不应为负数。但是，有时设备捕获的数据包含错误——如果设备检测到超出范围的值，它会为数据点生成值 -1。不幸的是，用于相乘矩阵的代码未能检测到此条件，并计算出错误的结果。已为您提供此代码的副本，作为嵌入在 WPF 应用程序中的方法。

本练习的主要任务如下：

- 1. 打开 **MatrixMultiplication** 解决方案。
- 2. 在 **MatrixMultiply** 方法中添加抛出异常的代码。
- 3. 处理 **MatrixMultiply** 方法抛出的异常。
- 4. 实现测试用例并测试应用程序。





### 任务 1：打开 MatrixMultiplication 解决方案

- 1. 在 Visual Studio 中，打开 E:\Labfiles\Lab 4\Ex2\Starter 文件夹中的 MatrixMultiplication 解决方案。
- 2. 打开 Matrix.cs 文件，然后找到 MatrixMultiply 方法。

MatrixMultiply 方法执行将作为参数传递的两个矩阵相乘并返回结果的算术运算。

目前，该方法接受任何大小的矩阵，并在计算结果之前不对方法中的数据进行验证。您将添加检查，以确保两个矩阵兼容（第一个矩阵的列数等于第二个矩阵的行数），并且两个矩阵中没有任何值为负数。

如果矩阵不兼容，或其中任何一个包含负值，该方法必须引发异常。

### 任务 2：在 MatrixMultiply 方法中添加引发异常的代码

- 1. 在 MatrixMultiply 方法中，找到并删除注释 TODO - 评估输入矩阵的兼容性。在注释块下方，添加代码以执行以下操作：

- a. 比较 matrix1 中的列数与 matrix2 中的行数。

- b. 如果值不相等，则引发 ArgumentException 异常。异常消息应指定列数和行数应匹配。

提示：可以通过检查第一个维度的长度来获取矩阵中的列数。可以通过检查第二个维度的长度来获取矩阵中的行数。

- 2. 找到并删除注释 TODO - 评估矩阵数据点是否存在无效数据。此时，该方法遍历每个矩阵中的数据点，将 matrix1 中每个单元格的值与 matrix2 中相应单元格的值相乘。在注释块下方添加代码以执行以下操作：

- a. 检查 **matrix1** 中当前列和行的值是否大于零。cell 和 row 变量包含应检查的列和行。

- b. 如果值不大于零，则引发 **ArgumentException** 异常。异常应包含消息“Matrix1 contains an invalid entry in cell[x, y]”，其中 x 和 y 是单元格的列和行值。

提示：使用 **String.Format** 方法构造异常消息。

- 3. 添加另一块代码以检查 **matrix2** 中当前列和行的值是否大于零。如果不是，则引发带有消息“Matrix2 contains an invalid entry in cell[x, y]”的 **ArgumentException** 异常。column 和 cell 变量包含应检查的列和行。

### 任务 3：处理 MatrixMultiply 方法引发的异常

- 1. 在设计视图窗口中打开 MainWindow WPF 窗口并检查该窗口。

此窗口提供用户界面，使用户能够输入要相乘的两个矩阵的数据。用户单击 **计算** 按钮来计算并显示结果。

- 2. 打开 MainWindow WPF 窗口的代码文件。

- 3. 在 **MainWindow** 类中，找到 **ButtonCalculate_Click** 方法。当用户单击 **计算** 按钮时，此方法将运行。

- 4. 在 **ButtonCalculate_Click** 方法中，找到调用 **Matrix MatrixMultiply** 方法的代码行，并将此代码行括在 try/catch 块中，该块捕获名为 ex 的 **ArgumentException** 异常。

- 5. 在 catch 块中，添加一条语句，显示包含异常对象的 **Message** 属性内容的消息框。

提示：可以使用 **MessageBox.Show** 方法显示消息框。将要显示的消息指定为传递给此方法的字符串参数。

- 6. 生成解决方案并更正任何错误。

- 7. 不调试启动应用程序。

- 8. 在 MainWindow 窗口中，在第一个下拉列表框中选择矩阵 1: 2 列，在第二个下拉列表框中选择矩阵 1: 2 行，然后在第三个下拉列表框中选择矩阵 2: 2 列。

这将创建一对用零初始化的 2 x 2 矩阵。

- 9. 在两个矩阵的单元格中输入一些非负值，然后单击计算。

验证结果是否已计算并显示，并且未发生异常。

- 10. 在任一矩阵的单元格中输入一个或多个负值，然后再次单击计算。

验证是否显示了适当的异常消息，并且它标识了出错的矩阵和单元格。

- 11. 关闭 MainWindow 窗口并返回到 Visual Studio。

该应用程序引发和捕获异常，因此您需要测试应用程序是否按预期工作。虽然可以使用应用程序界面测试负数据点，但用户界面不允许您创建不同维度的数组。因此，已为您提供了单元测试用例，这些用例将使用会导致异常的数据调用 MatrixMultiply 方法。这些测试已创建；您只需运行它们以验证代码是否按预期工作。

### 任务 4：实现测试用例并测试应用程序

- 1. 在 Matrix 单元测试项目中，打开 MatrixTest 类，然后检查 MatrixMultiplyTest1 方法。

MatrixMultiplyTest1 方法创建四个矩阵：matrix1、matrix2、expected 和 actual。matrix1 和 matrix2 矩阵是在测试期间传递给 MatrixMultiply 方法的输入矩阵。expected 矩阵包含矩阵乘法的预期结果，actual 矩阵存储 MatrixMultiply 方法调用的结果。该方法在使用一系列 Assert 语句验证 expected 和 actual 矩阵是否相同之前调用 MatrixMultiply 方法。

此测试方法已完成，无需进一步操作。

- 2. 检查 MatrixMultiplyTest2 方法。

此方法创建两个兼容矩阵，但 matrix2 包含负值。这应导致 MatrixMultiply 方法引发异常。

MatrixMultiplyTest2 方法带有 ExpectedException 特性前缀，指示测试方法预期会导致 ArgumentException 异常。如果测试未导致此异常，则测试将失败。

- 3. 检查 MatrixMultiplyTest3 方法。

此方法创建两个不兼容矩阵并将其传递给 MatrixMultiply 方法，该方法应因此引发 ArgumentException 异常。同样，该方法带有 ExpectedException 特性前缀，指示如果未引发此异常，测试将失败。

- 4. 运行解决方案中的所有测试，并验证所有测试是否都正确执行。

## 练习 3：检查数值溢出

在此练习中，您将检查如果整数计算导致数值溢出，默认情况下会发生什么。然后，您将修改应用程序以检查数值溢出异常并重复计算。

### 场景

测量设备的一部分软件执行整数乘法，但使用的整数值可能非常大。您希望确保软件不会生成由数值溢出引起的错误。

此练习的主要任务如下：

- 1. 打开 IntegerOverflow 解决方案。
- 2. 添加 checked 块。
- 3. 测试应用程序。

### 任务 1：打开 IntegerOverflow 解决方案

- 1. 在 E:\Labfiles\Lab 4\Ex3\Starter 文件夹中打开 IntegerOverflow 解决方案。

- 2. 运行应用程序，然后单击 Multiply。观察显示的结果，并注意它是不正确的。

该应用程序将 2147483647 乘以 2，并显示结果 -2。这是因为乘法导致整数数值溢出。默认情况下，此类溢出错误不会导致异常。但是，在许多情况下，捕获溢出错误比让应用程序使用不正确的数据继续运行要好。

- 3. 在 Visual Studio 中，在调试菜单上，单击停止调试。

### 任务 2：添加 checked 块

- 1. 在解决方案资源管理器中，打开 MainWindow.xaml.cs 文件。

- 2. 找到 DoMultiply_Click 方法

当用户单击 Multiply 按钮时，此方法将运行。

- 3. 删除 TODO - 将乘法放在 checked 块中 注释。在执行乘法操作的代码行周围添加 try/catch 块，然后捕获 OverflowException 异常。

- 4. 在 try 块内，在执行乘法算术运算的代码行周围添加 checked 块。

- 5. 生成解决方案并更正任何错误。

### 任务 3：测试应用程序

- 1. 启动应用程序。

- 2. 单击 Multiply。验证应用程序现在是否显示一条消息，告知您算术运算导致了溢出。

- 3. 单击确定，关闭 MainWindow 窗口，然后返回到 Visual Studio。

- 4. 关闭 Visual Studio。





## 模块 5

## 实验说明：读取和写入文件

- 内容：
- 练习 1：构建简单的文件编辑器 4
- 练习 2：使编辑器支持 XML 10

## 实验：读取和写入文件

- 练习 1：构建简单的文件编辑器
- 练习 2：使编辑器支持 XML

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：45 分钟**

### 目标

完成本实验后，您将能够：

- 使用 File 类读取和写入数据。
- 使用 FileStream 类读取和写入数据。

### 简介

在本实验中，您将使用 System.IO 命名空间中的 File 类读取和写入文件系统上文件中的数据。然后，您将使用流类处理此文件。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_84_0.png)

Fabrikam, Inc. 生产一系列高度灵敏的测量设备，这些设备可以重复测量对象并捕获数据。

Fabrikam, Inc. 构建的许多机器人设备都使用存储在设备上的文本文件中保存的指令进行控制。您被要求编写一个简单的应用程序，用户可以使用该应用程序打开、显示和编辑其中一个文本文件（设备上未安装记事本）。该应用程序将在设备上运行，并使用设备内置的小屏幕和键盘。该应用程序必须易于使用，并包含完整的异常处理。

## 练习 1：构建简单的文件编辑器

在本练习中，您将向可用于编辑文本文件的简单 WPF 应用程序添加功能。WPF 应用程序希望用户使用“打开文件”常用对话框输入文本文件的名称和路径。然后，应用程序将打开此文件并在 WPF 窗体上的文本框中显示其内容。用户可以编辑此文本，然后将修改后的文本保存回文件。

此应用程序的用户界面已完成，但您将实现逻辑，使用户能够指定要编辑的文件，并加载和保存文件。

本练习的主要任务如下：

- 1. 打开 SimpleEditor 项目。
- 2. 显示一个对话框以接受用户输入的文件名。
- 3. 实现一个新类以读取和写入文件中的文本。
- 4. 更新 MainWindow 事件处理程序以使用 TextFileOperations 类。
- 5. 实现测试用例。

## 任务 1：打开 SimpleEditor 项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio® 2010。
- 3. 打开 E:\Labfiles\Lab 5\Ex1\Starter 文件夹中的 SimpleEditor 解决方案。

## 任务 2：显示对话框以接受用户输入的文件名

- 1. 显示 MainWindow.xaml 窗口。

  MainWindow 窗口实现了一个非常简单的文本编辑器。窗口的主要部分包含一个文本框，用户可以使用该文本框显示和编辑文本。“打开”按钮使用户能够打开文件，“保存”按钮使用户能够将文本的更改保存回文件。您将添加实现这两个按钮逻辑的代码。
- 2. 查看任务列表。
- 3. 找到任务 TODO - 实现获取文件名的方法。双击此任务。

  此任务位于 MainWindow.xaml.cs 类文件中。
- 4. 删除注释，然后定义一个名为 GetFileName 的新私有方法，该方法不接受参数，并返回一个字符串值，该值包含用户指定的文件名。
- 5. 在方法体中，声明一个名为 `fname` 的新字符串成员，然后使用 `String.Empty` 值对其进行初始化。
- 6. 在文件顶部 using 语句集合的末尾，添加一条语句以将 `Microsoft.Win32` 命名空间引入作用域。
- 7. 在 `GetFileName` 方法中，在声明 `fname` 变量的语句之后，向方法添加代码以执行以下操作：
    - a. 创建 `OpenFileDialog` 对话框的新实例，名为 `openFileDlg`。
    - b. 将 `openFileDlg` 的 `InitialDirectory` 属性设置为指向 `E:\Labs\Lab 5\Ex1\Starter` 文件夹。

> 注意：在代码中包含文件路径时，应将字符串前缀设置为 `@` 符号。此符号指示 C# 编译器将任何 `\` 字符视为文本而非转义字符。

    - c. 将 `openFileDlg` 的 `DefaultExt` 属性设置为 `".txt"`；
    - d. 将 `openFileDlg` 的 `Filter` 属性设置为 `"Text Documents (.txt)|*.txt"`。
- 8. 添加代码以执行以下任务：
    - a. 调用 `openFileDlg` 的 `ShowDialog` 方法，然后保存结果。

> 注意：`ShowDialog` 返回的值是可为 null 的布尔值，因此请将结果保存在可为 null 的布尔变量中。

    - b. 如果结果为 `true`，则将 `openFileDlg` 的 `FileName` 属性的值赋给 `fname` 变量。
- 9. 在方法末尾，返回 `fname` 变量中的值。

## 任务 3：实现新类以读取和写入文件中的文本

- 1. 向 `FileEditor` 项目添加一个名为 `TextFileOperations` 的新类。

您将使用此类封装一些常见的文件操作。此方案使您能够更改读取或写入文件的方式，而不会影响应用程序的其余部分。

- 2. 在类文件顶部，添加一条语句以将 System.IO 命名空间引入作用域。
- 3. 在 TextFileOperations 类中，添加一个名为 ReadTextFileContents 的公共静态方法。该方法应接受名为 fileName 的字符串参数，并返回一个字符串对象。
- 4. 在 ReadTextFileContents 方法中，添加代码以返回 fileName 参数中指定路径的文本文件的全部内容。

提示：使用 File 类的静态 ReadAllText 方法。

- 5. 在 ReadTextFileContents 方法下方，添加一个名为 WriteTextFileContents 的公共静态方法。该方法不应返回值类型，并应接受以下参数：
    - a. 名为 fileName 的字符串参数。
    - b. 名为 text 的字符串参数。
- 6. 在 WriteTextFileContents 方法中，添加代码以将 text 参数中包含的文本写入 fileName 参数中指定的文件。

提示：使用 File 类的静态 WriteAllText 方法。

- 7. 生成解决方案并更正任何错误。

## 任务 4：更新 MainWindow 事件处理程序以使用 TextFileOperations 类

- 1. 在任务列表中，找到任务 TODO - 更新 OpenButton_Click 方法。双击此任务。

  此任务位于 MainWindow 类的 OpenButton_Click 方法中。
- 2. 删除注释，然后添加代码以执行以下任务：
    - a. 调用 GetFileName 方法。将方法的结果存储在 fileName 成员中。
- 3. 在任务列表中，找到 TODO - 更新 SaveButton_Click 方法。双击此任务。

  此任务位于 MainWindow 类的 SaveButton_Click 方法中。
- 4. 在 SaveButton_Click 方法中，删除注释，然后添加代码以执行以下任务：
    - a. 检查 fileName 成员不是空字符串。
    - b. 如果 fileName 不是空字符串，则调用 TextFileOperations 类的静态 WriteTextFileContents 方法。将 fileName 和编辑器 TextBox 控件的 Text 属性作为参数传递。
- 5. 生成解决方案并更正任何错误。
- 6. 启动应用程序而不进行调试。
- 7. 在 MainWindow 窗口中，单击“打开”。
- 8. 在“打开”对话框中，移动到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹，单击 Commands.txt，然后单击“打开”。
- 9. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在编辑器 TextBox 控件中。

```
Move x, 10
Move y, 20
If x < y Add x, y
If x > y & x < 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。

- 10. 将 Store 30 行更改为 Save 50，然后单击“保存”。
- 11. 关闭 MainWindow 窗口。
- 12. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹。
- 13. 使用记事本打开 Commands.txt 文件。
- 14. 在记事本中，验证文件的最后一行是否包含文本 Save 50。





- 15. 关闭记事本并返回到 Visual Studio。

### 任务 5：实现测试用例

- 1. 在任务列表中，找到任务 TODO - 完成单元测试。双击此任务。

  此任务位于 TextFileOperationsTest 类中。

- 2. 删除注释。

- 3. 检查 ReadTextFileContentsTest1 方法，然后取消注释被注释的行。

  此方法创建三个字符串：

  - a. fileName 字符串包含预写文件的路径，该文件包含特定内容。
  - b. expected 字符串包含预写文件的内容，包括格式和转义字符。
  - c. actual 字符串通过调用你刚刚实现的 ReadTextFileContents 方法进行初始化。

  测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同。

- 4. 检查 WriteTextFileContentsTest1 方法，然后取消注释被注释的行。

  此方法创建两个字符串：

  - a. fileName 字符串包含不存在文件的路径，该方法在运行时会创建该文件。
  - b. text 字符串包含方法将写入文件的一些文本。

  该方法调用 WriteTextFileContents 方法，将 fileName 和 text 字符串作为参数传递。这会在指定位置创建文件并向其中写入内容。随后，该方法通过调用 File.ReadAllText 方法并从写入的文件中读取文本来创建另一个字符串 expected。然后，该方法检查 text 字符串和 expected 字符串是否相同，之后删除测试期间创建的文件。

- 5. 运行解决方案中的所有测试，并验证所有测试是否正确执行。

## 练习 2：使编辑器支持 XML

控制机器人设备的应用程序从文件中读取指令，然后将其编码为 XML 文档，再将其传递给设备上的指令执行模块。例如，假设一个文本文件包含以下代码示例中的指令。

```
Move x, 10
Move y, 20
If x < y Add x, y
If x > y Sub x, y
Store 30
```

控制应用程序将它们包裹在一对 XML 标签中，如以下代码示例所示。

```
<ControlApplication>
    <Instructions Code = "
        Move x, 10
        Move y, 20
        If x < y Add x, y
        If x > y Sub x, y
        Store 30
    "/>
</ControlApplication>
```

然而，这些指令中的一些数据可能包含 ">" 和 "<" 等字符，这些字符可能被误解为 XML 标签而非数据。

在本练习中，你将修改 WPF 应用程序，以便在读取文本文件时查找包含 XML 标签的数据，并在显示前将此数据编码为 XML 转义序列。例如，"<" 字符将被替换为 "&lt;"，">" 符号将被替换为 "&gt;"，以此类推。WPF 应用程序将使用文件流来读取数据。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 TextFileOperations 类添加一个新方法来过滤 XML 字符。
- 3. 更新用户界面以调用新方法。
- 4. 实现测试用例。

### 任务 1：打开入门项目

- • 在 E:\Labfiles\Lab 5\Ex2\Starter 文件夹中打开 SimpleEditor 解决方案。

此项目是练习 1 中 SimpleEditor 项目的完成版本。

### 任务 2：向 TextFileOperations 类添加一个新方法来过滤 XML 字符

- 1. 查看任务列表。
- 2. 在任务列表中，找到任务 TODO - 在 TextFileOperations 类中实现新方法。双击此任务。此任务位于 TextFileOperations 类中。
- 3. 删除注释，然后添加一个名为 ReadAndFilterTextFileContents 的新公共静态方法。该方法应接受一个名为 fileName 的字符串参数，并返回一个字符串。
- 4. 在 ReadAndFilterTextFileContents 方法中，添加以下局部变量：

  - a. 一个名为 fileContents 的 StringBuilder 对象，初始化为 StringBuilder 类的新实例。
  - b. 一个名为 charCode 的整数变量。

- 5. 添加一条语句，使用 fileName 参数实例化一个名为 fileReader 的 StreamReader 对象。
- 6. 添加一个 while 语句，读取 StreamReader 对象中的每个字符，直到到达文件末尾。

> 提示：使用 StreamReader 类的 Read 方法从流中读取下一个字符。如果没有更多数据，此方法返回 -1。

- 7. 在 while 块中，添加一个评估 charCode 变量的 switch 语句。

在 switch 语句中，为下表中的每个字符添加 case 语句。在每个语句中，使用表中显示的替代表示形式追加 fileContent StringBuilder 对象。

| charCode | 标准表示 | 替代表示 |
|---|---|---|
| 34 | " (直引号) | &quot; |
| 38 | & (和号) | &amp; |
| 39 | ' (撇号) | &apos; |
| 60 | < (小于号) | &lt; |
| 62 | > (大于号) | &gt; |

- 8. 添加一个默认 case 语句，将从流中读取的实际字符追加到 fileContent StringBuilder 对象。

：**注意：** Read 方法将从文件中读取的值作为整数返回，并将其存储在 charCode 变量中。在将其追加到 StringBuilder 对象末尾之前，必须将此变量强制转换为字符。

- 9. 在方法末尾，将 fileContent StringBuilder 对象的内容作为字符串返回。

- 10. 生成解决方案并更正任何错误。

### 任务 3：更新用户界面以调用新方法

- 1. 在任务列表中，找到任务 TODO - 更新 UI 以使用新方法。双击此任务。

  此任务位于 MainWindow.xaml.cs 类的 OpenButton_Click 方法中。

- 2. 删除注释，然后修改调用 TextFileOperations.ReadTextFileContents 方法的代码行，改为调用 TextFileOperations.ReadAndFilterTextFileContents 方法。将 fileName 字段作为参数传递，然后将结果保存在编辑器 TextBox 控件的 Text 属性中。

- 3. 生成解决方案并更正任何错误。

- 4. 以非调试模式启动应用程序。

- 5. 在 MainWindow 窗口中，单击 Open。

- 6. 在打开对话框中，移动到 E:\Labfiles\Lab 5\Ex2\Starter 文件夹，单击 Commands.txt，然后单击 Open。

- 7. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在编辑器 TextBox 控件中。

```
Move x, 10
Move y, 20
If x &lt; y Add x, y
If x &gt; y Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。请注意，<、> 和 & 字符已被替换为文本 &lt;、&gt; 和 &amp;。

- 8. 关闭 MainWindow 窗口并返回到 Visual Studio。

### 任务 4：实现测试用例

- 1. 在任务列表中，找到任务 TODO - 完成单元测试。双击此任务。

此任务位于 TextFileOperationsTest 类中。

- 2. 检查 ReadAndFilterTextFileContentsTest 方法，然后取消注释被注释的行。

此方法创建三个字符串：

- a. filename 字符串包含预写文件的路径，该文件包含特定内容。

- b. expected 字符串包含预写文件的内容，包括格式和转义字符。

- c. actual 字符串通过调用你刚刚实现的 ReadAndFilterTextFileContents 方法进行初始化。

测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同。

此方法已完成，无需进一步操作。

- 3. 运行解决方案中的所有测试，并验证所有测试是否正确执行。

## 模块 6

## 实验说明：创建新类型

### 内容：

- 练习 1：使用枚举指定域 4
- 练习 2：使用结构体建模简单类型 8
- 练习 3：使用类建模更复杂的类型 10
- 练习 4：使用可空结构体 19





## 实验：创建新类型

- 练习 1：使用枚举指定域
- 练习 2：使用结构体建模简单类型
- 练习 3：使用类建模更复杂的类型
- 练习 4：使用可空结构体

登录信息

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：60 分钟

## 目标

完成本实验后，你将能够：

- 使用枚举指定域。
- 使用结构体建模简单类型。
- 使用类建模更复杂的类型。
- 使用可空结构体。

## 介绍

在本实验中，你将定义一个枚举，然后使用此类型创建变量。你还将定义一个结构体。最后，你将定义一个类，并使用结构体作为类中数据成员的类型。

## 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_97_0.png)

Fabrikam, Inc. 生产一系列高度灵敏的测量设备，可重复测量对象并捕获数据。

你正在构建一个应用程序，该应用程序支持一台用于对高层建筑、桥梁和其他关键结构建造用的梁进行应力测试的机器。

## 练习 1：使用枚举指定域

在本练习中，你将定义表示不同受力材料（不锈钢、铝、钢筋混凝土和钛）以及梁截面（I 型梁、箱形、Z 形和 C 形）的枚举。你还将定义另一个名为 TestResult 的枚举，用于表示应力测试的结果。

本练习的主要任务如下：

- 1. 打开枚举解决方案。
- 2. 向 StressTest 命名空间添加枚举。
- 3. 检索枚举值。
- 4. 显示选择结果。
- 5. 测试解决方案。

### 任务 1：打开枚举解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 在 E:\\Labfiles\\Lab 6\\Ex1\\Starter 文件夹中打开 Enumerations 解决方案。

### 任务 2：向 StressTest 命名空间添加枚举

- 1. 查看任务列表。
- 2. 找到 TODO - 实现 Material、CrossSection 和 TestResult 枚举任务，然后双击此任务。此任务位于 StressTestType.cs 文件中。
- 3. 在 StressTest 命名空间中，定义一个名为 Material 的新枚举。该枚举应具有以下值：
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete
  - d. Composite
  - e. Titanium
- 4. 在 Material 枚举下方，定义一个名为 CrossSection 的新枚举。该枚举应具有以下值：
  - a. IBeam
  - b. Box
  - c. ZShaped
  - d. CShaped
- 5. 在 CrossSection 枚举下方，定义一个名为 TestResult 的新枚举。该枚举应具有以下值：
  - a. Pass
  - b. Fail
- 6. 生成解决方案并更正任何错误。

### 任务 3：检索枚举值

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口。

TestHarness 项目的目的是使你能够显示每个枚举中的值。当应用程序运行时，三个列表将填充为每个枚举中定义的值。用户可以从每个列表中选择一项，应用程序将从相应的枚举构建一个字符串。

- 2. 在任务列表中，找到 TODO - 从 UI 检索用户选择任务，然后双击此任务。此任务位于 MainWindow.xaml.cs 类中。

- 3. 删除注释，并向 selectionChanged 方法添加代码以执行以下任务：

  - a. 创建一个名为 selectedMaterial 的 Material 对象，并将其初始化为 materials 列表框中 SelectedItem 属性的值。
  - b. 创建一个名为 selectedCrossSection 的 CrossSection 对象，并将其初始化为 crosssections 列表框中 SelectedItem 属性的值。
  - c. 创建一个名为 selectedTestResult 的 TestResult 对象，并将其初始化为 testresults 列表框中 SelectedItem 属性的值。

提示：ListBox 控件的 SelectedItem 属性具有 object 类型。将其分配给枚举变量时，必须将此属性强制转换为相应的类型。

### 任务 4：显示选择结果

- 1. 在 selectionChanged 方法中，在你在上一任务中添加的代码之后，添加一条语句来创建名为 selectionStringBuilder 的新 StringBuilder 对象。

- 2. 添加一个 switch 语句来计算 selectedMaterial 变量。在 switch 语句中，为 Material 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Material: <selectedMaterial>." 追加到 selectionStringBuilder 对象。使用下表中显示的 selectedMaterial 变量的相应值替换此字符串中的文本 "<selectedMaterial>"。

| Material 枚举值 | <selectedMaterial> 字符串 |
|---|---|
| Material.StainlessSteel | Stainless Steel |
| Material.Aluminum | Aluminum |
| Material.ReinforcedConcrete | Reinforced Concrete |
| Material.Composite | Composite |
| Material.Titanium | Titanium |

- 3. 添加另一个 switch 语句来计算 selectedCrossSection 变量。在此 switch 语句中，为 CrossSection 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Cross-section: <selectedCrossSection>" 追加到 selectionStringBuilder 对象。使用下表中显示的 selectedCrossSection 变量的相应值替换此字符串中的文本 "<selectedCrossSection>"。

| Material 枚举值 | <selectedCrossSection> 字符串 |
|---|---|
| CrossSection.IBeam | I-Beam |
| CrossSection.Box | Box |
| CrossSection.ZShaped | Z-Shaped |
| CrossSection.CShaped | C-Shaped |

- 4. 添加最后一个 switch 语句来计算 selectedTestResult 成员。在 switch 语句中，为 TestResult 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Result: <selectedTestResult>" 追加到 selectionStringBuilder 对象。使用下表中显示的 selectedTestResult 变量的相应值替换此字符串中的文本 "<selectedTestResult>"。

| Material 枚举值 | <selectedTestResult> 字符串 |
|---|---|
| TestResult.Pass | Pass |
| TestResult.Fail | Fail |

- 5. 在 selectionChanged 方法的末尾，添加代码以在 testDetails 标签的 Content 属性中显示使用 selectionStringBuilder 对象构建的字符串。

### 任务 5：测试解决方案

- 1. 生成应用程序并更正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，在 Material 列表中单击 Titanium，在 CrossSection 列表中单击 Box，然后在 Result 列表中单击 Fail。
      在窗口底部，验证标签是否已使用你的选择进行更新。
- 4. 通过从所有三个列表中选择更多值进行实验，并验证每次更改时标签是否都会更新以反映更改。
- 5. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2：使用结构体建模简单类型

在本练习中，你将定义一个名为 TestCaseResult 的类型，用于保存应力测试的结果。它将具有以下公共字段：

- Result : TestResult
- ReasonForFailure: string

此类型较小，因此最好实现为结构体。你将提供一个初始化这些字段的构造函数。

本练习的主要任务如下：

- 1. 打开结构体解决方案。
- 2. 添加 TestCaseResult 结构体。
- 3. 向用户界面项目添加 TestCaseResult 对象数组。
- 4. 使用数据填充结果数组。





- 5. 显示数组内容。
- 6. 测试解决方案。

## 任务 1：打开 Structures 解决方案

- 在 E:\Labfiles\Lab 6\Ex2\Starter 文件夹中打开 Structures 解决方案。

## 任务 2：添加 TestCaseResult 结构

- 1. 查看任务列表：
- 2. 在任务列表中，找到 TODO - 声明结构 任务，然后双击该任务。该任务位于 StressTestTypes.cs 文件中。
- 3. 删除注释，然后声明一个名为 TestCaseResult 的新结构。在 TestCaseResult 结构中，添加以下成员：
  - a. 一个名为 Result 的 TestResult 对象。
  - b. 一个名为 ReasonForFailure 的 string 对象。

## 任务 3：将 TestCaseResult 对象数组添加到用户界面项目

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口。

此项目模拟运行压力测试并显示结果。它跟踪成功和失败测试的数量，并且对于每个失败的测试，它显示失败原因。

- 2. 在任务列表中，找到 TODO - 声明 TestCaseResult 数组 任务，然后双击该任务。
- 3. 删除注释，然后声明一个名为 results 的新 TestCaseResult 对象数组。

## 任务 4：使用数据填充 results 数组

- 1. 在 RunTests_Click 方法中，在清除 reasonsList 列表的语句之后，添加代码以初始化 results 数组。将数组长度设置为 10。
- 2. 在创建数组的语句下方，添加代码以遍历数组中的项，并使用 TestManager 类的静态 GenerateResult 方法返回的值填充每一项。GenerateResult 方法模拟运行压力测试，并返回一个包含测试结果和任何失败原因的 TestCaseResult 对象。

## 任务 5：显示数组内容

- 找到注释 TODO - 显示 TestCaseResult 数据。删除注释，然后添加代码以遍历 results 数组。对于数组中的每个值，执行以下任务：
  - a. 计算结果值。如果结果值为 TestResult.Pass，则递增 passCount 值。
  - b. 如果结果值为 TestResult.Fail，则递增 failCount 值，并将 ReasonForFailure 字符串添加到窗口中显示的 reasonsList 列表框中。

注意：要向列表框添加项，请使用 ListBox.Items.Add 方法，并将要添加到列表的项作为参数传递给该方法。

## 任务 6：测试解决方案

- 1. 生成应用程序并更正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，单击 Run Tests。
- 验证是否显示 Successes 和 Failures 消息。还要验证如果发生故障，Failures 列表中是否出现消息。
- 4. 再次单击 Run Tests 以模拟运行另一批测试并显示这些测试的结果。
- 5. 关闭应用程序，然后返回 Visual Studio。

## 练习 3：使用类来建模更复杂的类型

在此练习中，您将定义另一个名为 StressTestCase 的类型，它表示梁的压力测试用例。此类型比 TestCaseResult 结构更复杂，最好作为类实现。StressTestCase 类将具有以下公共数据成员：

- girderMaterial: MaterialType
- crossSection: CrossSection
- lengthInMm: int
- heightInMm: int
- widthInMm: int
- testCaseResult: TestCaseResult

您还将定义两个构造函数：一个默认构造函数，用于将这些字段（testCaseResult 除外）初始化为默认值；以及一个重载构造函数，用于允许程序员指定非默认值。然后，您将向该类添加以下公共方法：

- PerformStressTest。此方法将模拟执行压力测试，并设置结果以指示测试是否通过或失败，以及失败原因。
- GetStressTestResult。此方法将返回 testCaseResult 字段的值。
- ToString。此方法将返回对象的字符串表示形式，用于显示目的。

此练习的主要任务如下：

- 1. 打开 Classes 解决方案。
- 2. 定义 StressTestCase 类。
- 3. 向类添加参数化构造函数和默认构造函数。
- 4. 向类添加 PerformStressTest 和 GetStressTestResult 方法。
- 5. 重写 ToString 方法以返回自定义字符串表示
- 6. 创建 StressTestCase 对象数组。
- 7. 显示 StressTestCases 集合。
- 8. 测试解决方案。
- 9. 检查并运行单元测试。

### 任务 1：打开 Classes 解决方案

- 在 E:\Labfiles\Lab 6\Ex3\Starter 文件夹中打开 Classes 解决方案。

### 任务 2：定义 StressTestCase 类

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口。此项目是前两个练习的测试套件的扩展版本。除了模拟压力测试结果外，它还显示被测梁的详细信息。
- 2. 查看任务列表。
- 3. 在任务列表中，找到 TODO - 添加 StressTestCase 类 任务，然后双击该任务。
- 4. 删除注释，然后添加代码以声明一个名为 StressTestCase 的公共类，并具有以下成员：
  - a. 一个名为 GirderMaterial 的 Material 对象。
  - b. 一个名为 CrossSection 的 CrossSection 对象。
  - c. 一个名为 LengthInMm 的整数。
  - d. 一个名为 HeightInMm 的整数。
  - e. 一个名为 WidthInMm 的整数。
  - f. 一个名为 TestCaseResult 的 TestCaseResult 对象。

### 任务 3：向类添加参数化构造函数和默认构造函数

- 1. 在成员声明下方，添加一个接受以下参数的 StressTestCase 类构造函数：
  - a. 一个名为 girderMaterial 的 Material 对象。
  - b. 一个名为 crossSection 的 CrossSection 对象。
  - c. 一个名为 lengthInMm 的整数。
  - d. 一个名为 heightInMm 的整数。
  - e. 一个名为 widthInMm 的整数。

在构造函数中，添加代码以将每个参数的值存储在相应的成员中。

提示：在构造函数中，为了清楚哪些项是成员变量，哪些项是参数，请对所有成员变量使用 **this** 关键字（表示当前对象）。

- 2. 在构造函数上方，添加一个默认构造函数。

提示：默认构造函数是不接受参数并实现创建类默认实例功能的构造函数。

在默认构造函数中，使用参数化构造函数和以下表中显示的数据，以默认值初始化 StressTestCase 对象的成员。

| 参数名 | 值 |
|---|---|
| girderMaterial | Material.StainlessSteel |
| crossSection | CrossSection.IBeam |
| lengthInMm | 4000 |
| heightInMm | 20 |
| widthInMm | 15 |

提示：请记住，您可以使用以下代码示例中的语法直接从一个构造函数调用另一个构造函数。

```
public MyDefaultConstructor() : this(parameter1, parameter2, ...)
{
    ...
}
```

### 任务 4：向类添加 PerformStressTest 和 GetStressTestResult 方法

- 1. 在类构造函数下方，添加代码以声明一个名为 PerformStressTest 的新方法。PerformStressTest 方法不应接受参数且不应返回值。

此方法将模拟执行压力测试，然后使用测试详细信息填充 StressTestCase 对象。

- 2. 在 PerformStressTest 方法中，创建一个名为 failureReasons 的字符串数组，包含以下值：
  - a. "Fracture detected"
  - b. "Beam snapped"
  - c. "Beam dimensions wrong"
  - d. "Beam warped"
  - e. "Other"

- 3. 添加一条语句，调用 Utility 类的静态 Rand 方法的 Next 方法。将值 10 作为参数传递。

> 注意：Utility.Rand.Next 方法接受一个整数参数，然后返回介于零和该整数参数值之间的随机整数值。在此情况下，该方法将返回 0 到 9 之间的整数。

如果 Rand 方法返回的值为 9，请添加代码以执行以下任务：

  - a. 将 TestCaseResult Result 成员值设置为 TestResult.Fail。
  - b. 调用 Utility.Rand.Next 方法，参数值为 5。将结果存储在名为 failureCode 的新整数成员中。
  - c. 将 TestCaseResult.ReasonForFailure 值设置为 failureReasons 数组中 failureCode 值所指示的值。

> 注意：此代码模拟测试用例失败的概率为 10%。failureReasons 数组包含五种可能的失败原因，此代码随机选择其中一种原因。





## 任务 5: 重写 ToString 方法以返回自定义字符串表示形式

- 4. 如果 Rand 方法返回的值不是 9，添加代码将 TestCaseResult 成员值设置为 TestResult.Pass。
- 5. 在 PerformStressTest 方法下方，添加一个名为 GetStressTestResult 的公共方法，该方法不接受参数并返回一个 TestCaseResult 对象。
- 6. 在 GetStressTestResult 方法中，添加代码以返回对 TestCaseResult 成员的引用。

- 1. 在 GetStressTestResult 方法下方，添加以下名为 ToString 的公共方法。

> **注意:** 此方法重写从 **object** 类型继承的 **ToString** 方法。您将在后续模块中了解更多关于继承的内容。

```
...
public class StressTestCase
{
    ...
    public override string ToString()
    {
    }
    ...
}
```

- 2. 在 ToString 方法中，添加代码以返回以下代码示例中显示格式的字符串，其中尖括号内的每个值都替换为类中的相应成员。

```
Material: <girderMaterial>, CrossSection: <crossSection>, Length: <lengthInMm>mm, Height: <heightInMm>mm, Width: <widthInMm>mm.
```

> **提示:** 使用 **String.Format** 方法构建字符串。

## 任务 6: 创建 StressTestCase 对象的数组

- 1. 在任务列表中，找到“创建示例 StressTestCase 对象的数组”任务，然后双击此任务。此任务位于 MainWindow.xaml.cs 类中。
- 2. 删除注释，并添加一个名为 CreateTestCases 的私有方法。CreateTestCases 方法不应接受参数并应返回 StressTestCase 对象的数组。
- 3. 在 CreateTestCases 方法中，添加代码以创建名为 stressTestCases 的 StressTestCase 对象数组。该数组应能容纳 10 个对象。
- 4. 添加代码以生成 10 个 StressTestCase 对象，并将每个对象存储在 stressTestCases 数组中。使用以下表格确定要为每个实例传递给构造函数的参数。

| 数组位置 | 材料 | 横截面 | 长度 | 高度 | 宽度 |
|---|---|---|---|---|---|
| 0 | 使用默认构造函数 | | | | |
| 1 | Material.Composite | CrossSection.CShaped | 3500 | 100 | 20 |
| 2 | 使用默认构造函数 | | | | |
| 3 | Material.Aluminium | CrossSection.Box | 3500 | 100 | 20 |
| 4 | 使用默认构造函数 | | | | |
| 5 | Material.Titanium | CrossSection.CShaped | 3600 | 150 | 20 |
| 6 | Material.Titanium | CrossSection.ZShaped | 4000 | 80 | 20 |
| 7 | Material.Titanium | CrossSection.Box | 5000 | 90 | 20 |
| 8 | 使用默认构造函数 | | | | |
| 9 | Material.StainlessSteel | CrossSection.Box | 3500 | 100 | 20 |

- 5. 在方法末尾，返回 stressTestCases 数组。

## 任务 7: 显示 StressTestCases 集合

- 1. 在任务列表中，找到“遍历 StressTestCase 示例并显示结果”任务，然后双击此任务。此任务位于 doTests_Click 方法中，该方法在用户单击“运行压力测试”时运行。
- 2. 删除注释，然后添加代码以调用 CreateTestCases 方法。将方法调用的结果存储在名为 stressTestCases 的新 StressTestCase 对象数组中。
- 3. 添加代码以创建名为 currentTestCase 的 StressTestCase 对象和名为 currentTestResult 的 TestCaseResult 对象。您将稍后添加代码来实例化这些对象。
- 4. 添加代码以遍历 stressTestCases 数组中的 StressTestCase 对象。对于每个 StressTestCase 对象，添加代码以执行以下任务：
- a. 将 currentTestCase 对象设置为引用 StressTestCase 对象。
- b. 在 currentTestCase 对象上调用 currentTestCase.PerformStressTest 方法。
- c. 将 currentTestCase 对象添加到窗口中显示的 testList 列表框。
- d. 调用 currentTestCase.GetStressTestResult 方法，并将结果存储在 currentTestResult 对象中。
- e. 将字符串添加到窗口中显示的 resultList 列表框。该字符串应由 currentTestResult.Result 值和 currentTestResult.ReasonForFailure 消息组成。

## 任务 8: 测试解决方案

- 1. 生成解决方案并更正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，单击“运行压力测试”。
- 验证“梁测试”列表包含不同梁组成的列表，且“结果”列表包含一系列测试结果。
- 4. 再次单击“运行压力测试”。您应该看到一组不同的结果。
- 5. 关闭应用程序，然后返回到 Visual Studio

## 任务 9: 检查并运行单元测试

- 1. 在任务列表中，找到“检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。
- 2. 检查 StressTestCaseConstructorTest 方法。
- 该方法使用参数化构造函数创建一个使用定义值的新 StressTestCase 对象。然后，该方法使用一系列 Assert 语句确保创建的对象的属性与传递给构造函数的值匹配。
- 3. 检查 StressTestCaseConstructorTest1 方法。
- 该方法使用默认构造函数创建一个新 StressTestCase 对象，不传递任何参数。然后，该方法使用一系列 Assert 语句确保创建的对象的属性与预期的默认值匹配。
- 4. 检查 GetStressTestResultTest 方法。
- 该方法创建一个新 StressTestCase 对象，然后通过调用 StressTestCase.GetStressTestResult 方法检索一个 TestCaseResult 对象。测试方法随后使用 Assert 语句确保 TestCaseResult.Result 和 TestCaseResult.ReasonForFailure 属性包含预期的值。
- 5. 检查 PerformStressTestTest 方法。
- 该方法创建一个 StressTestCase 对象，调用 PerformStressTest 方法，然后检索 TestCaseResult 对象。然后，该方法检查如果测试失败，TestCaseResult.ReasonForFailure 成员是否包含一些文本。如果测试通过，该方法使用 Assert 语句验证 ReasonForFailure 成员不包含任何数据。该方法迭代 30 次。
- 6. 检查 ToStringTest 方法。
- 该方法创建一个默认的 StressTestCase 对象，然后验证该对象的 ToString 方法是否返回包含正确详细信息的字符串。
- 7. 运行解决方案中的所有测试，并验证所有测试是否都成功执行。

## 练习 4: 使用可为 null 的结构

在此练习中，您将修改 StressTestCase 类的构造函数，以将 testCaseResult 字段初始化为 null（表示尚无结果）。但是，您不能将值类型字段或变量设置为 null 等引用值。因此，您将把 testCaseResult 字段转换为可为 null 的字段以支持 null 值。然后，您将修改 StressTestCase 类中的方法以及调用 GetStressTestResult 方法的测试工具（该方法显示测试用例的结果），以通过 Value 属性取消引用此结构的值。

此练习的主要任务如下：

- 1. 打开 NullableStructs 解决方案。
- 2. 修改 TestCaseResult 字段以使其可为 null。
- 3. 修改参数化构造函数以初始化 TestCaseResult 成员。
- 4. 修改 PerformStressTest 方法。
- 5. 修改 GetStressTestResult 方法。
- 6. 修改 GetStressTestResult 方法调用。
- 7. 测试解决方案。
- 8. 更新单元测试。

### 任务 1: 打开 NullableStructs 解决方案

- 在 E:\Labfiles\Lab 6\Ex4\Starter 文件夹中打开 NullableStructs 解决方案。

### 任务 2: 修改 TestCaseResult 字段以使其可为 null

- 1. 查看任务列表。
- 2. 在任务列表中，找到“使 TestCaseResult 可为 null”任务，然后双击此任务。此任务位于 StressTestTypes 类中。
- 3. 删除注释，然后修改 TestCaseResult 成员定义以允许其存储 null 值。





### Task 3: Modify the parameterized constructor to initialize the TestCaseResult member

- In the StressTest parameterized constructor, remove the comment TODO - Initialize TestCaseResult to null, and then add code to initialize the TestCaseResult member to null.

### Task 4: Modify the PerformStressTest method

- 1. In the PerformStressTest method, remove the comment TODO - Update the PerformStressTest method and work with the nullable type, and then add code to declare a new TestCaseResult variable named currentTestCase.
- 2. Modify the if statement to perform the following tasks:
  - a. In all instances, modify the currentTestCase object rather than the TestCaseResult member.
  - b. At the end of the if block, assign the currentTestCase object to the TestCaseResult member.
- 3. Modify the else block to perform the following tasks:
  - a. Modify the currentTestCase object rather than the TestCaseResult member.
  - b. At the end of the if block, store the currentTestCase object in the TestCaseResult member.

### Task 5: Modify the GetStressTestResult method

- In the GetStressTestResult method, modify the method definition to return a nullable TestCaseResult value.

### Task 6: Modify the GetStressTestResult method call

- 1. In the task list, locate the TODO - Modify call to GetStressTestResult method to handle nulls task, and then double-click this task.
- 2. Remove the comment, and then modify the code to create a nullable TestCaseResult object named currentTestResult.
- 3. In the for block, after retrieving the value of the currentTestResult object from the currentStressTest.GetStressTestResult method, add code to check whether the currentTestResult object contains a value. If a value exists, add a string that contains the StressTestResult Result and ReasonForFailure properties to the resultList box.

### Task 7: Test the solution

- 1. Build the solution and correct any errors.
- 2. Run the application.
- 3. In the MainWindow window, click Run Stress Tests. Verify that the application functions in the same way as before.
- 4. Close the application, and then return to Visual Studio.

### Task 8: Update the unit tests

- 1. In the task list, locate the TODO - Examine and run unit tests updated to deal with nullable type task, and then double-click this task. This task is located in the StressTestCaseTest class.

> Note: Most of the test cases are identical to those in Exercise 3. The only changes are in the GetStressTestResult and PerformStressTestTest methods.

- 2. Examine the GetStressTestResult method.

This method creates a new StressTestCase object. It then evaluates the HasValue property on the result of the GetStressTestResult method call to verify that property contains no value. The test then calls the PerformStressTest method, which generates a TestCaseResult value in the StressTestCase object. The test method again evaluates the HasValue property to verify that a value now exists.

- 3. Examine the changes to the PerformStressTestTest method.

This method creates a StressTestCase object and then calls the PerformStressTest method on that object. The method calls the GetStressTestResult method on the StressTestCase object and stores the result in a local nullable TestCaseResult object. The method then uses an Assert statement to evaluate the HasValue property of the TestCaseResult object to verify that the result is not null. The method then evaluates the Value property of the TestCaseResult object to determine whether the result indicates that the stress test failed or passed. If the stress test failed, an Assert statement is used to verify that the ReasonForFailure string contains a value. If the stress test passed, an Assert statement is used to verify that the ReasonForFailure string is null. The method iterates 30 times.

- 4. Run all of the tests in the solution, and verify that all of the tests execute successfully.
- 5. Close Visual Studio.

## Module 7

### Lab Instructions: Encapsulating Data and Methods

### Contents:

- Exercise 1: Hiding Data Members 4
- Exercise 2: Using Static Members to Share Data 7
- Exercise 3: Implementing an Extension Method 11

## Lab: Encapsulating Data and Methods

- Exercise 1: Hiding Data Members
- Exercise 2: Using Static Members to Share Data
- Exercise 3: Implementing an Extension Method

| Virtual machine | 10266A-GEN-DEV |
| User name | Student |
| Password | Pa$$w0rd |

**Estimated time: 60 minutes**

### Objectives

After completing this lab, you will be able to:

- Hide data members in a type by using access modifiers.
- Use static members to share data in types.
- Use extension methods to add functionality to the System.Int64 struct.

### Introduction

In this lab, you will use encapsulation to hide information in a class. You will add static members and methods to a type to share data between instances of the type. Finally, you will add an extension method to a built-in type in the .NET Framework.

### Lab Setup

For this lab, you will use the available virtual machine environment. Before you begin the lab, you must:

- Start the 10266A-GEN-DEV virtual machine, and then log on by using the following credentials:
  - User name: Student
  - Password: Pa$$w0rd

### Lab Scenario

![](img/58e665958d3e4db56638a29e85f2aad9_119_0.png)

Fabrikam, Inc. produces a range of highly sensitive measuring devices that can repeatedly measure objects and capture data.

You are building an application that drives a machine that stress-tests girders for the construction of high-rise buildings, bridges, and other critical structures. You have defined types to support this application, but they currently expose all members publicly, which can cause problems. After they are created, the **girderMaterial**, **crossSection**, **lengthInMm**, **heightInMm**, and **widthInMm** members of a **StressTestCase** object should be immutable; this guarantees that the test case results that are reported in a test case object match the data for the test.

### Exercise 1: Hiding Data Members

In this exercise, you will make the fields in the **StressTestCase** class private and verify that these fields are now inaccessible outside code in the class.

The main tasks for this exercise are as follows:

- 1. Open the StressTesting solution.
- 2. Declare fields in the **StressTestCase** class as private.
- 3. Build the project and correct errors.
- 4. Update unit tests to resolve errors.

### Task 1: Open the StressTesting solution

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Microsoft Visual Studio® 2010.
- 3. Open the StressTesting solution in the E:\Labfiles\Lab 7\Ex1\Starter folder.

### Task 2: Declare fields in the StressTestCase class as private

- 1. Review the task list.
- 2. In the task list, locate the TODO - Modify the StressTestCase class to make members private task, and then double-click this task. This task is located in the StressTestCase class.
- 3. In the StressTestCase class, remove the TODO - Modify the StressTestCase class to make members private comment, and then modify each field definition to make all of the fields private.

### Task 3: Build the project and correct errors

- 1. Build the project, and then review the error list.
  The project should fail to build because the code in the doTests_Click method in the test harness project attempts to access the fields in the StressTestCase class that are now private.
- 2. Comment out the code that caused the errors that are shown in the error list. These errors are caused by six statements in the doTests_Click method.

### Task 4: Update unit tests to resolve errors

- 1. On the Build menu, click Build Solution. There should still be some errors.
  The remaining errors are located in the unit test project.
- 2. In the task list, locate the TODO - Update unit tests to resolve errors task, and then double-click this task. This task is located in the StressTestCaseTest unit test class.
- 3. In the StressTestCaseConstructorTest method, comment out the five Assert statements that cause errors.
- 4. Update the method to verify that the constructed object contains the correct member values by performing the following tasks:

> Hint: You cannot access the member data directly because you have just declared private members. The ToString method returns a string representation of the object, including the member data.

  - a. Before you instantiate the target object, declare a new string named expected and populate the string with the following data that represents the expected results of the test.

```
Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed
```

  - b. At the end of the method, add an Assert statement that checks whether the expected string matches the output of the target.ToString method.
- 5. Update the StressTestCaseConstructorTest1 method and resolve the errors by performing the following tasks:
  - a. Comment out the five existing Assert statements.
  - b. Before the method creates the target object, create a new string that contains the expected result from a default StressTestCase class. This string is the same as the string that the previous test expects.
  - c. At the end of the method, add an Assert statement that checks whether the expected string matches the output of the target.ToString method.
- 6. Rebuild the solution and correct any errors.
- 7. Run all of the tests in the solution, and then verify that all of the tests execute successfully.





## 练习 2：使用静态成员共享数据

在本练习中，你将定义一个结构体，用于保存一对私有字段以记录执行的测试总数和失败总数。你将向基于此结构体的 StressTestCase 类添加一个私有静态成员。然后，你将修改 PerformStressTest 方法，以适当地递增此结构体中的字段。最后，你将向该类添加一个静态方法，用于返回此结构体的值。

本练习的主要任务如下：

- 1. 打开 StressTesting 解决方案。
- 2. 创建一个结构体以保存成功和失败的数量。
- 3. 修改 StressTestCase 类以包含 TestStatistics 对象。
- 4. 在用户界面中显示统计信息。
- 5. 测试解决方案。
- 6. 检查并运行 TestStatistics 类的单元测试。

### 任务 1：打开 StressTesting 解决方案

- 在 E:\Labfiles\Lab 7\Ex2\Starter 文件夹中打开 StressTesting 解决方案。此解决方案包含 StressTestCase 类的副本，其中公共属性已设为私有。

### 任务 2：创建一个结构体以保存成功和失败的数量

- 1. 查看任务列表。
- 2. 在任务列表中，找到 TODO - Create the TestStatistics struct 任务，然后双击此任务。此任务位于 StressTestCase 类中。
- 3. 删除 TODO - Create the TestStatistics struct 注释，然后定义一个名为 TestStatistics 的新公共结构体，该结构体具有以下私有成员：
  - a. 名为 numberOfTestsPerformed 的整数。
  - b. 名为 numberOfFailures 的整数。
- 4. 向 TestStatistics 结构体添加一个名为 IncrementTests 的方法。该方法应接受一个名为 success 的布尔参数，但不返回值。向该方法添加代码以执行以下任务：
  - a. 递增 numberOfTestsPerformed 成员。
  - b. 如果 success 参数为 false，则递增 numberOfFailures 成员。
- 5. 在 IncrementTests 方法下方，添加一个名为 GetNumberOfTestsPerformed 的方法。该方法不应接受任何参数，并应返回一个整数值。向该方法添加代码以返回 numberOfTestsPerformed 成员的值。
- 6. 在 GetNumberOfTestsPerformed 方法下方，添加一个名为 GetNumberOfFailures 的方法。该方法不应接受任何参数，并应返回一个整数值。向该方法添加代码以返回 numberOfFailures 成员的值。
- 7. 在 GetNumberOfFailures 方法下方，添加一个名为 ResetCounters 的内部方法。该方法不应接受任何参数且不返回值。向该方法添加代码，将 numberOfFailures 和 numberOfTestsPerformed 成员都设置为零。
- 8. 生成项目并更正任何错误。

### 任务 3：修改 StressTestCase 类以包含 TestStatistics 对象

- 1. 在任务列表中，找到 TODO - Add a TestStatistics field and method to the StressTestCase class 任务，然后双击此任务。此任务位于 StressTestCase 类中。
- 2. 删除 TODO - Add a TestStatistics field and method to the StressTestCase class 注释，然后声明一个新的私有静态成员，类型为 TestStatistics，名为 statistics。
- 3. 在 statistics 成员声明下方，添加一个名为 GetStatistics 的公共静态方法。该方法不应接受任何参数，但应返回一个 TestStatistics 对象。向该方法添加代码以返回 statistics 成员的值。
- 4. 在 GetStatistics 方法下方，添加一个名为 ResetStatistics 的公共静态方法。该方法不应接受任何参数且不应返回值。向该方法添加代码以在 statistics 成员上调用 ResetCounters 方法。
- 5. 在任务列表中，找到 TODO - Update the PerformStressTest method to handle statistics 任务，然后双击此任务。此方法位于 StressTestCase 类中。
- 6. 删除 TODO - Update the PerformStressTest method to handle statistics 注释，并在 PerformStressTest 方法中添加代码，以在测试通过或失败时在 statistics 成员上调用 IncrementTests 方法。如果测试通过，请将 true 作为参数指定给 IncrementTests 方法。如果测试失败，请将 false 作为参数指定给 IncrementTests 方法。

### 任务 4：在用户界面中显示统计信息

- 1. 在任务列表中，找到 TODO - Update the UI to display statistics 任务，然后双击此任务。此任务位于 MainWindow 类中，位于 doTasks_Click 方法的末尾。
- 2. 在 doTasks_Click 方法末尾，删除注释并添加代码以执行以下任务：
  - a. 创建一个名为 statistics 的新 TestStatistics 对象。使用调用 StressTestCase.GetStatistics 方法返回的值初始化该对象。
  - b. 在 statisticsLabel1 标签中，显示消息 "Number of tests: <tests>, Failures: <failures>"，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

> Hint: 将 Label 控件的 Content 属性设置为在该控件中显示消息。

  - c. 在 statistics 对象上调用 IncrementTests 方法，并将 true 作为参数传递。
  - d. 在 StressTestCase 对象上调用静态 GetStatistics 方法，并将结果存储在 statistics 变量中。
  - e. 在 statisticsLabel2 标签中，显示消息 "Number of tests: <tests>, Failures: <failures>"，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

> Note: 这演示了按值传递或返回的原则。当代码首次调用 GetStatistics 方法时，会从 StressTestCase 对象返回一个值的副本。因此，当代码调用 IncrementTests 方法时，更新是在副本值上执行，而不是在原始值上执行。当第二次调用 **GetStatistics** 方法时，会检索原始值的另一个副本；因此，两个标签将显示相同的值。

### 任务 5：测试解决方案

- 1. 生成解决方案并更正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，单击 Run Stress Tests，然后检查统计标签，这两个标签都应显示相同的值。
- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

### 任务 6：检查并运行 TestStatistics 类的单元测试

- 1. 在任务列表中，找到 **TODO - Examine and run unit tests** 任务，然后双击此任务。此任务位于 **StressTestClass_TestStatisticsTest** 文件中。
- 2. 检查 **GetNumberOfFailuresTest** 方法。此方法创建一个名为 **target** 的新 **TestStatistics** 对象，然后调用 **IncrementTests** 方法两次，将 **false** 作为参数传递。然后，该方法从 **TestStatistics** 对象中检索失败数量，并使用 **Assert** 语句验证该值是否正确。
- 3. 检查 **GetNumberOfTestsPerformed** 方法。此方法创建一个名为 **target** 的新 **TestStatistics** 对象，然后调用 **IncrementTests** 方法三次。然后，该方法从 **TestStatistics** 对象中检索已执行的测试数量，并使用 **Assert** 语句验证该值是否正确。
- 4. 检查 **IncrementTestsTest** 方法。此方法创建一个名为 **target** 的 **TestStatistics** 对象，然后在该对象上调用 **IncrementTests** 方法四次。然后，该方法从 **target** 对象中检索已执行的测试数量，并使用 **Assert** 语句验证该值是否正确。
- 5. 运行解决方案中的所有测试，然后验证所有测试是否都成功执行。

## 练习 3：实现扩展方法

在本练习中，你将向 TestCaseResult 结构体添加一个长整型字段以保存此信息。你将更新 StressTestCase 类中的 PerformStressTest 方法，以用模拟结果填充此字段。要将此字段中的数据显示为二进制字符串，你将向 System.Int64 结构体添加一个名为 ToBinaryString 的扩展方法。

本练习的主要任务如下：

- 1. 打开 StressTesting 解决方案。
- 2. 定义一个新扩展方法。
- 3. 修改 TestCaseResult 结构体以包含一个 long 字段。
- 4. 修改 PerformStressTest 方法。
- 5. 显示失败数据。
- 6. 测试解决方案。
- 7. 检查并运行单元测试。

### 任务 1：打开 StressTesting 解决方案

- 在 E:\Labfiles\Lab 7\Ex3\Starter 文件夹中打开 StressTesting 解决方案。此解决方案包含上一个练习的解决方案副本。

### 任务 2：定义一个新扩展方法

- 1. 在 StressTest 项目中，添加一个名为 Extensions 的新公共静态类，在名为 Extensions.cs 的文件中：
  - a. 在解决方案资源管理器中，右键单击 StressTest 项目，指向 Add，然后单击 Class。
  - b. 在 Add New Item - StressTest 对话框中，在 Name 框中键入 Extensions，然后单击 Add。
  - c. 修改 Extensions 类定义。此类应为公共静态类。
- 2. 在 Extensions 类中，添加一个名为 ToBinaryString 的新公共静态扩展方法。该方法应接受一个 64 位整数参数名为 i，并返回一个字符串值。





提示：要指示方法是扩展方法，请使用 this 关键字作为参数前缀。

提示：可以使用 long 作为 System.Int64 类型的别名。

- 3. 在 ToBinaryString 方法中，添加代码以创建一个字符串，该字符串保存传递给 i 整数的 64 位整数值的二进制表示形式，并返回此字符串。

## 任务 3：修改 TestCaseResult 结构体以包含 long 字段

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 修改 TestCaseResult 结构体”任务，然后双击此任务。该任务位于 TestCaseResult 结构体中。
- 3. 在 TestCaseResult 结构体中，删除注释并添加一个名为 failureData 的 long 类型公共字段。

## 任务 4：修改 PerformStressTest 方法

- 1. 在任务列表中，找到“TODO - 更新 PerformStressTest 方法”任务，然后双击此任务。该任务位于 StressTestCase 类的 PerformStressTest 方法中。
- 2. 在 PerformStressTest 方法中，删除“TODO - 更新 PerformStressTest 方法”注释，然后添加代码，使用随机数更新 TestCaseResult 对象的 failureData 成员，以模拟从压力测试设备检索的数据。

提示：使用 Utility 静态类的 Rand 成员生成随机数。该方法包含一个名为 Next 的方法，该方法返回指定范围内的随机数。将 int.MaxValue 的值作为参数传递给 Next 方法，以生成 0 到该值之间的随机数。int.MaxValue 字段指定整数类型支持的最大值。

## 任务 5：显示故障数据

- 1. 在任务列表中，找到“TODO - 更新 UI 以显示二进制字符串”任务，然后双击此任务。该任务位于 MainWindow 类的 doTests_Click 方法中。
- 2. 修改 doTests_Click 方法，将 failureData 成员中包含的二进制数据追加到用户界面中显示的故障信息；在添加到 resultList.Items 集合的字符串末尾追加一个空格字符，后跟 ToBinaryString 方法调用的结果。

## 任务 6：测试解决方案

- 1. 生成解决方案并纠正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后验证当发生错误时，故障原因后会显示二进制数据。
- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 任务 7：检查并运行单元测试

- 1. 在任务列表中，找到“TODO - 审查并运行单元测试”任务，然后双击此任务。该任务位于 ExtensionsTest 类中。
- 2. 检查 ToBinaryStringTest 方法。

此方法创建一个值为 8 的 long 变量 i，然后创建一个值为 "1000" 的字符串变量 expected。然后，该方法在 long 变量 i 上调用 ToBinaryString 扩展方法，并将结果存储在名为 actual 的字符串中。接着，该方法使用 Assert 语句验证 expected 和 actual 值是否相同。然后，该方法将 long 变量 i 更新为值 10266，并将 expected 变量更新为二进制表示形式 "10100000011010"。接下来，它直接调用 ToBinaryString 方法，将 long 变量 i 作为参数传递，并将方法调用的结果存储在 actual 变量中。该方法使用第二个 Assert 语句验证 expected 和 actual 值是否相同。

- 3. 运行解决方案中的所有测试，然后验证所有测试是否都成功执行。

## 模块 8

## 实验说明：从类继承并实现接口

内容：

- 练习 1：定义接口 ... 4
- 练习 2：实现接口 ... 6
- 练习 3：创建抽象类 ... 12

## 实验：从类继承并实现接口

- 练习 1：定义接口
- 练习 2：实现接口
- 练习 3：创建抽象类

登录信息

| 虚拟机 | 10266A-GEN-DEV |
| --- | --- |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，你将能够：

- 定义接口。
- 在类中实现接口。
- 创建抽象类并从该抽象类继承。

### 简介

在本实验中，你将定义接口并创建实现它们的类。然后，你将从类中提取公共实现代码到抽象类中的方法，并从中继承。

## 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_132_0.png)

Fabrikam, Inc. 生产一系列高灵敏度测量设备，这些设备可以反复测量对象并捕获数据。这些设备可用于检测对象随时间的微小变化。测量设备监控并测量对象的一个特定方面，例如其质量、给定维度（高度、宽度或长度）中的大小，或其与测量设备的距离。数据可以以公制或英制单位捕获，设备可以在公制和英制标尺之间转换其捕获的数据。

你已被要求实现驱动这些测量设备的软件。

## 练习 1：定义接口

在本练习中，你将定义一个名为 IMeasuringDevice 的接口，包含以下公共方法：

- MetricValue。此方法将返回一个 decimal，表示最近一次捕获的测量值的公制值。
- ImperialValue。此方法将返回一个 decimal，表示最近一次捕获的测量值的英制值。
- StartCollecting。此方法将启动设备运行。它将开始收集测量值并记录它们。
- StopCollecting。此方法将停止设备。它将停止收集测量值。
- GetRawData。此方法将检索测量设备捕获的所有最近数据的副本。数据将作为整数值数组返回。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 创建 IMeasuringDevice 接口。

## 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 计算机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 8\Snippets 文件夹导入代码片段
- 4. 打开 E:\Labfiles\Lab 8\Ex1\Starter 文件夹中的 Module8 解决方案。

## 任务 2：创建 IMeasuringDevice 接口

- 1. 打开 IMeasuringDevice 代码文件。
- 2. 在 MeasuringDevice 命名空间中，声明 IMeasuringDevice 接口。IMeasuringDevice 接口必须对其他程序集中的代码可访问。
- 3. 向接口添加一个名为 MetricValue 的方法，该方法返回 decimal 值。该方法不应采用任何参数。添加描述方法用途的注释。
- 4. 向接口添加一个名为 ImperialValue 的方法，该方法返回 decimal 值。该方法不应采用任何参数。添加描述方法用途的注释。
- 5. 向接口添加一个名为 StartCollecting 的方法，该方法没有返回类型。该方法不应采用任何参数。添加描述方法用途的注释。
- 6. 向接口添加一个名为 StopCollecting 的方法，该方法没有返回类型。该方法不应采用任何参数。添加描述方法用途的注释。
- 7. 向接口添加一个名为 GetRawData 的方法，该方法返回整数数组类型。该方法不应采用任何参数。添加描述方法用途的注释。
- 8. 生成解决方案并纠正任何错误。

## 练习 2：实现接口

在本练习中，你将定义以下枚举：

- Units：Metric, Imperial

然后，你将定义一个名为 MeasureLengthDevice 的类，该类实现 IMeasuringDevice 接口并驱动测量对象长度的设备。此类还将包含以下私有字段：

- unitsToUse：Units
- dataCaptured：整数数组
- mostRecentMeasure：整数

你将提供一个构造函数来初始化类中的字段（用户将指定一个用于填充 unitsToUse 的参数）。

当设备开始运行（调用 StartCollecting 方法时），设备将捕获数据并将其存储在 dataCaptured 数组中（你将在实验中使用提供的代码来模拟此过程）。该数组具有有限的固定大小；当设备满时，它将环绕并开始覆盖最旧的数据。每次进行新测量时，设备都会将此测量值复制到 mostRecentMeasure 字段。GetRawData 方法将返回数组的内容。MetricValue 和 ImperialValue 方法将返回此字段中的值，并根据 unitsToUse 字段中指定的单位进行转换。如果 unitsToUse 是 Metric，MetricValue 只需返回数据，而 ImperialValue 执行计算以将数据转换为英制单位。同样，如果 unitsToUse 是 Imperial，ImperialValue 只需返回数据，而 MetricValue 执行计算以将数据转换为公制单位。

本练习的主要任务如下：

- 1. 打开入门项目。




- 2. 创建 Units 枚举。
- 3. 创建 MeasureLengthDevice 类。
- 4. 更新测试 harness。
- 5. 使用测试 harness 测试 MeasureLengthDevice 类。

## 任务 1：打开启动项目

- 打开 E:\\Labfiles\\Lab 8\\Ex2\\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 1 中的已完成接口和练习 2 的框架代码。

## 任务 2：创建 Units 枚举

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 在任务列表中，双击任务 TODO: 实现 Units 枚举。该任务位于 UnitsEnumeration.cs 文件中。
- 3. 删除 UnitsEnumeration 文件中的 TODO 注释，并声明一个名为 Units 的枚举。该枚举必须可从不同程序集中的代码访问。
- 4. 将值 Metric 和 Imperial 添加到枚举中。
- 5. 对代码进行注释，以方便使用该枚举的开发人员。
- 6. 生成解决方案并更正任何错误。

## 任务 3：创建 MeasureLengthDevice 类

- 1. 在任务列表中，双击任务 TODO: 实现 MeasureLengthDevice 类。该任务位于 MeasureLengthDevice.cs 文件中。
- 2. 删除 TODO 注释，并添加一个名为 MeasureLengthDevice 的公共类。
- 3. 修改 MeasureLengthDevice 类声明以实现 IMeasuringDevice 接口。
- 4. 使用“实现接口”向导为 IMeasuringDevice 接口中的每个方法生成方法存根。
- 5. 将 **DeviceControl** 命名空间引入作用域。

MeasuringDevice 项目已包含对 DeviceController 项目的引用。您正在编写代码以控制设备。但是，由于此实验中没有提供物理设备，DeviceController 项目使您能够调用控制模拟设备的方法。DeviceController 项目不包含可视界面；要控制设备，必须使用该项目公开的类和方法。DeviceController 项目已提供完整代码。如需查看代码，可以自行查阅，但无需修改它。

- 6. 在 **MeasureLengthDevice** 类中“实现接口”向导添加的方法存根之后，添加以下表格中显示的字段。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

**DeviceType** 是一个包含值 **LENGTH** 和 **MASS** 的枚举。它用于指定设备记录的测量类型。它在 DeviceController 项目中定义。

- 7. 修改 **measurementType** 字段，使其为常量并将其初始化为 **DeviceType.LENGTH**。
- 8. 找到 **StartCollecting** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。向 **StartCollecting** 方法添加代码，使用 **DeviceController** 类的静态 **StartDevice** 方法实例化 **controller** 字段。将 **measurementType** 字段中的值作为参数传递给 **StartCollecting** 方法。
- 9. 在 **StartCollecting** 方法中，调用 **GetMeasurements** 方法。该方法不接受参数且不返回值。您将在下一步中添加 **GetMeasurements** 方法。
- 10. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

注意：有一个名为 Mod8GetMeasurementsMethod 的代码片段可供使用，您可以使用它来添加此方法。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem(dummy) =>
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

GetMeasurements 方法从模拟设备检索测量值。在本模块中，您将使用 GetMeasurements 方法中的代码来填充 dataCaptured 数组。此数组充当固定长度的循环缓冲区，每次进行新测量时都会覆盖最旧的值。在后续模块中，您将修改此类以响应设备在检测到新测量值时引发的事件。

- 11. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加一个仅在 controller 对象不为 null 时运行的条件代码块。
- 12. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。
- 13. 找到 **GetRawData** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。添加代码以返回 **dataCaptured** 数组。
- 14. 找到 **MetricValue** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。添加代码以检查当前单位，如果是公制单位，则返回 **mostRecentMeasure** 字段中的值。如果当前单位是英制单位，则返回将 **mostRecentMeasure** 字段乘以 25.4 的结果。
- 15. 找到 **ImperialValue** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。添加代码以检查当前单位，如果是英制单位，则返回 **mostRecentMeasure** 字段中的值。如果当前单位是公制单位，则返回将 **mostRecentMeasure** 字段乘以 0.03937 的结果。
- 16. 向类中添加一个接受 **Units** 参数的构造函数，并将 **unitsToUse** 字段设置为此参数指定的值。
- 17. 生成解决方案并更正任何错误。

## 任务 4：更新测试 harness

本实验的测试 harness 应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试您刚刚开发的 **MeasureLengthDevice** 类的功能。它不包含任何异常处理，以确保不会引发您开发的类抛出的任何异常。

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 通过单击任务列表中的第一个 **TODO: 添加代码以实例化 device 字段** 项来打开 **MainWindow.xaml.cs** 文件。该任务位于 WPF 窗口的 **createInstance_Click** 方法中，当用户单击 **创建实例** 按钮时将运行。
- 3. 在 **createInstance_Click** 方法中，将两个 **TODO** 注释替换为代码，以实例化名为 **device** 的字段并将其设置为 **MeasureLengthDevice** 类的实例。必须使用 **Units** 枚举的适当成员作为 **MeasureLengthDevice** 构造函数的参数。
- 4. 生成解决方案并更正任何错误。

## 任务 5：使用测试 harness 测试 MeasureLengthDevice 类

- 1. 将 Exercise2TestHarness 项目设置为默认启动项目。
- 2. 启动 Exercise2TestHarness 应用程序。
- 3. 选择 Imperial，然后单击创建 MeasureLengthDevice 实例。此按钮运行您添加的用于实例化使用英制测量的 device 字段的代码。
- 4. 单击开始收集。此按钮运行 IMeasuringDevice 接口定义的 device 对象的 StartCollecting 方法。
- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。
- 6. 单击获取原始数据。您应该在窗口下半部分的列表框中看到最多 10 个值。这是设备模拟器生成的数据。它由 MeasureLengthDevice 类中的 GetMeasurements 方法存储在 dataCaptured 数组中。dataCaptured 数组充当固定长度的循环缓冲区。最初，它包含零值，但随着设备模拟器报告测量值，这些值会被添加到此数组中。当数组已满时，它会环绕并开始覆盖数据，从最旧的测量值开始。
- 7. 单击获取公制值和获取英制值。您应该看到最近生成的测量值的公制值和英制值。请注意，自单击获取原始数据按钮以来，可能已进行了新的测量。
- 8. 单击获取原始数据，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 9. 单击停止收集。
- 10. 选择 Metric，然后单击创建 MeasureLengthDevice 实例。此操作将创建使用公制测量的设备模拟器的新实例。
- 11. 单击开始收集。此按钮启动新的 device 对象。
- 12. 等待 10 秒。
- 13. 单击获取公制值和获取英制值，以显示设备进行的最新测量的公制值和英制值。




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





- 4. 将 **DeviceControl** 命名空间引入作用域。

- 5. 在 **MeasureDataDevice** 类中，添加一个名为 **MetricValue** 的公共 **abstract** 方法。该方法应返回 **decimal** 值，但不接受任何参数。

**MetricValue** 方法的实现特定于正在控制的设备类型，因此必须在子类中实现此功能。将 **MetricValue** 方法声明为 **abstract** 会强制子类实现此方法。

提示：查看 **MeasureLengthDevice** 和 **MeasureMassDevice** 类中 **MetricValue** 方法的代码。你会发现它们非常相似，仅使用的转换因子不同，你可以将此逻辑提取到抽象 **MeasureDataDevice** 类中的一个方法。但是，为了本练习的目的，假设这些方法完全不同。同样的说明也适用于你将在下一步中定义的 **ImperialValue** 方法。

- 6. 在 **MeasureDataDevice** 类中，添加一个返回类型为 decimal 的名为 **ImperialValue** 的公共抽象方法。

与 **MetricValue** 方法类似，**ImperialValue** 方法的实现特定于正在控制的设备类型，因此必须在子类中实现此功能。

- 7. 在 **MeasureLengthDevice.cs** 文件中，找到并复制 **StartCollecting** 方法的代码，然后将此方法添加到 **MeasureDataDevice** 类中。

Visual Studio 将提示你，controller 变量、**measurementType** 枚举和 **GetMeasurements** 方法未定义。你将在本任务的后续步骤中将这些项添加到 **MeasureDataDevice** 类中。

- 8. 将 **StopCollecting** 方法从 **MeasureLengthDevice.cs** 文件复制到 **MeasureDataDevice** 类中。

Visual Studio 将提示你，controller 变量未定义。

- 9. 将 **GetRawData** 方法从 **MeasureLengthDevice.cs** 文件复制到 **MeasureDataDevice** 类中。

Visual Studio 将提示你，**dataCaptured** 变量未定义。

- 10. 将 **GetMeasurements** 方法从 **MeasureLengthDevice.cs** 文件复制到 **MeasureDataDevice** 类中。

Visual Studio 将提示你，dataCaptured、controller 和 mostRecentMeasure 变量未定义。

- 11. 将下表中的五个字段从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类中。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

StartCollecting、StopCollecting、GetRawData 和 GetMeasurements 方法中的警告应消失。

- 12. 在 MeasureDataDevice 类中，修改上一步添加的五个字段，使其对继承自抽象类的类可见。

- 13. 修改 measurementType 字段的声明，使其不再是常量，并且在声明时不进行实例化。

- 14. 生成解决方案并更正任何错误。

## Task 6: 修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自 MeasureDataDevice 抽象类

在此任务中，你将通过修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自你在上一任务中创建的 MeasureDataDevice 抽象类，从而删除这两个类中的重复代码。

- 1. 在 MeasureLengthDevice.cs 文件中，修改 MeasureLengthDevice 类的声明，使其除实现 IMeasuringDevice 接口外，还继承自 MeasureDataDevice 类。

- 2. 从 MeasureLengthDevice 类中删除 StartCollecting 方法。

- 3. 从 MeasureLengthDevice 类中删除 StopCollecting 方法。

- 4. 从 MeasureLengthDevice 类中删除 GetRawData 方法。

- 5. 从 MeasureLengthDevice 类中删除 GetMeasurements 方法。

- 6. 从 MeasureLengthDevice 类中删除下表中的字段。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 7. 修改构造函数，将 measurementType 字段设置为 DeviceType.LENGTH。

- 8. 修改 MetricValue 方法签名，以指示它重写基类中的抽象方法。

- 9. 修改 ImperialValue 方法签名，以指示它重写基类中的抽象方法。

- 10. 在 MeasureMassDevice.cs 文件中，修改 MeasureMassDevice 类的声明，使其继承自 MeasureDataDevice 类。

- 11. 从 MeasureMassDevice 类中删除 StartCollecting 方法。

- 12. 从 MeasureMassDevice 类中删除 StopCollecting 方法。

- 13. 从 MeasureMassDevice 类中删除 GetRawData 方法。

- 14. 从 MeasureMassDevice 类中删除 GetMeasurements 方法。

- 15. 从 MeasureMassDevice 类中删除下表中的字段。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 16. 修改构造函数，将 measurementType 字段设置为 DeviceType.MASS。

- 17. 修改 MetricValue 方法签名，以指示它重写基类中的抽象方法。

- 18. 修改 ImperialValue 方法签名，以指示它重写基类中的抽象方法。

- 19. 生成解决方案并更正任何错误。

## Task 7: 使用测试 harness 测试类

在此任务中，你将检查 MeasureLengthDevice 和 MeasureMassDevice 类是否仍然按预期工作。

- 1. 启动 Exercise3TestHarness 应用程序。

- 2. 选择 Imperial，选择 Mass Device，然后单击 Create Instance。

- 3. 单击 Start Collecting

- 4. 等待 10 秒，以确保模拟设备在执行以下步骤之前已生成一些值。

- 5. 单击 Get Metric Value 和 Get Imperial Value，以显示设备最近一次测量的公制值和英制值。

- 6. 单击 Get Raw Data，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 7. 单击 Stop Collecting。

- 8. 选择 Metric，选择 Length Device，然后单击 Create Instance。

- 9. 单击 Start Collecting。此按钮启动新的设备对象。

- 10. 等待 10 秒。

- 11. 单击 Get Metric Value 和 Get Imperial Value，以显示设备最近一次测量的公制值和英制值。

- 12. 单击 Get Raw Data，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 13. 单击 Stop Collecting

- 14. 关闭 Exercise 3 Test Harness 窗口。

- 15. 关闭 Visual Studio。

## Module 9

## Lab Instructions: 管理对象生存期和控制资源

内容：

- Exercise 1: 实现 IDisposable 接口 4
- Exercise 2: 管理对象使用的资源 9

MCT 专用。学生禁止使用

## Lab: 管理对象生存期和控制资源

- Exercise 1: 实现 IDisposable 接口
- Exercise 2: 管理对象使用的资源

登录信息

| 虚拟机 | 10266A-GEN-DEV |
| --- | --- |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：45 分钟

## 目标

完成本实验后，你将能够：

- 在类型中实现 IDisposable 接口。
- 通过 using 语句确保与对象关联的资源被回收。

## 简介

在此实验中，你将定义一个实现 IDisposable 接口的类型，然后通过 using 语句引用此类型的对象，以确保它们被正确释放。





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





- 4. 找到 **Dispose** 方法，该方法不带任何参数，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 **NotImplementedException** 异常）。添加调用重载的 **Dispose** 方法的语句，并将 **true** 指定为参数，然后禁止对当前对象进行终结。

- 5. 生成解决方案并更正任何错误。

## Task 5: 修改 MeasureMassDevice 类以使用日志记录

在此任务中，您将修改现有的 **MeasureMassDevice** 类，以便在实例化类时设置 **loggingFileName** 字段。

- 1. 打开 MeasureMassDevice.cs 文件。

- 2. 在 **MeasureMassDevice** 类中，删除注释 **TODO: 修改构造函数以根据字符串参数设置日志文件名**，然后修改构造函数以接受名为 **logFileName** 的 **字符串** 参数。在构造函数体中，将 **loggingFileName** 字段设置为 **logFileName** 参数。您还应更新构造函数的 XML 注释以描述新参数。

- 3. 生成解决方案并更正任何错误。

## Exercise 2: 管理对象使用的资源

### 方案

在此练习中，您将使用测试 harness 应用程序来测试您在上一个练习中添加到类中的释放功能。测试 harness 是一个简单的 Windows® Presentation Foundation (WPF) 应用程序。请注意，此应用程序不包括异常处理，也不一定遵循实现图形用户界面的最佳实践。

此练习的主要任务如下：

- 1. 打开入门项目。

- 2. 使用测试 harness 测试日志记录功能。

- 3. 修改测试 harness 以正确释放对象。

- 4. 验证对象是否已正确释放。

### Task 1: 打开入门项目

- 从 E:\Labfiles\Lab 9\Ex2\Starter 文件夹打开 Module9 解决方案。此解决方案包含练习 1 的已完成代码和练习 2 的骨架代码。

### Task 2: 使用测试 harness 测试日志记录功能

- 1. 运行 Exercise2 Test Harness 应用程序。

- 2. 单击获取测量值。此操作会导致应用程序暂停 20 秒，同时生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。

  请注意，测量数据默认会记录到 E:\Labfiles\Lab 9\LogFile.txt 文件中。

- 3. 在应用程序使用来自模拟设备的数据填充文本框后，关闭 Exercise2 窗口。

- 4. 使用记事本打开 E:\Labfiles\Lab 9 文件夹中的 LogFile.txt 文件。

- 5. 查看 LogFile.txt 文件的内容。

  该文件为空。尽管应用程序已从模拟设备检索值并将其写入日志文件，但 TextWriter 对象会在内存中缓存数据，并在刷新或关闭时将其写入底层文件系统。当您关闭应用程序时，您释放了 TextWriter 对象，但未将其内存缓存刷新到日志文件，这就是文件为空的原因。

- 6. 关闭记事本。

- 7. 再次运行 Exercise2 Test Harness 应用程序，单击获取测量值，然后等待数据出现。

- 8. 在应用程序使用来自模拟设备的数据填充文本框后，再次单击获取测量值。

  应用程序将抛出未处理的 IOException 异常。每次单击获取测量值时，都会创建 MeasureMassDevice 类的新实例。MeasureMassDevice 类的每个实例都会创建自己的 TextWriter 类实例来记录测量数据。测试 harness 在获取测量值按钮运行的代码完成后，当前并未释放 MeasureMassDevice 对象。这意味着该对象未关闭，因此仍保留对日志文件的锁定。当您尝试创建使用同一日志文件的 MeasureMassDevice 类的第二个实例时，该实例无法访问该文件，因为该文件仍由第一个实例占用。

- 9. 停止 Exercise 2 应用程序。

### Task 3: 修改测试 harness 以正确释放对象

- 1. 在 Visual Studio 中，打开 Exercise2 Test Harness 项目中的 MainWindow.xaml.cs 文件。

- 2. 在 createInstance_Click 方法中，删除 MainWindow.xaml.cs 文件中的 **TODO: 修改此方法** 注释。修改 createInstance_Click 方法，以确保在方法完成时使用 using 块释放 device 字段。

- 3. 生成解决方案并更正任何错误。

### Task 4: 验证对象是否已正确释放

- 1. 运行 Exercise2 Test Harness 应用程序。

- 2. 单击获取测量值，然后等待数据出现。

- 3. 在应用程序使用来自模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 打开记事本并查看日志文件。

- 5. 查看日志文件的内容。

  该文件现在包含窗体上显示的值以及打开和关闭文件时生成的状态消息。当获取测量值按钮的代码完成时，它现在会释放 MeasureMassDevice 实例，这会强制 TextWriter 对象将其内存缓存刷新到文件，然后关闭 TextWriter 对象。

- 6. 关闭记事本

- 7. 再次运行 Exercise2 Test Harness 应用程序。

- 8. 单击获取测量值，然后等待数据出现。

- 9. 在 Exercise 2 窗口中，再次单击获取测量值。应用程序将再次暂停 20 秒。这次，应用程序不会抛出异常。这是因为每次单击获取测量值时，资源都会被正确释放。当您关闭 TextWriter 对象时，会释放对文件的锁定，TextWriter 类的新实例现在可以使用同一日志文件而不会抛出异常。

- 10. 打开记事本并查看日志文件。

- 11. 查看日志文件的内容。

  该文件包含窗体上显示的最新值。

- 12. 关闭记事本。

- 13. 关闭 Exercise 2 窗口。

- 14. 关闭 Visual Studio。

## Module 10

## 实验说明：封装数据和定义重载运算符

### 内容：

- Lab A: 创建和使用属性
- Exercise 1: 在接口中定义属性 5
- Exercise 2: 在类中实现属性 6
- Exercise 3: 使用类公开的属性 9
- Lab B: 创建和使用索引器
- Exercise 1: 实现索引器以访问控制寄存器中的位 16
- Exercise 2: 使用类公开的索引器 18
- Lab C: 重载运算符
- Exercise 1: 定义 Matrix 和 MatrixNotCompatibleException 类型 25
- Exercise 2: 为 Matrix 类型实现运算符 31
- Exercise 3: 测试 Matrix 类型的运算符 34

## Lab A: 创建和使用属性

- Exercise 1: 在接口中定义属性
- Exercise 2: 在类中实现属性
- Exercise 3: 使用类公开的属性

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：25 分钟**

## 目标

完成本实验后，您将能够：

- 在接口中定义属性。

- 在类中实现属性。

- 使用类公开的属性。

## 简介

在此实验中，您将在接口中定义属性，然后在类中实现这些属性。您还将使用测试应用程序来验证属性是否按预期行为。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd





## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_165_0.png)

你已被要求增强驱动 Fabrikam, Inc. 生产的若干科学设备的软件功能。

之前实验中开发的测量设备软件必须通过使用属性来改进和简化，以便对 MeasureDataDevice 抽象类的私有数据成员进行受控访问。这样一来，其他开发者就可以以多种方式编写软件来操作这些设备暴露的数据。因此，这些开发者将不再受该类当前提供的有限访问方法集的限制。

在本实验中，你将修改 IMeasuringDevice 接口并添加以下属性：

- UnitsToUse：基于 Units 枚举的只读属性，用于公开 unitsToUse 字段。
- DataCaptured：只读整型数组属性，用于公开 dataCaptured 字段。
- MostRecentMeasure：只读整型属性，用于公开 mostRecentMeasure 字段。
- LoggingFileName：读/写字符串属性，用于公开 loggingFileName 字段。

你将保留 IMeasuringDevice 接口中的现有方法不变，因为更新后的软件必须支持仍在使用这些方法的旧版应用程序。

你将修改之前实验中的 MeasureDataDevice 抽象类并实现这些属性。LoggingFileName 属性的 set 访问器将关闭现有的日志文件（如果已打开），然后使用指定名称打开一个新文件。其余属性将简单地返回基础字段的值。你将通过使用 MeasureMassDevice 类来测试新功能。

## 练习 1：在接口中定义属性

### 场景

在本练习中，你将定义一个名为 IMeasuringDeviceWithProperties 的接口，包含以下公共属性：

- UnitsToUse。此只读属性将返回模拟设备使用的单位。
- DataCaptured。此只读属性将返回测量设备捕获的所有最近数据的副本。
- MostRecentMeasure。此只读属性将返回设备进行的最近一次测量。
- LoggingFileName。此读/写属性将返回并更新设备使用的日志文件名称。

IMeasuringDeviceWithProperties 接口将继承自 IMeasuringDevice 接口；实现新接口的类始终需要实现 IMeasuringDevice 接口。

本练习的主要任务如下：

- 1. 打开启动项目。
- 2. 向 IMeasuringDeviceWithProperties 接口添加属性。

### 任务 1：打开启动项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module10 解决方案。

### 任务 2：向 IMeasuringDeviceWithProperties 接口添加属性

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 IMeasuringDeviceWithProperties.cs 文件。
- 3. 删除注释 TODO: 向接口添加属性。。
- 4. 向接口添加类型为 Units 的名为 UnitsToUse 的只读属性。
- 5. 向接口添加类型为 int[] 的名为 DataCaptured 的只读属性。
- 6. 向接口添加类型为 int 的名为 MostRecentMeasure 的只读属性。
- 7. 向接口添加类型为 string 的名为 LoggingFileName 的读/写属性。
- 8. 生成解决方案并更正任何错误。

## 练习 2：在类中实现属性

### 场景

在本练习中，你将修改现有的 MeasureDataDevice 类（当前实现 IMeasuringDevice 接口）以实现 IMeasuringDeviceWithProperties 接口。在实现 LoggingFileName 属性时，你将在 set 访问器中实现逻辑，以检查日志文件是否打开，如果已打开，则关闭文件并使用更新后的名称打开一个新日志文件。

本练习的主要任务如下：

- 1. 打开启动项目。
- 2. 更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

### 任务 1：打开启动项目

注意：仅当你无法完成练习 1 时才执行此任务。如果你已成功定义 IMeasuringDeviceWithProperties 接口，请直接转到任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

- 打开 E:\Labfiles\Lab10\Lab A\Ex2\Starter 文件夹中的 Module10 解决方案。此解决方案包含已完成版本的 IMeasuringDeviceWithProperties 接口。

### 任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 MeasureDataDevice.cs 文件。
- 3. 删除注释 TODO: 实现 IMeasuringDeviceWithProperties 接口。。
- 4. 修改类声明，以实现 IMeasuringDeviceWithProperties 接口，而不再是 ILoggingMeasuringDevice 接口。

IMeasuringDeviceWithProperties 接口继承自 ILoggingMeasuringDevice 接口，因此修改声明不会破坏与现有应用程序的兼容性；该类仍可转换为 ILoggingMeasuringDevice 接口的实例。

- 5. 删除注释 TODO: 添加 IMeasuringDeviceWithProperties 接口指定的属性。。

你将在下一步中使用“实现接口”向导来添加属性。

- 6. 使用“实现接口”向导为 IMeasuringDeviceWithProperties 接口中的每个方法生成方法存根。
- 7. 找到 UnitsToUse 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 UnitsToUse 属性的 get 访问器添加代码，以返回 unitsToUse 字段。
- 8. 找到 DataCaptured 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 DataCaptured 属性的 get 访问器添加代码，以返回 dataCaptured 字段。
- 9. 找到 MostRecentMeasure 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 MostRecentMeasure 属性的 get 访问器添加代码，以返回 mostRecentMeasure 字段。
- 10. 找到 LoggingFileName 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 LoggingFileName 属性的 get 访问器添加代码，以返回 loggingFileName 字段。
- 11. 按以下代码示例所示修改 LoggingFileName 属性的 set 访问器。

注意：可用代码片段名为 Mod10.LoggingFileNamePropertySetAccessor，你可以使用它来添加此代码。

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
        loggingFileWriter.WriteLine("Log file status checked - Created");
        loggingFileWriter.WriteLine("Collecting Started");
    }
    else
    {
        loggingFileWriter = new StreamWriter(loggingFileName);
        loggingFileWriter.WriteLine("Log file status checked - Opened");
        loggingFileWriter.WriteLine("Collecting Started");
    }
    loggingFileWriter.WriteLine("Log File Changed Successfully");
}
```

LoggingFileName 属性的 set 访问器检查日志文件当前是否打开。如果日志文件尚未打开，set 访问器将简单地更新本地字段。但是，如果日志文件已打开，访问器将关闭当前日志文件，并使用新文件名打开一个新日志文件，同时更新本地字段。

- 12. 生成解决方案并更正任何错误。

## 练习 3：使用类公开的属性

### 场景

在本练习中，你将使用测试 harness 应用程序来测试你在上一练习中开发的 MeasureDataDevice 类的功能。

本练习的主要任务如下：

- 1. 将测试 harness 添加到解决方案。
- 2. 更新测试 harness。
- 3. 使用测试 harness 测试属性。

### 任务 1：将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚修改的 MeasureDataDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。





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





- 2. 打开 Visual Studio 2010。

- 3. 打开 E:\Labfiles\Lab 10\Lab B\Ex1\Starter 文件夹中的 Module10 解决方案。

### 任务 2：向 ControlRegister 类添加索引器

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 ControlRegister.cs 文件。

- 3. 删除注释 TODO: Add an indexer to enable access to individual bits in the control register，并向类添加公共索引器。索引器应将名为 index 的 int 作为参数并返回 int。

- 4. 向索引器添加 get 访问器。在 get 访问器中，添加代码以确定 registerData 对象中由 index 参数指定的位是设置为 0 还是 1，并返回该位的值。

> 提示：使用逻辑 AND 运算符 (&) 和左移运算符 (<<) 来确定将 registerData 对象中的值左移 index 对象的值后的结果是否为零或非零。如果结果为零，则返回 0；否则，返回 1。您可以使用以下代码示例来协助完成此步骤。

```csharp
// Incomplete-Use this as part of your solution.
// (registerData & (1 << index)) != 0
```

- 5. 向索引器添加 set 访问器。在 set 访问器中，添加代码以验证指定的参数是否为 1 或 0。如果不是这些值之一，则抛出带有消息 "Argument must be 1 or 0" 的 ArgumentException 异常。

- 6. 在 set 访问器中，如果 value 为 1，则添加代码以将 registerData 字段中由 index 对象指定的位设置为 1；否则，将此位设置为 0。

> 提示：使用复合赋值运算符 |= 和 &= 将整数值中的指定位设置为 1 或 0。使用表达式 (1 << index) 来确定要设置的整数值中的哪一位。

- 7. 生成解决方案并更正任何错误。

## 练习 2：使用类公开的索引器

### 场景

在本练习中，您将使用测试程序来访问在上一个练习中实现的 ControlRegister 类中的位。

本练习的主要任务如下：

- 1. 将测试程序添加到解决方案中。
- 2. 更新测试程序。
- 3. 使用测试程序测试 ControlRegister 类。

### 任务 1：将测试程序添加到解决方案中

本实验的测试程序应用程序是一个简单的控制台应用程序，旨在测试您已向其添加索引器的 ControlRegister 类的功能。它不包含任何异常处理，以确保不会隐藏您开发的类抛出的任何异常。

- 1. 将测试程序添加到解决方案中。测试程序是一个名为 Exercise2TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab B\Ex2\Starter\Exercise2TestHarness 文件夹中。
- 2. 将 Exercise2TestHarness 项目设置为解决方案的启动项目。

### 任务 2：更新测试程序

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Program.cs 文件。
- 3. 删除 TODO 注释。
- 4. 添加代码以创建名为 register 的 ControlRegister 类的新实例。
- 5. 添加代码以将 register 对象的 RegisterData 属性设置为 8。
- 6. 添加以下代码，该代码将写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：可使用名为 Mod10WriteRegisterData 的代码片段来添加此代码。

```csharp
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 7. 添加语句以将消息“Set Bit 1 to 1”写入控制台。

- 8. 添加语句以将 register 对象中索引 1 处的位设置为 1。

- 9. 添加代码以向控制台写入一个空行。

- 10. 添加以下代码，该代码将写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：您可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```csharp
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 11. 添加语句以将消息“Set Bit 0 to 1”写入控制台。

- 12. 添加代码以将 register 对象中索引 0 处的位设置为 1。

- 13. 添加代码以向控制台写入一个空行。

- 14. 添加以下代码，该代码将写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：您可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```csharp
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 15. 生成解决方案并更正任何错误。

### 任务 3：使用测试程序测试 ControlRegister 类

- 1. 启动 Exercise2TestHarness 应用程序。

- 2. 验证控制台输出是否正确。输出应类似于以下代码示例。

```
RegisterData : 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData : 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 0 to 1

RegisterData : 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. 关闭 Exercise2TestHarness 窗口。

- 4. 关闭 Visual Studio。

## 实验 C：重载运算符

- 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型
- 练习 2：为 Matrix 类型实现运算符
- 练习 3：测试 Matrix 类型的运算符

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：40 分钟

### 目标

完成本实验后，您将能够：

- 定义模拟矩阵的新类型。
- 为矩阵类型实现运算符。
- 使用矩阵类型定义的运算符。

### 简介

在本实验中，您将创建模拟方阵的新类型。您将为该类型实现加法、减法和乘法运算符，并测试这些运算符是否正确运行。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_185_0.png)

Fabrikam, Inc. 生产的某些工程设备必须执行涉及矩阵的计算。您被要求实现一种新的、可重用的类型，该类型可以执行简单的矩阵操作。

在本实验中，您将创建名为 **Matrix** 的新类型。该类型将实现简单的 n × n 方阵。n 的值将在构造函数中指定，矩阵的数据将保存在二维数组中。**Matrix** 类型将通过数组属性提供对数组中数据的读/写访问。

您将为 **Matrix** 类型实现以下运算符：

- * 运算符将执行矩阵乘法。它将返回一个新矩阵，该新矩阵是乘以作为参数提供的另一个矩阵的乘积。

- + 运算符将执行矩阵加法。它将返回一个新矩阵，该新矩阵是添加作为参数提供的另一个矩阵的结果。

- - 运算符将执行矩阵减法。它将返回一个新矩阵，该新矩阵是减去作为参数提供的另一个矩阵的结果。





所有运算符都将执行错误检查，以确保矩阵兼容。

要添加矩阵，请将一个矩阵中的每个元素与另一个矩阵中的相应元素相加。要添加两个矩阵 y 和 z，请通过将元素 y[a, b] 与 z[a, b] 相加来计算结果矩阵中的每个元素 x[a, b]。减去矩阵类似；对于结果矩阵中的每个元素 x[a, b]，计算 y[a, b] - z[a, b]。

要相乘矩阵，请计算一个矩阵中每行的值与另一个矩阵中每列的值的乘积之和。要计算结果矩阵中的每个元素 x[a, b]，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。例如，要计算放置在结果矩阵中 x[3,2] 的值，请计算第一个矩阵中第 3 行的每个值与第二个矩阵中第 2 列的每个值的乘积之和。

## 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型

### 场景

在此练习中，您将定义一个 Matrix 类来表示矩阵。您将向该类添加索引器，以便访问矩阵中的单个数据项，并将重写 ToString 方法以返回表示矩阵的格式化字符串。您还将定义一个 MatrixNotCompatibleException 异常类。当运算符应用于两个不兼容的矩阵时，将使用 MatrixNotCompatibleException 类；例如，因为它们的大小不同。MatrixNotCompatibleException 类将包括作为只读属性公开的字段，以引用执行操作的矩阵。这些字段将通过构造函数设置。

此练习的主要任务如下：

- 1. 打开启动项目。
- 2. 创建 Matrix 类。
- 3. 创建 MatrixNotCompatibleException 异常类。

### 任务 1：打开启动项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 10\Lab C\Ex1\Starter 文件夹中的 Module10 解决方案。

### 任务 2：创建 Matrix 类

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 Matrix.cs 文件。

- 3. 删除注释 TODO: Add the Matrix class，并向 MatrixOperators 命名空间添加一个公共 Matrix 类。

- 4. 向 Matrix 类添加一个名为 data 的二维整数数组。

- 5. 向 Matrix 类添加一个公共构造函数。构造函数应接受一个名为 size 的单个整数参数，并使用传递给构造函数的值作为数组每个维度的大小，将 data 数组初始化为方形数组。

- 6. 在构造函数之后，添加以下代码以向类添加索引器。您可以手动键入此代码，也可以使用 Mod10MatrixClassIndexer 代码片段。

```
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            return data[RowIndex, ColumnIndex];
        }
    }
    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
```

索引器接受两个参数，一个指示行，另一个指示列。索引器检查值是否在当前矩阵的范围内（即它们不大于矩阵），然后从 data 数组返回索引项的值。

- 7. 在索引器之后，添加以下代码以重写 **Matrix** 类的 **ToString** 方法。您可以手动键入此代码，也可以使用 Mod10MatrixClassToStringMethod 代码片段。

```
public override string ToString()
{
    StringBuilder builder = new StringBuilder();

    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }

    return builder.ToString();
}
```

- 8. 生成解决方案并更正任何错误。

### 任务 3：创建 MatrixNotCompatibleException 异常类

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 如果尚未打开，请打开 Matrix.cs 文件。

- 3. 删除注释 TODO: Add the MatrixNotCompatibleException exception class，并向 MatrixOperators 命名空间添加一个公共 MatrixNotCompatibleException 类。

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。

- 5. 向 MatrixNotCompatibleException 类添加一个名为 firstMatrix 的 Matrix 类型字段，并将其实例化为 null。

- 6. 向 MatrixNotCompatibleException 类添加一个名为 secondMatrix 的 Matrix 类型字段，并将其实例化为 null。

- 7. 向 MatrixNotCompatibleException 类添加一个名为 FirstMatrix 的 Matrix 类型属性，然后添加一个返回 firstMatrix 字段的 get 访问器。

- 8. 向 MatrixNotCompatibleException 类添加一个名为 SecondMatrix 的 Matrix 类型属性，然后添加一个返回 secondMatrix 字段的 get 访问器。

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。您可以手动键入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

```
public MatrixNotCompatibleException()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}

public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- 10. 向 **MatrixNotCompatibleException** 类添加一个构造函数。构造函数应接受两个 **Matrix** 对象和一个 **string** 对象作为参数。构造函数应使用 **string** 对象调用 **base** 构造函数，并使用 **Matrix** 参数实例化 **matrix1** 和 **matrix2** 字段。

- 11. 生成解决方案并更正任何错误。在练习结束时，您的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
    public class Matrix
    {
        int[,] data;

        public Matrix(int Size)
        {
            data = new int[Size, Size];
        }

        public int this[int RowIndex, int ColumnIndex]
        {
            get
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    return data[RowIndex, ColumnIndex];
                }
            }
            set
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    data[RowIndex, ColumnIndex] = value;
                }
            }
        }

        public override string ToString()
        {
            StringBuilder builder = new StringBuilder();
            // Iterate over every row in the matrix.
            for (int x = 0; x < data.GetLength(0); x++)
            {
                // Iterate over every column in the matrix.
                for (int y = 0; y < data.GetLength(1); y++)
                {
                    builder.AppendFormat("{0}\t", data[x, y]);
                }
                builder.Append(Environment.NewLine);
            }
            return builder.ToString();
        }
    }
    public class MatrixNotCompatibleException : Exception
    {
        Matrix firstMatrix = null;
        Matrix secondMatrix = null;
        public Matrix FirstMatrix
        {
            get
            {
                return firstMatrix;
            }
        }
        public Matrix SecondMatrix
        {
            get
            {
                return secondMatrix;
            }
        }
        public MatrixNotCompatibleException()
            : base()
        {
        }
    }
}





```
}
public MatrixNotCompatibleException(string message)
    : base(message)
{
}

public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}

public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
}
```

## 练习 2：为 Matrix 类型实现运算符

### 场景

在本练习中，你将向 Matrix 类添加加法、减法和乘法运算符。本练习中添加的运算符仅在两个操作数为相同大小的矩阵时才会运行。你将确保操作数大小相同–如果不相同，则会引发 MatrixNotCompatibleException 异常。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 Matrix 类添加加法运算符。
- 3. 向 Matrix 类添加减法运算符。
- 4. 向 Matrix 类添加乘法运算符。

### 任务 1：打开入门项目

注意：仅在你无法完成练习 1 时才执行此任务。如果你已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接跳转到任务 2：向 Matrix 类添加加法运算符。

- 打开 E:\Labfiles\Lab 10\Lab C\Ex2\Starter 文件夹中的 Module10 解决方案。

### 任务 2：向 Matrix 类添加加法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Matrix.cs 文件。
- 3. 将注释 "TODO Add an addition operator to the Matrix class" 替换为 + 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 + 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的和，并将结果存储在 newMatrix 矩阵的对应位置。

提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

### 任务 3：向 Matrix 类添加减法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果 Matrix.cs 文件尚未打开，请打开它。
- 3. 将注释 "TODO Add a subtraction operator to the Matrix class" 替换为 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的差，并将结果存储在 newMatrix 矩阵的对应位置。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 - 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

### 任务 4：向 Matrix 类添加乘法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果 Matrix.cs 文件尚未打开，请打开它。
- 3. 将注释 "TODO Add a multiplication operator to the Matrix class" 替换为 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 向条件块添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x<sub>i,j</sub>，你必须计算第一个矩阵中第 i 行的每个值与第二个矩阵中第 j 列的每个值的乘积之和。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

## 练习 3：测试 Matrix 类型的运算符

### 场景

在本练习中，你将使用测试 harness 来测试在上一个练习中开发的 Matrix 类中的运算符。

本练习的主要任务如下：

- 1. 将测试 harness 添加到解决方案中。
- 2. 添加代码以测试 Matrix 类中的运算符。
- 3. 使用测试 harness 测试矩阵运算符。

### 任务 1：将测试 harness 添加到解决方案中

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类引发的任何异常。

- 1. 将测试 harness 添加到解决方案中。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹中。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目。

### 任务 2：添加代码以测试 Matrix 类中的运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Program.cs 文件。
- 3. 查看 Main 方法。
  该方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并用示例数据填充它们。然后，该方法使用 ToString 方法将它们的内容显示到控制台。
- 4. 删除 TODO 注释。
- 5. 添加一条语句，将消息 "Matrix 1 + Matrix 2." 写入控制台。
- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的和填充它。
- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。
- 8. 添加一条语句，将消息 "Matrix 1 - Matrix 2." 写入控制台。
- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。
- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。
- 11. 添加一条语句，将消息 "Matrix 1 × Matrix 2." 写入控制台。
- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的乘积填充它。
- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。
- 14. 生成解决方案并纠正任何错误。

### 任务 3：使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序。
- 2. 验证控制台输出是否正确。输出应类似于以下内容。





```
Matrix 1:
1 2 3
4 5 6
7 8 9

Matrix 2:
9 8 7
6 5 4
3 2 1

Matrix 1 + 2:
10 10 10
10 10 10
10 10 10

Matrix 1 - 2:
-8 -6 -4
-2 0 2
4 6 8

Matrix 1 x 2:
30 24 18
84 69 54
138 114 90
```

- 3. 关闭控制台窗口。
- 4. 关闭 Visual Studio。

## 模块 11

## 实验说明：解耦方法和处理事件

内容：

- 练习 1：引发和处理事件 4
- 练习 2：使用 Lambda 表达式指定代码 14

## 实验：解耦方法和处理事件

- 练习 1：引发和处理事件
- 练习 2：使用 Lambda 表达式指定代码

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

## 目标

完成本实验后，您将能够：

- 引发事件并使用委托处理它。
- 使用 Lambda 表达式抽象方法和操作。

## 简介

在本实验中，您将定义和引发事件，并使用委托处理它们。您将使用 Lambda 表达式指定要执行的操作，并通过调用 Lambda 表达式运行这些操作。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_201_0.png)

您被要求为记录测量数据的测量设备添加更多功能。当测量设备检测到被测对象发生变化时，会进行新的测量。这些变化可能随时发生。您被要求修改驱动这些设备的软件，以便每次进行新测量时都触发一个事件。必须能够从客户端应用程序暂停数据收集过程，停止接收测量值，然后稍后重新启动收集过程。

接收新测量值的速率是可变的；因此，不容易判断设备是否仍在运行。您被要求为设备添加心跳功能，以定期触发事件，通知客户端应用程序设备仍在工作。心跳事件还应向客户端应用程序返回一个日期时间戳。心跳间隔应在创建 MeasureDataDevice 对象时设置。

## 练习 1：引发和处理事件

在本练习中，您将修改 IMeasuringDevice 接口并添加一个名为 NewMeasurementTaken 的事件。每当设备检测到变化并进行新测量时，都会触发此事件。

您将修改上一个实验中的 MeasureDataDevice 抽象类并实现此事件。NewMeasurementTaken 事件将在设备用新测量值填充内部缓冲区并记录该值后发生。

您将使用 BackgroundWorker 组件轮询新测量值。新测量值的轮询将在 DoWork 事件中进行，ProgressReported 事件将引发 NewMeasurementTaken 事件，以通知客户端应用程序已进行新测量。

您将使用 RunWorkerAsync 方法启动后台线程，设备将支持使用 CancelWorkerAsync 方法取消后台线程。

您将使用现有的 WPF 应用程序测试新功能，该应用程序创建 MeasureMassDevice 类的实例，并使用委托捕获其引发的事件。WPF 应用程序应能够暂停然后重新启动 MeasureMassDevice 类。

本练习的主要任务如下：

- 1. 打开 Events 解决方案。
- 2. 创建扩展 IMeasuringDevice 接口的新接口。
- 3. 将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类。
- 4. 将 BackgroundWorker 成员添加到 MeasureDataDevice 类。
- 5. 将 GetMeasurements 方法添加到 MeasureDataDevice 类。
- 6. 实现 dataCollector_DoWork 方法。
- 7. 实现 dataCollector_ProgressChanged 方法。
- 8. 调用 GetMeasurements 方法以开始收集测量值。
- 9. 调用 CancelAsync 方法以停止收集测量值。
- 10. 在销毁 MeasureDataDevice 对象时释放 BackgroundWorker 对象。
- 11. 更新 UI 以处理测量事件。
- 12. 实现 device_NewMeasurementTaken 事件处理方法。
- 13. 断开事件处理程序。
- 14. 测试解决方案。

## 任务 1：打开 Events 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 在 E:\Labfiles\Lab 11\Ex1\Starter 文件夹中打开 Events 解决方案。

## 任务 2：创建扩展 IMeasuringDevice 接口的新接口

- 1. 在 MeasuringDevice 项目中，在名为 IEventEnabledMeasuringDevice.cs 的文件中添加名为 IEventEnabledMeasuringDevice 的新接口。

> 注意：创建扩展现有接口的新接口是良好的编程实践，因为它保留了原始接口的结构，以便与现有代码保持向后兼容。所有现有代码都可以引用原始接口，而新代码可以引用新接口并利用任何新功能。

- 2. 修改接口定义，使 IEventEnabledMeasuringDevice 接口扩展 IMeasuringDevice 接口。
- 3. 在 IEventEnabledMeasuringDevice 接口中，使用基础 EventHandler 委托添加名为 NewMeasurementTaken 的事件。
- 4. 生成应用程序以使 Microsoft IntelliSense® 反映您的更改。

## 任务 3：将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类

- 1. 查看任务列表。
- 2. 找到“TODO - 修改类定义以实现扩展接口”任务，然后双击该任务。此任务位于 MeasureDataDevice 类文件中。
- 3. 删除“TODO - 修改类定义以实现扩展接口”注释，然后修改类定义以实现 IEventEnabledMeasuringDevice 接口，而不是 IMeasuringDevice 接口。
- 4. 在任务列表中，找到“TODO - 添加 NewMeasurementTaken 事件”任务，然后双击该任务。此任务位于 MeasureDataDevice 类的末尾。
- 5. 删除“TODO - 添加 NewMeasurementTaken 事件”注释，然后使用与接口相同的签名声明名为 NewMeasurementTaken 的事件。
- 6. 在事件下方，删除“TODO - 添加 OnMeasurementTaken 方法”注释，然后添加一个名为 OnNewMeasurementTaken 的受保护虚拟方法。该方法不应接受任何参数，并且返回类型为 void。MeasureDataDevice 类将使用此方法引发 NewMeasurementTaken 事件。
- 7. 在 OnNewMeasurementTaken 方法中，添加代码以检查是否有 NewMeasurementTaken 事件的订阅者；如果有，则引发该事件。EventHandler 委托的签名定义了两个参数：一个 object 参数，指示引发事件的对象，以及一个 EventArgs 参数，提供传递给事件处理程序的任何其他数据。将 object 参数设置为 this，将 EventArgs 参数设置为 null。

> 注意：在引发事件之前检查是否有订阅者是良好的编程实践。如果事件没有订阅者，则相关委托为 null，如果引发事件，.NET Framework 运行时将引发异常。

## 任务 4：将 BackgroundWorker 成员添加到 MeasureDataDevice 类

- 1. 在任务列表中，找到“TODO - 声明 BackgroundWorker 以生成数据”任务，然后双击该任务。此任务位于 MeasureDataDevice 类的顶部附近。
- 2. 删除“TODO - 声明 BackgroundWorker 以生成数据”注释，然后向类中添加一个名为 dataCollector 的私有 BackgroundWorker 成员。





## 任务 5: 向 MeasureDataDevice 类添加 GetMeasurements 方法

GetMeasurements 方法将初始化 dataCollector BackgroundWorker 成员以轮询新测量值，并在每次检测到新测量值时引发 NewMeasurementTaken 事件。

- 1. 在任务列表中，找到 TODO - 实现 GetMeasurements 方法任务，然后双击此任务。
- 2. 删除 TODO - 实现 GetMeasurements 方法注释，然后向类添加一个名为 GetMeasurements 的新公共方法。此方法不应采用任何参数且不返回值。
- 3. 在 GetMeasurements 方法中，添加代码以执行以下操作：
  - a. 实例化 dataCollector BackgroundWorker 成员。
  - b. 指定 dataCollector BackgroundWorker 成员支持取消。
  - c. 指定 dataCollector BackgroundWorker 成员在运行时报告进度。

Hint: 设置 WorkerSupportsCancellation 和 WorkerReportsProgress 属性。

- 4. 添加以下代码以实例化一个引用名为 dataCollector_DoWork 方法的 DoWorkEventHandler 委托。将委托附加到 dataCollector 成员的 DoWork 事件属性。当引发 DoWork 事件时，dataCollector 对象将调用 dataCollector_DoWork 方法。

Hint: 使用 IntelliSense 为 dataCollector_DoWork 方法生成代码存根。为此，键入代码行的前半部分，直到 += 运算符，然后按两次 TAB 键。Visual Studio 使用内置代码片段完成代码行并添加方法存根。每次使用 += 复合赋值运算符将事件处理程序挂钩到事件时，都可以这样做。

```
...
dataCollector.WorkerReportsProgress = true;
dataCollector_DoWork +=
new DoWorkEventHandler(dataCollector_DoWork);
} ...
```

- 5. 使用与上一步相同的技术，实例化一个引用名为 dataCollector_ProgressChanged 方法的 **ProgressChangedEventHandler** 委托。将此委托附加到 **dataCollector** 成员的 **ProgressChanged** 事件属性。当引发 **ProgressChanged** 事件时，**dataCollector** 对象将调用 **dataCollector_ProgressChanged** 方法。

- 6. 添加代码以异步启动 **dataCollector BackgroundWorker** 对象运行。

## 任务 6: 实现 dataCollector_DoWork 方法

- 1. 在 **GetMeasurements** 方法下方，找到 **dataCollector_DoWork** 方法。

此方法在上一任务期间生成。它在后台线程上运行，其目的是收集和存储测量数据。

- 2. 在 **dataCollector_DoWork** 方法中，删除引发 **NotImplementedException** 异常的语句，并添加代码以执行以下操作：
  - a. 使用包含 10 个项的新整数数组实例化 **dataCaptured** 数组。
  - b. 定义初始值为零的整数 **i**。您将使用此变量来跟踪 **dataCaptured** 数组中的当前位置。
  - c. 添加一个 **while** 循环，该循环运行直到 **dataCollector.CancellationPending** 属性为 **false**。

- 3. 在 **while** 循环中，添加代码以执行以下操作：
  - a. 调用 **controller.TakeMeasurement** 方法，并将结果存储在整数 **i** 指示的位置的 **dataCaptured** 数组中。**controller** 对象的 **TakeMeasurement** 方法会阻塞，直到有新测量值可用。
  - b. 将 **mostRecentCapture** 属性更新为包含整数 **i** 指示的位置的 **dataCaptured** 数组中的值。
  - c. 如果 **disposed** 变量的值为 **true**，则终止 **while** 循环。此步骤确保在销毁 **MeasureDataDevice** 对象时停止测量收集。

- 4. 在 **while** 循环中，在您在上一步中添加的语句之后添加代码以执行以下操作：
  - a. 检查 loggingFileWriter 属性是否为 null。
  - b. 如果 loggingFileWriter 属性不为 null，则调用 loggingFileWriter.WriteLine 方法，传递格式为“Measurement - mostRecentMeasure”的字符串参数，其中 mostRecentMeasure 是 mostRecentMeasure 变量的值。

> **注意:** loggingFileWriter 属性是一个简单的 StreamWriter 对象，用于写入文本文件。此属性在 StartCollecting 方法中初始化。您可以使用 WriteLine 方法向 StreamWriter 对象写入。

- 5. 在 while 循环末尾添加一行代码以调用 dataCollector.ReportProgress 方法，并将零作为参数传递。

ReportProgress 方法引发 ReportProgress 事件，通常用于返回分配给 BackgroundWorker 对象的任务的百分比完成度。您可以使用 ReportProgress 事件来更新 UI 中的进度条或时间估计。在此示例中，由于任务将无限期运行直到被取消，您将使用 ReportProgress 事件作为机制，提示 UI 使用新测量值刷新显示。

- 6. 在 while 循环末尾添加代码以执行以下操作：
  - a. 递增整数 i。
  - b. 如果整数的值大于九，则将 i 重置为零。

您正在使用整数 i 作为指向 dataCaptured 数组中下一个要写入位置的指针。此数组有空间容纳 10 个测量值。当填充元素 9 时，设备将从元素 0 开始覆盖数据。

## 任务 7: 实现 dataCollector_ProgressChanged 方法

- 1. 找到 dataCollector_ProgressChanged 方法。

此方法在早期任务期间生成。它在引发 ProgressChanged 事件时运行。在此练习中，当 dataCollector_DoWork 方法获取并存储新测量值时，此事件会发生。

- 2. 在事件处理程序中，删除异常代码，然后调用 OnNewMeasurementTaken 方法，不传递任何参数。

OnNewMeasurementTaken 方法引发您之前定义的 NewMeasurementTaken 事件。您将修改 UI 以订阅此事件，以便在引发该事件时，UI 可以更新显示的信息。

## 任务 8: 调用 GetMeasurements 方法以开始收集测量值

- 1. 在任务列表中，找到 TODO - 调用 GetMeasurements 方法任务，然后双击此任务。此任务位于 StartCollecting 方法中。
- 2. 删除 TODO - 调用 GetMeasurements 方法注释，并添加一行代码以调用 GetMeasurements 方法。

## 任务 9: 调用 CancelAsync 方法以停止收集测量值

- 1. 在任务列表中，找到 TODO - 取消数据收集器任务，然后双击此任务。此任务位于 StopCollecting 方法中。
- 2. 删除 TODO - 取消数据收集器注释，并添加代码以执行以下操作：
  - a. 检查 dataCollector 成员是否不为 null。
  - b. 如果 dataCollector 成员不为 null，则调用 CancelAsync 方法以停止 dataCollector BackgroundWorker 对象执行的工作。

## 任务 10: 在销毁 MeasureDataDevice 对象时释放 BackgroundWorker 对象

- 1. 在任务列表中，找到 TODO - 释放数据收集器任务，然后双击此任务。此任务位于 MeasureDataDevice 类的 Dispose 方法中。
- 2. 删除 TODO - 释放数据收集器注释，并添加代码以执行以下操作：
  - a. 检查 dataCollector 成员是否不为 null。
  - b. 如果 dataCollector 成员不为 null，则调用 Dispose 方法以释放 dataCollector 实例。

## 任务 11: 更新 UI 以处理测量事件

- 1. 在任务列表中，找到 TODO - 声明引用 NewMeasurementEvent 的委托任务，然后双击此任务。此任务位于 MainWindow.xaml 窗口的代码隐藏文件中。
- 2. 删除注释，并添加代码以定义名为 newMeasurementTaken 的 EventHandler 类型的委托。
- 3. 在 startCollecting_Click 方法中，删除注释 TODO - 使用委托引用事件处理程序，并添加代码以使用基于名为 device_NewMeasurementTaken 的方法的新 EventHandler 委托初始化 newMeasurementTaken 委托。您将在下一任务中创建 device_NewMeasurementTaken 方法。

> 注意: 您无法使用 IntelliSense 自动生成 device_NewMeasurementTaken 方法的存根，如同在早期任务中所做的那样。

- 4. 在 startCollecting_Click 方法中，删除注释 TODO - 将事件处理程序挂钩到事件，并添加代码以将 newMeasurementTaken 委托连接到 device 对象的 NewMeasurementTaken 事件。device 对象是 MeasureMassDevice 类的实例，该类继承自 MeasureDataDevice 抽象类。

> 提示: 要将委托连接到事件，请在事件上使用 += 复合赋值运算符。

## 任务 12: 实现 device_NewMeasurementTaken 事件处理程序方法

- 1. 在任务列表中，找到 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 任务，然后双击此任务。
- 2. 删除 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 注释，并添加一个名为 device_NewMeasurementTaken 的私有事件处理程序方法。该方法不应返回值，但应采用以下参数：
  - a. 一个名为 sender 的对象。





- b. 名为 e 的 EventArgs 对象。

- 3. 在 device_NewMeasurementTaken 方法中，添加代码以检查 device 成员是否不为 null。如果 device 成员不为 null，则执行以下任务：
  - a. 使用 device.MostRecentMeasure 属性的值更新 mostRecentMeasureBox 文本框的 Text 属性。
    > **提示:** 使用 ToString 方法将 device.MostRecentMeasure 属性返回的值从整数转换为字符串。
  - b. 使用 device.MetricValue 方法返回的值更新 metricValueBox 文本框的 Text 属性。
  - c. 使用 device.ImperialValue 方法返回的值更新 imperialValueBox 文本框的 Text 属性。
  - d. 将 rawDataValues.ItemsSource 属性重置为 null。
  - e. 将 rawDataValues.ItemsSource 属性设置为 device.GetRawData 方法返回的值。
    > **注意:** 最后两个步骤都是必需的，以确保 WPF 窗口上“原始数据”框使用的数据绑定机制能正确更新显示。

## ▶ 任务 13: 断开事件处理程序

- 1. 在任务列表中找到“TODO - 断开事件处理程序”任务，然后双击该任务。此任务位于 stopCollecting_Click 方法中，该方法在用户单击“停止采集”按钮时运行。
- 2. 删除“TODO - 断开事件处理程序”注释，并添加代码以将 newMeasurementTaken 委托从 device.NewMeasurementTaken 事件中断开。
  > **提示:** 要从事件中断开委托，请在事件上使用 -= 复合赋值运算符。

## 任务 14: 测试解决方案

- 1. 生成项目并更正任何错误。
- 2. 启动应用程序。
- 3. 单击“开始采集”，并验证测量值开始出现在“原始数据”框中。
  应用程序使用的 MeasureMassDevice 对象进行公制测量并存储它们，然后引发 NewMeasurementTaken 事件。该事件调用代码以使用最新信息更新 UI。继续观察“原始数据”列表框，以查看缓冲区填充数据并开始覆盖较早的值。
- 4. 单击“停止采集”，并验证 UI 不再更新。
- 5. 再次单击“开始采集”。验证“原始数据”列表框已清除，并且新的测量数据已被捕获并显示。
- 6. 单击“停止采集”
- 7. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2: 使用 Lambda 表达式指定代码

在本练习中，你将声明一个新的委托类型和一个新的 EventArgs 类型以支持 HeartBeat 事件。你将修改 IMeasuringDevice 接口和 MeasureDataDevice 类，以使用 BackgroundWorker 对象生成心跳。你将使用 Lambda 表达式指定在新线程上运行的代码。

在 ReportProgress 事件处理程序中，你将使用另一个 Lambda 表达式指定用于通知客户端应用程序的代码。

你将在 WPF 应用程序中使用 Lambda 表达式处理 HeartBeat 事件。

本练习的主要任务如下：

- 1. 打开 Events 解决方案。
- 2. 定义一个新的 EventArgs 类以支持心跳事件。
- 3. 声明一个新的委托类型。
- 4. 更新 IEventEnabledMeasuringDevice 接口。
- 5. 将 **心跳** 事件和 **心跳间隔** 属性添加到 **MeasureDataDevice** 类。
- 6. 使用 **BackgroundWorker** 对象生成心跳。
- 7. 当 **MeasureDataDevice** 对象开始运行时，调用 **StartHeartBeat** 方法。
- 8. 当 **MeasureDataDevice** 对象被销毁时，释放 heartBeatTimer **BackgroundWorker** 对象。
- 9. 更新 **MeasureMassDevice** 类的构造函数。
- 10. 在 UI 中处理 **心跳** 事件。
- 11. 测试解决方案。

### 任务 1: 打开 Events 解决方案

- • 在 E:\Labfiles\Lab 11\Ex2\Starter 文件夹中打开 Events 解决方案。

> **注意:** Ex2 文件夹中的 Events 解决方案在功能上与你在练习 1 中完成的代码相同；但是，它包含一个更新的任务列表，以使你能够完成本练习。

### 任务 2: 定义一个新的 EventArgs 类以支持心跳事件

- 1. 在 MeasuringDevice 项目中，添加一个名为 HeartBeatEvent.cs 的新代码文件。
- 2. 在代码文件中，添加 using 指令以将 System 命名空间带入作用域。
- 3. 在 MeasuringDevice 命名空间中定义一个名为 HeartBeatEventArgs 的新类。该类应扩展 EventArgs 类。
  > **注意:** 自定义事件参数类可以包含任意数量的属性；这些属性在引发事件时存储信息，使事件处理程序在处理事件时能够接收特定于事件的信息。
- 4. 在 HeartBeatEventArgs 类中，添加一个名为 TimeStamp 的只读自动 DateTime 属性。
- 5. 向 HeartBeatEventArgs 类添加一个构造函数。构造函数不应接受任何参数，并将 TimeStamp 属性初始化为构造类时的日期和时间。构造函数还应扩展基类构造函数。

### 任务 3: 声明一个新的委托类型

在 HeartBeatEventArgs 类下方，声明一个名为 HeartBeatEventHandler 的公共委托类型。该委托应引用一个不返回值但具有以下参数的方法：

- a. 一个名为 sender 的 object 参数。
- b. 一个名为 args 的 HeartBeatEventArgs 参数。

### 任务 4: 更新 IEventEnabledMeasuringDevice 接口

- 1. 在任务列表中找到“TODO - 在接口中定义新事件”任务，然后双击该任务。此任务位于 IEventEnabledMeasuringDevice 接口中
- 2. 删除此注释，并向接口添加一个名为 HeartBeat 的事件。该事件应指定订阅者使用 HeartBeatEventHandler 委托类型来指定引发事件时要运行的方法。
- 3. 删除“TODO - 在接口中定义 HeartBeatInterval 成员”注释，然后向接口添加一个名为 HeartBeatInterval 的只读整数属性。当调用 get 访问器方法时，该属性应返回 heartBeatInterval 成员的值。该属性应具有私有 set 访问器方法，以使构造函数能够设置该属性。
- 4. 删除“TODO - 添加 HeartBeat 事件”注释，并添加 IEventEnabledMeasuringDevice 接口定义的 HeartBeat 事件。
- 5. 删除“TODO - 添加 OnHeartBeat 方法以引发事件”注释，并添加一个名为 OnHeartBeat 的受保护虚拟 void 方法，该方法不接受任何参数。
- 6. 在 OnHeartBeat 方法中，添加代码以执行以下操作：
  - a. 检查 HeartBeat 事件是否有任何订阅者。
  - b. 如果事件有订阅者，则引发该事件，将当前对象和 HeartBeatEventArgs 对象的新实例作为参数传递。

### 任务 6: 使用 BackgroundWorker 对象生成心跳

- 1. 删除“TODO - 声明用于生成心跳的 BackgroundWorker”注释，然后定义一个名为 heartBeatTimer 的私有 BackgroundWorker 对象。
- 2. 删除“TODO - 使用 Lambda 表达式创建配置 BackgroundWorker 的方法”注释，并声明一个名为 StartHeartBeat 的私有方法，该方法不接受任何参数且不返回值。
- 3. 在 StartHeartBeat 方法中，添加代码以执行以下操作：
  - a. 实例化 heartBeatTimer BackgroundWorker 对象。
  - b. 配置 heartBeatTimer 对象以支持取消。
  - c. 配置 heartBeatTimer 对象以支持进度通知。
- 4. 使用 Lambda 表达式为 heartBeatTimer DoWork 事件添加处理程序，以定义要执行的操作。Lambda 表达式应采用两个参数（使用名称 o 和 args）。在 Lambda 表达式主体中，添加一个不断迭代的 while 循环，并包含代码以执行以下操作：
  - a. 使用静态 Thread.Sleep 方法使当前线程休眠 HeartBeatInterval 属性指示的时间长度。
  - b. 检查 disposed 属性的值。如果值为 true，则终止循环。





- c. 调用 heartBeatTimer.ReportProgress 方法，将零作为参数传递。

注意：使用 += 复合赋值运算符来指定该方法将处理 DoWork 事件，定义 lambda 表达式的签名，然后使用 => 运算符来表示 lambda 表达式体的开始。

- 5. 使用另一个 lambda 表达式来创建方法体，为 heartBeatTimer.ReportProgress 事件添加处理程序。在 lambda 表达式体中，添加代码以调用 OnHeartBeat 方法，该方法引发 HeartBeat 事件。

- 6. 在 StartHeartBeat 方法末尾，添加一行代码以异步启动 heartBeatTimer BackgroundWorker 对象。

## 任务 7：当 MeasureDataDevice 对象开始运行时调用 StartHeartBeat 方法

- 1. 在任务列表中，找到“TODO - 从 StartCollecting 方法调用 StartHeartBeat()”任务，然后双击此任务。该任务位于 StartCollecting 方法中。

- 2. 删除此注释，并添加一行代码来调用 StartHeartBeat 方法。

## 任务 8：当 MeasureDataDevice 对象销毁时释放 heartBeatTimer BackgroundWorker 对象

- 1. 在任务列表中，找到“TODO - 释放 heartBeatTimer BackgroundWorker”任务，然后双击此任务。该任务位于 Dispose 方法中。

- 2. 删除注释并添加代码以检查 heartBeatTimer BackgroundWorker 对象不为 null。如果 heartBeatTimer 对象不为 null，则调用 BackgroundWorker 对象的 Dispose 方法。

您现在已使用 lambda 表达式更新了 MeasureDataDevice 抽象类以实现事件处理程序。为了使应用程序受益于这些更改，您必须修改扩展 MeasureDataDevice 类的 MeasureMassDevice 类。

## 任务 9：更新 MeasureMassDevice 类的构造函数

- 1. 打开 MeasureMassDevice 类文件。

- 2. 在类开头处，修改构造函数签名以接受名为 heartBeatInterval 的其他整数值。

- 3. 修改构造函数体，将 HeartBeatInterval 成员的值存储在 heartBeatInterval 成员中。

- 4. 在现有构造函数下方，删除“TODO – 添加调用前一个构造函数的链式构造函数”注释，并添加接受以下参数的第二个构造函数：

  - a. 一个名为 deviceUnits 的 Units 实例。

  - b. 一个名为 logFileName 的 string 实例。

- 5. 修改新构造函数以隐式调用现有构造函数。将 1000 作为 heartBeatInterval 参数值传递。

## 任务 10：在 UI 中处理 HeartBeat 事件

- 1. 在任务列表中，找到“TODO – 在 UI 中使用 lambda 表达式处理 HeartBeat 事件”任务，然后双击此任务。该任务位于 Monitor 项目中 MainWindow 窗口代码隐藏文件的 startCollecting_Click 方法中。

- 2. 删除注释，并添加一个 lambda 表达式来处理 deviceHeartBeat 事件。该 lambda 表达式应接受两个参数（将它们命名为 o 和 args）。在 lambda 表达式体中，添加代码以使用文本 "HeartBeat Timestamp: timestamp" 更新 heartBeatTimeStamp 标签，其中 timestamp 是 args.TimeStamp 属性的值。

> 提示：设置标签的 Content 属性以修改标签显示的文本。

## 任务 11：测试解决方案

- 1. 生成项目并更正任何错误。

- 2. 启动应用程序。

- 3. 单击“开始采集”，验证值是否像以前一样开始出现。还要注意，HeartBeat Timestamp 值现在每秒更新一次。

- 4. 单击 **停止采集**，验证 **RawData** 列表框不再更新。请注意，时间戳仍在继续更新，因为您的代码在停止采集时不会终止时间戳心跳。

- 5. 单击 **释放对象**，验证时间戳不再更新。

- 6. 关闭应用程序，然后返回到 Visual Studio。

- 7. 关闭 Visual Studio。

## 模块 12
实验说明：使用集合和构建泛型类型

- 内容：
- 实验 A：使用集合
- 练习 1：通过缓存数据优化方法 3
- 实验 B：构建泛型类型
- 练习 1：定义泛型接口 13
- 练习 2：实现泛型接口 14
- 练习 3：为 BinaryTree 项目实现测试程序 20
- 练习 4：实现泛型方法 22

## 实验 A：使用集合

- 练习 1：通过缓存数据优化方法

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：20 分钟

### 目标

完成本实验后，您将能够在开发的应用程序中使用集合类。

### 简介

在本实验中，您将使用集合来缓存数据并优化方法实现的算法。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_220_0.png)

在早期的一个项目中，您曾开发过一款工程设备软件，该软件使用高斯消元法求解联立方程组。功能良好，但性能需要改进。分析表明，该设备经常提供相同的输入变量集，因此您决定添加缓存功能。

### 练习 1：通过缓存数据优化方法

在此练习中，您将使用 Hashtable 集合在高斯消元方法中实现记忆化模式。计算完成后，结果将连同参数详细信息一起存储在 Hashtable 集合中（键将是参数的哈希值，数据将是一个包含参数值和计算结果的结构），然后方法再将结果返回给调用者。如果随后再次调用该方法，该方法首先会检查 Hashtable 集合，以确定之前是否使用过相同的参数值。如果是，该方法将从 Hashtable 集合返回结果，而不是执行耗时的、可能需要较长时间的计算。

此练习的主要任务如下：

- 1. 打开 Collections 解决方案。
- 2. 修改 Gauss 类以实现记忆化模式。
- 3. 测试解决方案。

### 任务 1：打开 Collections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 12\Lab A\Ex1\Starter 文件夹中的 Collections 解决方案。

### 任务 2：修改 Gauss 类以实现记忆化模式

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口。

MainWindow 窗口实现了一个简单的测试程序，以便您测试将用于执行高斯消元的方法。这是一款 Windows® Presentation Foundation (WPF) 应用程序，使用户能够输入由四个变量（w、x、y 和 z）组成的四个联立方程的系数。然后，它使用高斯消元法求解这些方程的解。结果将显示在屏幕的下半部分。

- 2. 查看任务列表。

- 3. 在任务列表中，找到“TODO - 添加静态 Hashtable”任务，然后双击此任务。

该任务位于 GaussianElimination 项目的 Gauss 类中。

- 4. 在 Gauss.cs 文件顶部的 using 语句列表末尾，添加一条语句以将 System.Collections 命名空间引入作用域。
- 5. 删除注释，然后添加代码以定义名为 results 的静态 Hashtable 对象。
- 6. 在 SolveGaussian 方法开头，在创建参数深拷贝的语句之前，添加代码以确保 results Hashtable 对象已初始化。如果该对象当前为 null，则创建该对象的新实例。





- 7. 添加代码以基于方法参数生成哈希键，方法是执行以下任务：
  - a. 定义名为 hashString 的新 StringBuilder 对象。
  - b. 遍历 coefficients 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - c. 遍历 rhs 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - d. 定义名为 hashValue 的新字符串对象，并将其初始化为 hashString.ToString 方法返回的值。

提示：此过程通过简单连接传递到方法中的值来生成哈希键。您可以使用更高级的哈希算法来生成更好的哈希。System.Security.Cryptography 命名空间包含许多可用于实现哈希的类。

- 8. 添加代码以检查 results 对象是否已包含具有 hashValue 字符串中值的键。如果是，则返回与 hashValue 键对应的 Hashtable 集合类中存储的值。如果 results 对象不包含 hashKey 键，则该方法应使用方法中的现有逻辑执行计算。

提示：Hashtable 对象将值作为对象存储和返回。在使用之前，必须将从 Hashtable 对象返回的值强制转换为适当的类型。在此情况下，将返回的值强制转换为 double 值数组。

- 9. 在任务列表中，找到 TODO - 将计算结果存储在 Hashtable 任务，然后双击此任务。
  此任务位于 SolveGaussian 方法的末尾附近。

- 10. 删除注释，然后向方法中添加代码，以将 rhsCopy 数组存储在 Hashtable 对象中，并指定 hashValue 对象作为键。

## 任务 3：测试解决方案

- 1. 生成解决方案并更正任何错误。
- 2. 运行应用程序。
- 3. 在 MainWindow 窗口中，输入以下方程，然后单击 Solve：

注意：如果以下方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

- -2w + x - y + z = 8
- -3w - x + 2y + z = -11
- -2w + x - 2y = -3
- 3w - x + 2y - 2z = -5

观察该操作大约需要五秒钟才能完成。

- 4. 验证是否显示以下结果：

- w = 4
- x = -17
- y = -11
- z = 6

- 5. 将第三个方程修改为与以下方程匹配，然后再次单击 Solve：

- -2w + x - 2y + 3z = -3

观察此操作也大约需要五秒钟才能完成。

- 6. 验证是否显示以下结果：

- w = -2
- x = 25
- y = 7
- z = -6

- 7. 撤销对第三个方程的更改，使所有方程与步骤 3 中的方程匹配，然后单击 Solve。观察这次操作完成所需的时间要短得多，因为它使用了先前生成的解决方案。

- 8. 关闭应用程序，然后关闭 Visual Studio。

## 实验 B：构建泛型类型

- 练习 1：定义泛型接口
- 练习 2：实现泛型接口
- 练习 3：为 BinaryTree 项目实现测试框架
- 练习 4：实现泛型方法

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：40 分钟

## 目标

完成本实验后，您将能够：

- 定义泛型接口。
- 实现泛型接口。
- 开发简单应用程序以测试泛型接口。
- 实现泛型方法。

## 简介

在本实验中，您将构建一个泛型集合类型，并编写可用于填充此类型实例的泛型方法。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_226_0.png)

Fabrikam, Inc. 生产的一种设备会捕获大量数据并需要对这些数据进行排序。您被要求设计和构建能够存储设备捕获的数据，并尽可能快速以有序方式呈现数据的软件。该软件必须能够存储支持有效比较的任何类型的数据。

该软件实现了有序二叉树，带有将数据插入适当位置的方法，以便在遍历树时，数据以排序顺序呈现。

二叉树是一种递归（自引用）数据结构，可以为空，也可以包含三个元素：一个通常称为节点的数据项，以及两个本身也是二叉树的子树。这两个子树通常称为左子树和右子树，因为它们通常分别位于节点的左侧和右侧。每个左子树或右子树要么为空，要么包含一个节点和其他子树。从理论上讲，整个结构可以无限延续。以下图像显示了小型二叉树的结构。

![](img/58e665958d3e4db56638a29e85f2aad9_227_0.png)

二叉树非常适合对数据进行排序。如果您从同一类型的无序对象序列开始，可以构建有序二叉树，然后遍历树以按顺序访问每个节点。以下代码示例显示了将项目 I 插入有序二叉树 T 的算法。

```
If the tree, T, is empty
Then
  Construct a new tree T with the new item I as the node, and empty
  left and
  right subtrees
Else
  Examine the value of the current node, N, of the tree, T
  If the value of N is greater than that of the new item, I
  Then
    If the left subtree of T is empty
    Then
      Construct a new left subtree of T with the item I as the node,
      and
      empty left and right subtrees
    Else
Insert I into the left subtree of T
End If
Else
If the right subtree of T is empty
Then
Construct a new right subtree of T with the item I as the node,
and
empty left and right subtrees
Else
Insert I into the right subtree of T
End If
End If
End If
End If
```

请注意，此算法是递归的，它会根据项目值与树中当前节点的比较结果，调用自身将项目插入左子树或右子树。

> 注意：大于表达式的定义取决于项目和节点中的数据类型。对于数值数据，大于可以是简单的算术比较；对于文本数据，可以是字符串比较。但是，其他形式的数据必须拥有自己的比较值方式。在此练习中，您将使用 IComparable 接口的 CompareTo 方法来比较元素。

如果您从空二叉树和无序对象序列开始，可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到有序树。以下图像显示了从一组五个整数构建树的过程步骤。

| 1 | 2 |
|---|---|
| 数据：1, 5, -2, 1, 6<br>树：(空) | 数据：5, -2, 1, 6<br>[树图：节点 1] |
| 3 | 4 |
| 数据：-2, 1, 6<br>[树图] | 数据：1, 6<br>[树图] |
| 5 | 6 |
| 数据：6<br>[树图] | 数据：<br>[树图] |

构建有序二叉树后，可以通过依次访问每个节点并打印找到的值来按顺序显示其内容。实现此任务的算法也是递归的，如以下代码示例所示。

```
If the left subtree is not empty
Then
Display the contents of the left subtree
End If
Display the value of the node
If the right subtree is not empty
Then
Display the contents of the right subtree
End If
```

以下图像显示了显示树的过程步骤。请注意，整数现在以升序显示。





![](img/58e665958d3e4db56638a29e85f2aad9_230_0.png)

![](img/58e665958d3e4db56638a29e85f2aad9_230_1.png)

![](img/58e665958d3e4db56638a29e85f2aad9_230_2.png)

![](img/58e665958d3e4db56638a29e85f2aad9_230_3.png)

![](img/58e665958d3e4db56638a29e85f2aad9_230_4.png)

## 练习 1：定义泛型接口

在本练习中，你将为名为 IBinaryTree 的泛型二叉树定义一个接口。该接口将指定以下方法：

- Add。此方法将向树中添加一个项。
- Remove。此方法将从树中删除第一个具有指定值的项。
- WalkTree。此方法将按排序顺序显示树的内容。

本练习的主要任务如下：

- 打开 GenericTypes 解决方案。
- 定义泛型 IBinaryTree 接口。

### 任务 1：打开 GenericTypes 解决方案

- 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 打开 Visual Studio 2010。
- 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段。
- 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案。

### 任务 2：定义泛型 IBinaryTree 接口

- 查看任务列表。
- 在任务列表中，找到 TODO - 定义 IBinaryTree 接口任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。
- 在 BinaryTree 命名空间中，定义一个名为 IBinaryTree 的新泛型公共接口。该接口应接受一个名为 TItem 的单一类型参数。指定该类型参数必须实现泛型 IComparable 接口。
- 在 IBinaryTree 接口中，定义以下公共方法：
  - Add 方法，它接受名为 newItem 的 TItem 对象作为参数，不返回值。
  - Remove 方法，它接受名为 itemToRemove 的 TItem 对象作为参数，不返回值。
  - WalkTree 方法，它不接受参数，也不返回值。
- 生成解决方案并更正任何错误。

## 练习 2：实现泛型接口

在本练习中，你将创建实现 IBinaryTree 接口的名为 BinaryTree 的泛型二叉树类型。
本练习的主要任务如下：

- 打开 GenericTypes 解决方案。
- 创建 Tree 类。

### 任务 1：打开 GenericTypes 解决方案

注意：仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接继续执行任务 2：创建 Tree 类。

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案。

### 任务 2：创建 Tree 类

- 在 BinaryTree 项目中，添加一个名为 Tree 的新类。
- 修改 Tree 类定义。此类应为公共泛型类，接受名为 TItem 的单一类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。
- 向 Tree 类添加以下自动属性：
  - 名为 NodeData 的 TItem 属性。
  - 名为 LeftTree 的泛型 Tree<TItem> 属性。
  - 名为 RightTree 的泛型 Tree<TItem> 属性。
- 向 Tree 类添加一个公共构造函数。构造函数应接受名为 nodeValue 的单一 TItem 参数。构造函数应使用 nodeValue 参数初始化 NodeData 成员，然后将 LeftTree 和 RightTree 成员设置为 null。
- 在构造函数之后，定义一个名为 Add 的方法。此方法应接受一个 TItem 对象作为参数，但不返回值。
- 在 Add 方法中，添加代码以将 newItem 对象插入到树中适当的位置，执行以下任务：
  - 将 newItem 对象的值与 NodeData 属性的值进行比较。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - 如果 newItem 对象的值小于 NodeData 属性的值，则执行以下操作将 newItem 对象插入到左子树中：
    - 如果 LeftTree 属性为 null，则对其进行初始化并将 newItem 对象传递给构造函数。
    - 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - 如果 newItem 对象的值大于或等于 NodeData 属性的值，则执行以下操作将 newItem 对象插入到右子树中：
    - 如果 RightTree 属性为 null，则对其进行初始化并将 newItem 对象的值传递给构造函数。
    - 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
- 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不接受任何参数且不返回值。
- 在 WalkTree 方法中，添加代码以按顺序访问树中的每个节点并显示每个节点持有的值，执行以下任务：
  - 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。
- 在 WalkTree 方法之后，添加 Remove 方法以从树中删除值，如以下代码示例所示。您无需完全了解此方法的工作原理，因此可以手动键入此代码或使用 Mod01Remove 代码片段。

```csharp
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }
}
// Check if the item could be in the left tree.
if (this.NodeData.CompareTo(itemToRemove) > 0
&& this.LeftTree != null)
{
    // Check the left tree.
    // Check 2 levels down the tree - cannot remove
    // 'this', only the LeftTree or RightTree properties.
    if (this.LeftTree.NodeData.CompareTo(itemToRemove) == 0)
    {
        // The LeftTree property has no children - set the
        // LeftTree property to null.
        if ((this.LeftTree.LeftTree == null
        && this.LeftTree.RightTree == null))
        {
            this.LeftTree = null;
        }
        else // Remove LeftTree.
        {
            RemoveNodeWithChildren(this.LeftTree);
        }
    }
    else
    {
        // Keep looking - call the Remove method recursively.
        this.LeftTree.Remove(itemToRemove);
    }
}
// Check if the item could be in the right tree.
if (this.NodeData.CompareTo(itemToRemove) < 0
&& this.RightTree != null)
{
    // Check the right tree.
    // Check 2 levels down the tree - cannot remove
    // 'this', only the LeftTree or RightTree properties.
    if (this.RightTree.NodeData.CompareTo(itemToRemove) == 0)
    {
        // The RightTree property has no children - set the
        // RightTree property to null.
        if ((this.RightTree.LeftTree == null
        && this.RightTree.RightTree == null))
        {
            this.RightTree = null;
        }
        else // Remove the RightTree.
        {
            RemoveNodeWithChildren(this.RightTree);
        }
    }
    else
    {
        // Keep looking - call the Remove method recursively.
        this.RightTree.Remove(itemToRemove);
    }
}
// This will only apply at the root node.
if (this.NodeData.CompareTo(itemToRemove) == 0)
{
    // No children - do nothing, a tree must have at least
    // one node.
    if (this.LeftTree == null && this.RightTree == null)
    {
        return;
    }
    else // The root node has children.
    {
        RemoveNodeWithChildren(this);
    }
}
```

- 在 **Remove** 方法之后，添加 **RemoveNodeWithChildren** 方法以从树中删除包含子节点的节点，如以下代码示例所示。此方法由 **Remove** 方法调用。同样，您无需了解此代码的工作原理，因此可以手动键入此代码或使用 Mod12.RemoveNodeWithChildren 代码片段。

```csharp
private void RemoveNodeWithChildren(Tree<TItem> node)
{
// Check whether the node has children.
if (node.LeftTree == null && node.RightTree == null)
throw new ArgumentException("Node has no children");
}
// The tree node has only one child - replace the
// tree node with its child node.
if (node.LeftTree == null ^ node.RightTree == null)
{
if (node.LeftTree == null)
{
node.copyNodeToThis(node.RightTree);
}
else
```





```
{
    node.CopyNodeToThis(node.LeftTree);
}
else
// The tree node has two children - replace the tree node's value
// with its "in order successor" node value and then remove the
// in order successor node.
{
    // Find the in order successor - the leftmost descendant of
    // its RightTree node.
    Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);

    // Copy the node value from the in order successor.
    node.NodeData = successor.NodeData;

    // Remove the in order successor node.
    if (node.RightTree.RightTree == null &&
        node.RightTree.LeftTree == null)
    {
        node.RightTree = null; // The successor node had no
                               // children.
    }
    else
    {
        node.RightTree.Remove(successor.NodeData);
    }
}
```

- 11. 在 RemoveNodeWithChildren 方法之后，添加 CopyNodeToThis 方法，如以下代码示例所示。RemoveNodeWithChildren 方法会调用此方法，将另一个节点的属性值复制到当前节点。你可以手动键入此代码，或使用 Mod12CopyNodeToThis 代码片段。

```csharp
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

- 12. 在 CopyNodeToThis 方法之后，添加 GetLeftMostDescendant 方法，如以下代码示例所示。RemoveNodeWithChildren 方法也会调用此方法，以检索树节点的最左侧后代节点。你可以手动键入此代码，或使用 Mod12GetLeftMostDescendant 代码片段。

```csharp
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

- 13. 生成解决方案并更正任何错误。

## 练习 3：为 BinaryTree 项目实现测试框架

在本练习中，你将修改测试框架以使用 BinaryTree 项目。

本练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 导入 TestHarness 项目。
- 3. 完成测试框架。
- 4. 测试 BinaryTree 项目。

### 任务 1：打开 GenericTypes 解决方案

> **注意：** 仅在你无法完成练习 2 时才执行此任务。如果你已成功定义 **IBinaryTree** 接口并构建了 **Tree** 类，请直接跳转至 **任务 3：完成测试框架。**

- 在 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹中打开 GenericTypes 解决方案。

### 任务 2：导入 TestHarness 项目

> **注意：** 仅在你已成功完成练习 2 时才执行此任务。

- 1. 将 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹中的 TestHarness 项目导入 GenericTypes 解决方案。
- 2. 在 TestHarness 项目中，更新对 BinaryTree 项目的引用。
- 3. 将 TestHarness 项目设置为启动项目。

### 任务 3：完成测试框架

- 1. 打开 Program.cs 文件。
- 2. 在 Main 方法中，添加代码以实例化名为 tree 的新 BinaryTree 对象，并使用 int 作为类型参数。将值 5 传递给构造函数。此代码会创建一个新的整数二叉树，并添加一个包含值 5 的初始节点。
- 3. 向 Main 方法添加代码，按以下顺序将以下值添加到树中：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
- 4. 向 Main 方法添加代码，以执行以下操作：
  - a. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
  - b. 向控制台打印消息 "Add 15"，然后将值 15 添加到树中。
  - c. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
  - d. 向控制台打印消息 "Remove 5"，然后从树中移除值 5。
  - e. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
  - f. 在方法末尾暂停，直到按下 ENTER 键。
- 5. 生成解决方案并更正任何错误。

### 任务 4：测试 BinaryTree 项目

- 1. 运行应用程序。
- 2. 验证控制台窗口中的输出是否类似于以下代码示例。请注意，二叉树中的数据已排序，并按升序显示。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 3. 按 ENTER 键关闭控制台窗口，然后返回 Visual Studio。

## 练习 4：实现泛型方法

在本练习中，你将定义一个名为 BuildTree 的泛型方法，用于创建泛型二叉树的实例。该方法将接受一个由类型参数指定的类型的 params 数组，并使用此数组中的数据构造二叉树。二叉树将从该方法返回。

本练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 创建 BuildTree 方法。
- 3. 修改测试框架以使用 BuildTree 方法。

### 任务 1：打开 GenericTypes 解决方案

- 在 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹中打开 GenericTypes 解决方案。

**注意：** Ex4 文件夹中的 GenericTypes 解决方案在功能上与你在练习 3 中完成的代码相同。但是，它包含更新的任务列表和一个新的测试项目，以便你完成本练习。

### 任务 2：创建 BuildTree 方法

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 添加 BuildTree 泛型方法”任务，然后双击此任务。此任务位于 Tree 类的末尾。
- 3. 删除“TODO - 添加 BuildTree 泛型方法”注释，然后向 Tree 类添加一个名为 BuildTree 的公共静态泛型方法。该方法的类型参数应称为 TItem，且该方法应返回一个泛型 Tree<TItem> 对象。TItem 类型参数必须表示实现泛型 IComparable 接口的类型。该方法应接受两个参数：一个名为 nodeValue 的 TItem 对象和一个名为 values 的 TItem 对象的 params 数组。
- 4. 在 BuildTree 方法中，添加代码以构造一个新的 Tree 对象，该对象使用作为参数传入的数据，方法是执行以下操作：
  - a. 定义一个使用 TItem 类型参数的名为 tree 的新 Tree 对象，并使用 nodeValue 参数初始化该新 Tree 对象。
  - b. 遍历 values 数组，并将数组中的每个值添加到 tree 对象中。
  - c. 在方法末尾返回 tree 对象。

### 任务 3：修改测试框架以使用 BuildTree 方法

- 1. 在任务列表中，找到“TODO - 修改测试框架以使用 BuildTree 方法”任务，然后双击此任务。此任务位于 TestHarness 项目的 Program.cs 类文件的 Main 方法中。
- 2. 在 Main 方法中，删除实例化 tree 对象并将前五个值添加到树中的现有代码。用调用 BuildTree 方法的语句替换此代码，以基于整数类型创建名为 tree 的新 Tree 对象，并使用以下整数值：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5
- 3. 生成解决方案并更正任何错误。
- 4. 运行应用程序。
- 5. 验证控制台窗口中的输出是否类似于以下代码示例。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. 按 ENTER 键关闭控制台窗口。
- 7. 关闭 Visual Studio。

## 模块 13

### 实验说明：生成和枚举自定义集合类

内容：

- 练习 1：实现 IList<TItem> 接口 4
- 练习 2：通过编写代码实现枚举器 18
- 练习 3：使用迭代器实现枚举器 28





## 实验：构建和枚举自定义集合类

- 练习 1：实现 IList<TItem> 接口
- 练习 2：通过编写代码实现枚举器
- 练习 3：通过使用迭代器实现枚举器

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：90 分钟

### 目标

完成本实验后，你将能够：

- 在泛型集合类中实现 IList<T> 接口。
- 创建实现 IEnumerator<T> 接口的枚举器。
- 通过使用迭代器实现枚举器。

### 简介

在本实验中，你将在自定义集合类中实现 IList<T> 接口。随后，你将向该集合类添加枚举器。

### 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

### 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_246_0.png)

用于存储和显示排序数据的 Tree 类运行良好，但它目前不支持 .NET Framework 中集合类所期望的完整功能。Fabrikam, Inc. 构建的许多工程应用程序都需要此功能。你被要求扩展 BinaryTree 类并添加必要的功能。

### 练习 1：实现 IList<TItem> 接口

允许按索引访问对象的集合类应实现 IList<T> 接口。Tree 集合类已提供部分此类功能，但你必须实现此接口指定的其他方法。

在本练习中，你将在 BinaryTree 类中实现泛型 IList<T> 接口。你将向该类添加以下方法和属性：

- Add。此方法将向树中添加一个项。该项将根据其值插入到适当的位置。
- Clear。此方法将返回一个空的 BinaryTree 对象。
- Contains。此方法将返回一个布尔值，以指示二叉树是否包含指定的项。
- CopyTo。此方法将引发 NotSupportedException 异常。
- GetEnumerator。在本练习中，此方法将引发 NotImplementedException 异常，但将在练习 2 中实现。
- IndexOf。此方法将在二叉树中搜索指定的项并返回其索引，如果未找到该项，则返回 –1。
- Insert。此方法将引发 NotSupportedException 异常，因为它不适用于排序数据。
- Remove。此方法将从二叉树中删除指定的项。
- RemoveAt。此方法将从二叉树中删除指定索引处的项。
- Count。此方法将返回二叉树中的项数。
- IsReadOnly。此属性将始终返回值 false。
- Item。此属性将返回指定索引处的项。此属性的 set 访问器将引发 NotSupportedException 异常。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 修改 Tree 类以实现 IList<TItem> 接口。
- 3. 为 Tree 类中的项添加索引支持。
- 4. 实现 IList<T> 接口的方法和属性。
- 5. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio® 2010。
- 3. 在 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中打开 CustomCollections 解决方案。

### 任务 2：修改 Tree 类以实现 IList<TItem> 接口

- 1. 查看任务列表。
- 2. 在任务列表中，找到任务中的 TODO - 实现泛型 IList<TItem> 接口，然后双击此任务。此任务位于 Tree 类中。
- 3. 删除 TODO - 实现泛型 IList<TItem> 接口注释，然后修改类定义以实现泛型 IList 接口。将 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。
- 4. 添加实现 IList 接口的方法和属性存根。Visual Studio 为接口中定义的每个方法生成方法存根，并将其添加到类文件的末尾。你将在本练习的稍后部分为其中一些方法添加代码以完成它们。

### 任务 3：为 Tree 类中的项添加索引支持

- 1. 在任务列表中，找到 TODO - 添加成员以定义节点位置任务，然后双击此任务。
- 2. 删除 TODO - 添加成员以定义节点位置注释，然后添加代码以定义名为 position 的私有整数成员。
- 3. 在类构造函数中，添加代码以将 position 成员初始化为 -1。

注意：position 成员是树中项的索引。当你向树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 position 成员设置为 -1，你向树指示索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用你稍后将添加的 IndexTree 方法来重新生成索引。

- 4. 在 Add 方法的开头，添加代码以将 position 成员设置为 -1。
- 5. 在任务列表中，找到 TODO - 将 position 成员设置为 -1 任务，然后双击此任务。此任务位于 Remove 方法中。
- 6. 删除 TODO - 将 position 成员设置为 -1 注释，然后添加代码以将 position 成员设置为 -1。
- 7. 在任务列表中，找到 TODO - 添加方法以启用树索引任务，然后双击此任务。

此任务位于 Tree 类的末尾，在实用工具方法代码区域中。

- 8. 删除 TODO - 添加方法以启用树索引注释，然后添加一个名为 IndexTree 的方法。此方法应接受名为 index 的整数参数，并返回一个整数。向该方法添加代码以执行以下操作：

  - a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
  - b. 使用 index 参数的值更新本地 position 成员。
  - c. 递增 index 参数。
  - d. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
  - e. 在方法末尾，返回 index 参数的值。

- 9. 在 IndexTree 方法之后，添加一个名为 GetItemAtIndex 的私有方法。此方法应接受名为 index 的整数参数，并返回一个 Tree<TItem> 对象。在该方法中，添加代码以执行以下操作：

  - a. 如果 position 成员的值为 -1，则调用本地 IndexTree 方法。将 0 作为参数传递给 IndexTree 方法。
  - b. 如果 position 成员的值大于 index 变量的值，则调用 LeftTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。
  - c. 如果 position 成员的值小于 index 变量的值，则调用 RightTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。
  - d. 在方法末尾，返回对当前对象的引用。





- 10. 在 `GetItemAtIndex` 方法之后，添加一个名为 `GetCount` 的私有方法。此方法应接受一个名为 `accumulator` 的整数参数，并返回一个整数值。向方法中添加代码以执行以下操作：
  - a. 如果 `LeftTree` 属性不为空，则调用 `LeftTree` 属性的 `GetCount` 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 `GetCount` 方法。
  - b. 递增 accumulator 变量中的值。
  - c. 如果 `RightTree` 属性不为空，则调用 `RightTree` 属性的 `GetCount` 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 `GetCount` 方法。
  - d. 在方法结束处，返回 accumulator 变量的值。

## Task 4: 实现 `IList<T>` 接口方法和属性

- 1. 找到 `IndexOf` 方法。此方法接受一个名为 `item` 的 `TItem` 对象，并返回一个整数值。
  此方法应遍历树并返回一个值，该值指示 `TItem` 对象在树中的索引。该方法当前抛出 `NotImplementedException` 异常。

- 2. 将 `IndexOf` 方法中的代码替换为执行以下操作的代码：
  - a. 如果 `item` 参数为空，则返回值 -1。
  - b. 如果 `position` 成员的值为 -1，则调用 `IndexTree` 方法，并将值 0 作为参数传递给 `IndexTree` 方法。
  - c. 将 `item` 参数的值与本地 `NodeData` 属性值进行比较：
    - i. 如果 `item` 参数的值小于 `NodeData` 属性中的值，并且 `LeftTree` 参数为空，则返回 -1。否则，返回对 `LeftTree.IndexOf` 方法的递归调用结果，将 item 值传递给 `IndexOf` 方法。
    - ii. 如果 `item` 参数的值大于 `NodeData` 属性中的值，并且 `RightTree` 参数为空，则返回 -1。否则，返回对 RightTree.IndexOf 方法的递归调用结果，将 item 值传递给 IndexOf 方法。

  提示：使用 CompareTo 方法比较 item 参数中的值和 NodeData 属性中的值。

  - d. 在方法结束处，返回本地 position 成员的值。

- 3. 找到 this 索引器。

  this 索引器应返回 index 参数指定的索引处的 TItem 对象。目前，get 和 set 访问器均抛出 NotImplementedException 异常。

- 4. 将 get 访问器中的代码替换为执行以下操作的代码：

  - a. 如果 index 参数的值小于零，或大于 Count 属性的值，则带有以下参数抛出 ArgumentOutOfRangeException 异常：
    - i. 字符串值 "index"。
    - ii. index 参数值。
    - iii. 字符串值 "Indexer out of range"。

  - b. 在 get 访问器结束处，调用 GetItemAtIndex 方法。将 index 变量的值传递给 GetItemAtIndex 方法。返回通过调用 GetItemAtIndex 方法检索到的项的 NodeData 属性值。

- 5. 找到 Clear 方法。此方法不接受参数，也不返回值。

  此方法应清除树的内容并将其返回到默认状态。目前，该方法抛出 NotImplementedException 异常。

- 6. 将 Clear 方法中的代码替换为执行以下操作的代码：

  - a. 将 LeftTree 属性设置为空。
  - b. 将 RightTree 属性设置为空。
  - c. 将 NodeData 属性设置为 TItem 对象的默认值。

- 7. 找到 **Contains** 方法。此方法接受一个 `TItem` 参数 `item`，并返回一个布尔值。

  此方法应遍历树并返回一个布尔值，该值指示与 `item` 参数的值匹配的节点是否存在于树中。目前，该方法抛出 **NotImplementedException** 异常。

- 8. 将 **Contains** 方法中的代码替换为执行以下操作的代码：

  - a. 如果 **NodeData** 属性的值与 `item` 参数的值相同，则返回 **真**。
  - b. 如果 **NodeData** 属性的值大于 `item` 参数的值，并且 **LeftTree** 属性不为 **空**，则返回对 **LeftTree.Contains** 方法的递归调用结果，将 `item` 参数传递给 **Contains** 方法。
  - c. 如果 **NodeData** 属性的值小于 `item` 参数的值，并且 **RightTree** 属性不为空，则返回对 **RightTree.Contains** 方法的递归调用结果，将 `item` 参数传递给 **Contains** 方法。
  - d. 在方法结束处，返回 **假**。

- 9. 找到 **Count** 属性。

  此属性是只读的，并应返回一个表示树中项总数的整数。目前，**get** 访问器抛出 **NotImplementedException** 异常。

- 10. 将 **get** 访问器中的代码替换为代码以调用 **GetCount** 方法，通过向方法调用传递 `0`。返回 **GetCount** 方法计算的值。

- 11. 找到 **IsReadOnly** 属性。

  此属性应返回一个布尔值，该值指示树是否为只读。

- 12. 将 **get** 访问器中的代码替换为返回布尔值 **假** 的语句。

- 13. 找到 **ICollection<TItem>.Remove** 方法。此方法接受一个名为 `item` 的 `TItem` 参数，并返回一个布尔值。

  此方法应检查与 `item` 参数的值匹配的节点是否存在于树中，如果存在，则从树中移除该项。如果移除了某项，则方法应返回 true；否则，方法应返回 false。

> 注意：此版本的 Remove 方法使用接口名称进行了完全限定。这是为了将其与 Tree 类中其他位置定义的本地 Remove 方法区分开。

- 14. 在 ICollection<TItem>.Remove 方法中，将现有代码替换为执行以下操作的语句：
  - a. 如果树中包含与 item 参数中的值匹配的节点，则调用本地 Remove 方法，然后返回 true。
  - b. 在方法结束处，返回 false。

- 15. 生成解决方案并更正任何错误。

## Task 5: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件并检查 Main 方法。

BinaryTreeTestHarness 项目包含您将用于测试已完成 BinaryTree 类的代码。您将在后续练习中继续扩展 BinaryTree 类，因此 BinaryTree 类当前尚未完成。出于此原因，此练习不使用测试 harness 中的一些方法。

Main 方法包含对您即将检查的每个测试方法的方法调用。

- 2. 检查 TestIntegerTree 方法。

TestIntegerTree 方法测试 Remove 和 **Contains** 方法，以及 BinaryTree 类的索引器功能。首先，该方法调用 CreateATreeOfIntegers 方法来构建包含 10 个值的示例树。然后，该方法调用 WalkTree 方法，该方法按数字顺序将每个节点值打印到控制台。

> 注意：CreateATreeOfIntegers 方法创建一个包含值 10、5、11、5、-12、15、0、14、-8 和 10 的 Tree 对象，顺序为方法添加它们的顺序。

然后，该方法调用 Count 方法并将结果打印到控制台。该方法将树强制转换为 ICollection 对象，然后调用 Remove 方法从树中移除值 11。该方法再次将 Count 方法的结果打印到控制台，以证明已移除某项。

**注意：** BinaryTree 类包含两个 Remove 方法，在此情况下，测试方法应调用接口定义的 ICollection.Remove 方法。为使测试方法能够执行此操作，它必须将 Tree 对象强制转换为 ICollection 对象。

然后，该方法通过调用值为 11（刚刚移除）和 -12（已知存在于列表中）的 Contains 方法来测试 Contains 方法。

最后，该方法通过先检索树中值 5 的索引并将索引打印到控制台，然后使用相同的索引从树中的该位置检索值 5 来测试树索引器。

- 3. 检查 TestDeleteRootNodeInteger 方法。

TestDeleteRootNodeInteger 方法测试 Remove 方法在尝试移除树根节点时的功能。当从树中移除根节点时，下一个可用节点应被复制到其位置，以使树能够继续正常工作。

在此测试中，根节点的值为 10。存在第二个值为 10 的节点，因此必须调用 Remove 方法两次以移除两个值 10。

该方法首先调用 CreateATreeOfIntegers 方法来构建示例树，然后通过调用 WalkTree 方法将树打印到控制台。然后，该方法将 Tree 对象强制转换为 ICollection 对象，并调用 Remove 方法两次以移除两个值 10。最后，该方法再次调用 WalkTree 方法以验证树是否仍能正确运行。

- 4. 检查 TestStringTree 方法。

此方法使用与 TestIntegerTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能。此方法使用包含字符串值 "k203"、"h624"、"p936"、"h624"、"a279"、"z837"、"e762"、"+483"、"d776" 和 "k203" 的 BinaryTree 对象。在此测试中，Remove 方法通过使用 "p936" 字符串值进行测试，索引器通过使用 "h624" 字符串值进行测试。

- 5. 检查 TestDeleteRootNodeString 方法。





此方法使用与 TestDeleteRootNodeInteger 方法相似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，"k203" 字符串值被移除两次以测试根节点移除。

- 6. 检查 TestDeleteRootNodeInteger 方法。

此方法使用与 TestIntegerTree 和 TestStringTree 方法相似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 类。

> 注意：TestResult 类实现 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值编制索引。

在此示例中，Remove 方法使用 Deflection 值为 226 的 TestResult 对象进行测试。索引器使用 Deflection 值为 114 的 TestResult 对象进行测试。

- 7. 检查 TestDeleteRootNodeTestResult 方法。

此方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法相似的逻辑来测试 Remove 方法功能，使用与 TestTestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被移除两次以测试根节点移除。

- 8. 运行 BinaryTreeTestHarness 应用程序。

- 9. 验证控制台窗口中的输出与以下代码示例类似。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
```

```
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

请注意：

- a. 控制台显示 TestIntegerTree 方法的输出。
- b. 树由 WalkTree 方法按数字顺序显示。
- c. 最初，列表包含 10 项，然后在调用 Remove 方法后，树包含九项。
- d. Remove 方法移除值 11，因此 Contains 方法的结果为 false。另请注意，Contains 方法验证值 -12 是否存在。
- e. IndexOf 方法报告值 5 在列表中位于位置 3。通过检索位置 3 的值来验证这一点，该值显示为 5。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例类似。

```
TestDeleteRootNodeInteger()
Before
-12
-8
8
0
5
5
10
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

请注意，树在第一个列表中显示两个值为 10 的实例。然后，在移除这些值后，列表不再包含它们。另请注意，在移除根节点值后，树保留剩余值并继续按预期运行。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此测试与您在步骤 9 中执行的测试相同，但它使用字符串数据执行。列表中的项按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
r483
z857
Remove k203 twice
After
a279
d776
e762
h624
h624
h624
p936
r483
z837
```

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项按 Deflection 属性的值以数字顺序显示。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 142, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

BinaryTree 类必须支持 C# foreach 语句，以便遍历 BinaryTree 对象的内容。您将在 BinaryTree 类中实现 IEnumerable<T> 接口的 GetEnumerator 方法，以返回 foreach 语句可使用的枚举器。

您将实现 Dispose、MoveNext 和 Reset 方法以及 Current 属性。然后，您将修改 BinaryTree 类中 GetEnumerator 方法的泛型版本，以返回此枚举器的实例，并使用 foreach 循环测试枚举器。

此练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 创建 TreeEnumerator 类。
- 3. 添加类级变量和构造函数。
- 4. 添加用于填充队列的方法。
- 5. 实现 IEnumerable<T> 和 IEnumerator 方法。
- 6. 实现 IDisposable 接口。
- 7. 修改 Tree 类以返回 TreeEnumerator 对象。
- 8. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

> 注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试程序，以使您能够完成此练习。

### 任务 2：创建 TreeEnumerator 类

- 在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应采用类型参数 TItem，其中 TItem 类型实现 IComparable 接口。





## 任务 3：添加类级变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：

  - a. 一个名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。

    此成员将存储在构造类时传递给该类的内部 Tree 对象数据，并将用于用数据填充内部队列。还将存储该数据以便内部队列可以重置。

  - b. 一个名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。

    此成员将存储从队列中移除的最后一个项目。

  - c. 一个名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

    此成员保存枚举器将遍历的项目的内部队列。你将使用 Tree 对象中的项目填充此队列。

- 2. 添加一个构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。

## 任务 4：添加用于填充队列的方法

- 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向该方法添加代码以执行以下操作：

  - a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.LeftTree 属性作为参数传递给该方法。

  - b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列中。

  - c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

    此代码遍历树，并按顺序将找到的每个项目填充到队列中。

## 任务 5：实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 IEnumerator，指向“实现接口”，然后单击“显式实现接口”。

  Visual Studio 将为 IEnumerator<T>、IEnumerator 和 IDisposable 接口公开的方法和属性生成存根。

- 2. 找到 Current 属性。

  此属性应返回从队列中移除的最后一个 TItem 对象。

- 3. 在 Current 属性的 get 访问器中，用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 成员为 null，则引发消息为“Use MoveNext before calling Current”的新 InvalidOperationException 异常。

  - b. 返回 currentItem 成员的值。

- 4. 找到 MoveNext 方法。该方法不接受参数并返回布尔值。

  MoveNext 方法应确保内部队列已初始化，从内部队列中检索下一个项目，然后将其存储在 currentItem 属性中。如果操作成功，该方法返回 true，否则返回 false。

- 5. 在 MoveNext 方法中，用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 对象为 null，则创建一个新的队列对象，然后调用 Populate 方法，将新的队列对象和 currentData 成员作为参数传递给该方法调用。

  - b. 如果 enumData 对象包含任何值，则检索队列中的第一个项目，将其存储在 currentItem 成员中，然后返回布尔值 true。

  - c. 在方法末尾，返回布尔值 false。

- 6. 找到 Reset 方法。该方法不接受参数，也不返回值。

  此方法应将枚举器重置为其初始状态。你可以通过使用 Tree 对象中的数据重新填充内部队列来实现此目的。

- 7. 在 Reset 方法中，用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

- 8. 生成解决方案并更正任何错误。

## 任务 6：实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数且不返回值。

  该方法应处置该类，释放任何如果不显式处置可能无法被回收的资源，例如文件流和数据库连接。

  注意：Queue 对象不实现 IDisposable 接口，因此你将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，用清除 enumQueue 队列对象的代码替换现有代码。

  提示：使用 Queue 类的 Clear 方法来清空 Queue 对象。

- 3. 生成解决方案并更正任何错误。

## 任务 7：修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

  此任务位于 Tree 类中。

- 2. 删除注释。在 GetEnumerator 方法中，用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 Item 类型指定为类型参数，并将当前对象作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

- 3. 生成解决方案并更正任何错误。

## 任务 8：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

  BinaryTreeTestHarness 项目的此版本包含与练习 1 中相同的代码并执行相同的测试。但是，它已更新以测试你刚刚添加的枚举器功能。

- 2. 检查 TestIteratorsIntegers 方法。

  此方法使用与练习 1 中相同的整数树来测试你刚刚实现的迭代器功能。该方法通过调用 CreateATreeOfIntegers 方法构建树，然后使用 foreach 语句遍历列表并将每个值打印到控制台。然后，该方法尝试按逆序遍历树，并将每个项目打印到控制台。

  > 注意：你将在下一个练习中添加启用树逆序遍历的功能。预计尝试逆转树时会引发 NotImplementedException 异常。TestIteratorsIntegers 方法将在发生此情况时捕获此异常，并向控制台打印一条消息。

- 3. 检查 TestIteratorsStrings 方法。

  此方法使用与 TestIteratorsIntegers 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能，但它使用与你在练习 1 中使用的相同的基于字符串的树。该方法使用 CreateATreeOfStrings 方法构建树，遍历树，然后将所有项目打印到控制台。此方法还尝试按逆序显示树中的数据，并将遇到 NotImplementedException 异常（你将在下一个练习中实现此功能）。

- 4. 检查 TestIteratorsTestResults 方法。

  此方法使用与 TestIteratorsIntegers 和 TestIteratorsStrings 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能。它通过调用 CreateATreeOfTestResults 方法（如练习 1 中所示）使用基于 TestResult 的树。

- 5. 运行 BinaryTreeTestHarness 应用程序。

- 6. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

  此输出与练习 1 中的 TestIntegerTree 方法输出匹配，并确认你通过添加迭代器功能而没有损害现有功能。

- 7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
```





```
After
-12
-8
0
5
5
11
14
15
```

此输出与练习1中TestDeleteRootNodeInteger方法的输出匹配，并再次确认现有功能按预期工作。

- 8. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，列表中的项目按数字顺序显示，并且请注意，Reverse 方法显示一条消息，指示 Reverse 功能尚未实现。

- 9. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
hf24
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习1中TestStringTree方法的输出匹配。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()

Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
p936
r483
z837

Remove k203 twice

After
a279
d776
e762
h624
h624
h624
p936
r483
z837
```

此输出与练习1中TestDeleteRootNodeString方法的输出匹配。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
hf24
k203
k203
p936
r483
z837

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第8步执行的测试相同。它使用字符串数据来验证迭代器功能，并且所有项目均按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Count: 10
Remove(def266)

Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习1中TestTestResultTree方法的输出匹配。

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习1中TestDeleteRootNodeTestResults方法的输出匹配。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsTestResults()
In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第8步和第11步执行的测试相同。它使用TestResult对象数据来验证迭代器功能，并且所有项目均按Deflection属性的值的数字顺序显示。

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 3：使用迭代器实现枚举器

现有的枚举器使应用程序能够按升序遍历 BinaryTree 对象的内容。但是，某些应用程序需要能够按降序遍历 BinaryTree 对象。您已被要求向 BinaryTree 类添加第二个枚举器，以帮助执行此任务。

您将添加一个枚举器，使程序能够按逆序遍历 BinaryTree 对象。您将使用迭代器实现此枚举器。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 添加一个枚举器，以返回按逆序遍历数据的枚举器。
- 3. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex3\Starter 文件夹中打开 CustomCollections 解决方案。

注意：Ex3 文件夹中的 CustomCollections 解决方案在功能上与您在练习 2 中完成的代码相同。但是，它包含更新的任务列表和更新的测试 harness，以使您能够完成此练习。

### 任务 2：添加一个枚举器，以返回按逆序遍历数据的枚举器

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 添加一个方法以按逆序返回列表”任务，然后双击此任务。此任务位于 Tree 类的末尾。
- 3. 删除任务注释，然后添加一个名为 Reverse 的新公共方法。该方法不应接受任何参数，并应返回基于 TItem 类型参数的 IEnumerable 集合。
- 4. 向该方法添加代码以执行以下操作：
  - a. 如果 RightTree 属性不为 null，则通过调用 RightTree 属性的 Reverse 方法返回的项目进行迭代，然后 yield 找到的每个项目。

Hint: yield 语句用于在迭代器块中向枚举器对象返回值，或指示迭代结束。

  - b. Yield 当前项目的 NodeData 属性中的值。
  - c. 如果 LeftTree 属性不为 null，则通过调用 LeftTree 属性的 Reverse 方法返回的项目进行迭代，然后 yield 找到的每个项目。
- 5. 生成解决方案并更正任何错误。

### 任务 3：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。
- BinaryTreeTestHarness 项目的此版本包含与练习 2 中相同的代码并执行相同的测试。既然您已在 BinaryTree 对象中实现了 Reverse 方法，测试应用程序应该不



在 TestIteratorsIntegers、TestIteratorsStrings 和 TestIteratorsTestResults 方法中遇到 NotImplementedException 异常。

2. 运行 BinaryTreeTestHarness 应用程序。

3. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 和 2 中的 TestIntegerTree 方法输出匹配，并确认通过添加反向迭代器功能，您并未影响现有功能。

4. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeInteger 方法输出匹配，并再次确认现有功能按预期工作。

5. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
0
-8
-12
```

此输出与练习 2 中的 TestIteratorsIntegers 方法类似，但现在已实现 Reverse 方法，因此树也按降序数值显示。

6. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 和 2 中的 TestStringTree 方法输出匹配。

7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeString 方法输出匹配。

8. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()
In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
In descending order
z837
r483
p936
k203
k203
h624
h624
e762
d776
a279
```

此测试使用字符串数据来验证迭代器功能，所有项目均按字母顺序显示，然后按逆字母顺序显示。

9. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中的 TestTestResultTree 方法输出匹配。

10. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeTestResults 方法输出匹配。

11. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

此测试使用 TestResult 对象数据来验证迭代器功能。因此，所有项目均按 Deflection 属性的值的数值顺序显示，然后列表被反转以按 **Deflection** 属性的值的降序数值显示数据。

12. 按两次 ENTER 以返回到 Visual Studio。

## 模块 14

## 实验说明：使用 LINQ 查询数据

内容：

- 练习 1：使用 LINQ 查询运算符 5
- 练习 2：构建动态 LINQ 查询 12

## 实验：使用 LINQ 查询数据

- 练习 1：使用 LINQ 查询运算符
- 练习 2：构建动态 LINQ 查询

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，您将能够：

- 使用 LINQ 查询运算符从可枚举集合中检索数据。
- 使用表达式树和 LINQ 扩展方法构建动态 LINQ 查询。

### 简介

在本实验中，您将使用 LINQ 查询运算符从集合中检索数据。然后，您将探讨如何动态构建 LINQ 查询并对其进行优化以获得更好的性能。





## 实验室设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名: Student
- 密码: Pa$$w0rd

## 实验场景

![](img/58e665958d3e4db56638a29e85f2aad9_282_0.png)

Fabrikam, Inc. 生产一系列高度灵敏的测量设备，可以反复测量对象并捕获数据。

Fabrikam, Inc. 拥有大量用于分析数据的分析应用程序。这些数据存储在各种测量设备生成的文件中。但是，许多应用程序中的逻辑都很复杂，应用程序本身也难以使用。您被要求构建一个更易于使用的应用程序来分析一组特定数据的结果：梁应力测试的结果。

此数据包含以下字段：

- 测试日期。
- 记录测试时的温度。
- 施加到梁上的应力。
- 此应力导致的梁的挠度。

此应用程序必须使用户能够根据其指定的条件筛选要查看的数据。

## 练习 1：使用 LINQ 查询运算符

在本练习中，您将编写一个使用 LINQ 查询运算符来检索和显示数据的程序。数据以二进制文件的形式提供。应用程序将把这些数据读入 BinaryTree 对象，并显示一个 WPF 窗口，使用户能够指定查看数据的条件。然后，窗口将按日期顺序从 BinaryTree 对象中获取并显示所有匹配的数据。

本练习的主要任务如下：

- 1. 打开入门解决方案。
- 2. 声明变量以指定应力数据文件名和 Tree 对象。
- 3. 添加读取测试数据的方法。
- 4. 使用 BackgroundWorker 对象读取测试数据。
- 5. 定义 LINQ 查询。
- 6. 执行查询。
- 7. 使用 BackgroundWorker 对象运行查询。
- 8. 显示结果。
- 9. 测试解决方案。

### 任务 1：打开入门解决方案

- 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 打开 Visual Studio 2010。
- 从 E:\Labfiles\Lab 14\Snippets 文件夹导入代码片段。
- 打开 E:\Labfiles\Lab 14\Ex1\Starter 文件夹中的 StressDataAnalyzer 解决方案。
- 检查 StressDataAnalyzer 应用程序的用户界面 (UI)。请注意应用程序的以下功能：

- 应力测试数据由应力测试设备生成。数据存储在二进制数据文件中，当应用程序开始运行时，此应用程序会从此文件读取数据。应用程序使用 Tree 对象将数据保存在内存中。
- UI 包含两个主要区域。上部区域使用户能够指定匹配应力数据的条件。下部区域显示数据。

- 应力测试数据条件如下：
  - 执行测试的日期。
  - 执行测试时的温度。
  - 测试期间施加的应力。
  - 施加应力后产生的挠度。

每个条件都使用滑块控件指定为一个范围。

- 在选择要匹配的条件后，用户单击 **显示** 以生成一个 LINQ 查询，该查询从内存中的 **Tree** 对象获取匹配的数据并显示结果。

### 任务 2：声明变量以指定应力数据文件名和 Tree 对象

- 查看任务列表。
- 在任务列表中，找到 "TODO - Declare filename and tree variables" 任务，然后双击该任务。此任务位于 DataAnalyzer.xaml.cs 类中。
- 删除 "TODO - Declare filename and tree variables" 注释，然后添加代码以声明以下变量：
  - a. 一个名为 stressDataFilename 的私有常量 **string** 对象。使用字符串 "E:\\Labs\\Lab 14\\StressData.dat" 初始化该对象。这是保存应力数据的数据文件的名称。
  - b. 一个基于 **TestResult** 类型的名为 stressData 的私有 **Tree** 对象。此 **Tree** 对象将保存从应力数据文件读取的数据。将此对象初始化为 null。

**TestResult** 类型是一个结构体，包含以下四个字段，分别对应每个应力测试记录的数据：

- **TestDate**。这是一个 **DateTime** 字段，包含执行应力测试的日期。
- **Temperature**。这是一个 **short** 字段，包含执行测试时的温度（以 Kelvin 为单位）。
- **AppliedStress**。这是另一个 **short** 字段，指定测试期间施加的应力（以千牛顿 kN 为单位）。

- **Deflection**。这是另一个 short 字段，指定施加应力时梁的挠度（以毫米 mm 为单位）。

TestResult 类型实现了 IComparable 接口。测试数据的比较基于 Deflection 字段的值。

### 任务 3：添加读取测试数据的方法

- 在任务列表中，找到 "TODO - Add a method to read the contents of the StressData file" 任务，然后双击该任务。

- 删除 "TODO - Add a method to read the contents of the StressData file" 注释，然后添加以下代码示例中名为 ReadTestData 的方法。此方法从文件读取应力数据并填充 Tree 对象。您无需完全理解此方法的工作原理，因此可以手动键入此代码，也可以使用 Mod14ReadTestData 代码片段。

```
private void ReadTestData()
{
    // Open a stream over the file that holds the test data.
    using (FileStream readStream =
        File.Open(stressDataFilename, FileMode.Open))
    {
        // The data is serialized as TestResult instances.
        // Use a BinaryFormatter object to read the stream and
        // deserialize the data.
        BinaryFormatter formatter = new BinaryFormatter();
        TestResult initialNode =
            (TestResult)formatter.Deserialize(readStream);

        // Create the binary tree and use the first item retrieved
        // as the root node. (Note: The tree will likely be
        // unbalanced, because it is probable that most nodes will
        // have a value that is greater than or equal to the value in
        // this root node - this is because of the way in which the
        // test results are generated and the fact that the TestResult
        // class uses the deflection as the discriminator when it
        // compares instances.).
        stressData = new Tree<TestResult>(initialNode);

        // Read the TestResult instances from the rest of the file
        // and add them into the binary tree.
    }
while (readStream.Position < readStream.Length)
{
    TestResult data =
        (TestResult)formatter.Deserialize(readStream);
    stressData.Insert(data);
}
```

### 任务 4：使用 BackgroundWorker 对象读取测试数据

- 在 Window_Loaded 方法中，添加代码以执行以下任务：
  - a. 创建名为 workerThread 的 BackgroundWorker 对象。
  - b. 配置 workerThread 对象；该对象不应报告进度或支持取消。

- 在 Window_Loaded 方法中，为 workerThread.DoWork 事件添加事件处理程序。引发事件时，事件处理程序应调用 ReadTestData 方法。

- 为 workerThread RunWorkerComplete 事件添加事件处理程序。引发事件时，事件处理程序应执行以下任务：
  - a. 启用 displayResults 按钮。
  - b. 在 WPF 窗口底部状态栏的 statusMessage StatusBarItem 中显示消息 'Ready'。

提示：设置状态栏项的 Content 属性以在该项中显示消息。

- 在 Window_Loaded 方法末尾，添加代码以执行以下任务：
  - a. 启动 workerThread BackgroundWorker 对象以异步运行。
  - b. 在 WPF 窗口底部状态栏的 statusMessage 项中显示消息 "Reading Test Data..."。





## 任务 5：定义 LINQ 查询

- 1. 在任务列表中，找到“TODO - 定义 LINQ 查询”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

- 2. 使用定义名为 query 的 IEnumerable<TestResult> 对象的代码替换方法中的现有代码。使用符合以下条件的 LINQ 查询初始化 query 变量，该查询检索 stressData 树中所有 TestResult 对象。查询应按 TestDate 属性对返回的值进行排序。查询应使用以下条件评估每个对象。
  - a. TestDate 属性的值大于或等于 dateStart 参数的值。
  - b. TestDate 属性的值小于或等于 dateEnd 参数的值。
  - c. Temperature 属性的值大于或等于 temperatureStart 参数的值。
  - d. Temperature 属性的值小于或等于 temperatureEnd 参数的值。
  - e. AppliedStress 属性的值大于或等于 appliedStressStart 参数的值。
  - f. AppliedStress 属性的值小于或等于 appliedStressEnd 参数的值。
  - g. Deflection 属性的值大于或等于 deflectionStart 参数的值。
  - h. Deflection 属性的值小于或等于 deflectionEnd 参数的值。

- 3. 在方法末尾，返回 query 对象。

- 4. 生成解决方案并更正任何错误。

## 任务 6：执行查询

- 1. 在任务列表中，找到“TODO - 执行 LINQ 查询”任务，然后双击该任务。此任务位于 FormatResults 方法中。该方法将 TestResult 对象的可枚举集合作为参数，并生成包含格式化的 TestResult 对象列表的字符串。该参数是 CreateQuery 方法返回的项。遍历此列表将运行 LINQ 查询。

- 2. 删除“TODO - 执行 LINQ 查询”注释，然后向 FormatResults 方法添加代码以执行以下任务：

  - 对查询返回的每个项，格式化并将每个项的详细信息追加到 builder StringBuilder 对象。每个项应按双制表符分隔格式显示以下属性：
    - i. TestDate
    - ii. Temperature
    - iii. AppliedStress
    - iv. Deflection

- 3. 生成解决方案并更正任何错误。

## 任务 7：使用 BackgroundWorker 对象运行查询

- 1. 在任务列表中，找到“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”任务，然后双击该任务。此任务位于 DisplayResults_Click 方法中。该方法调用 CreateQuery 方法以生成与用户指定的条件匹配的 LINQ 查询，然后使用名为 workerThread 的 BackgroundWorker 对象运行查询以生成和格式化结果。

- 2. 删除“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”注释，然后为 workerThread.DoWork 事件定义事件处理程序。向事件处理程序添加代码以调用 FormatResults 方法，将 query 对象作为参数传递给该方法。将该方法返回的值存储在 DoWork 事件处理程序的 Result 参数中。

- 3. 生成解决方案并更正任何错误。

## 任务 8：显示结果

- 1. 在 DoWork 事件的事件处理程序下方，为 workerThread.RunWorkerComplete 事件添加事件处理程序。向事件处理程序添加代码以执行以下任务：
  - a. 使用 RunWorkerComplete 事件处理程序的 Result 参数的值更新 results.Text 属性。
  - b. 启用 displayResults 按钮。
  - c. 将 statusMessage 状态栏项更新为“就绪”。

- 2. 生成解决方案并更正任何错误。

## 任务 9：测试解决方案

- 1. 运行应用程序。

- 2. 单击 Display，并记录 Display 按钮旁边显示的 Time (ms) 值。

- 3. 再单击两次 Display。这些操作的时间可能低于初始查询所花费的时间，因为各种内部数据结构已初始化。记录这些时间。

**注意：** 显示的时间是使用 LINQ 查询获取数据所需的时间，而不是格式化和显示此数据所花费的时间。这就是为什么在检索数据后，“获取结果”消息会出现几秒钟的原因。

- 4. 查询完成后，检查窗口下方框中的内容。搜索应返回 40,641 个值。

- 5. 使用 DatePicker 和滑块控件将搜索条件修改为以下表中的值，然后再次单击 Display。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 6. 查询完成后，检查窗口下方框中的内容。搜索应返回 1,676 个值。记录完成搜索所花费的时间——该时间应低于您在第 3 步中记录的时间。保留这些值以便在练习 2 中进行比较。

- 7. 关闭 Stress Data Analyzer 窗口，然后返回到 Visual Studio。

目前，对数据的任何搜索都使用所有四个条件——日期、温度、应用应力和挠度——无论 UI 中指定的值如何。如果用户未更改任何条件的默认值，则应用程序生成的 LINQ 查询仍然包含每个字段的条件。这效率较低。但是，您可以构建动态 LINQ 查询，以便仅根据运行时指定的条件生成自定义查询。您将在下一个练习中实现此功能。

## 练习 2：构建动态 LINQ 查询

在本练习中，您将扩展 WPF 应用程序，以使用户能够指定排序序列并限制检索的行数。您将修改应用程序以构建与用户规范匹配的动态 LINQ 查询，运行它，并显示结果。

本练习的主要任务如下：

- 1. 打开 StressDataAnalyzer 解决方案。
- 2. 为查询条件动态构建 lambda 表达式。
- 3. 动态构建日期表达式树。
- 4. 动态构建数值表达式树。
- 5. 合并表达式树。
- 6. 为 OrderBy 语句构建 lambda 表达式。
- 7. 检查 CreateQuery 方法。
- 8. 测试解决方案。

## 任务 1：打开 StressDataAnalyzer 解决方案

- 1. 在 E:\Labfiles\Lab 14\Ex2\Starter 文件夹中打开 StressDataAnalyzer 解决方案。
- 2. 查看任务列表。
- 3. 检查 StressDataAnalyzer 应用程序的修改后的 UI。请注意应用程序的以下功能：

  - UI 是练习 1 中使用的 UI 的扩展版本。用户可以通过使用复选框指定要应用的条件。未选中的任何条件都不会包含在 LINQ 查询中。
  - 用户可以通过选择窗口“排序方式”部分中的相应单选按钮来更改数据显示的顺序。
  - 用户可以通过选择“限制”复选框并使用滑块控件指定项数来限制查询返回的项数。

## 任务 2：为查询条件动态构建 lambda 表达式

- 1. 在任务列表中，找到“TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法”任务，然后双击该任务。此任务位于 BuildLambdaExpressionForQueryCriteria 方法中。

BuildLambdaExpressionForQueryCriteria 方法从作为参数传递的值动态构造 lambda 表达式。共有 12 个参数，分为四组。dateRangeSpecified 参数是一个布尔值，指示用户是否在窗口中选择了日期条件，startDate 和 endDate 参数包含用户指定的开始日期和结束日期值。如果 dateRangeSpecified 参数为 false，则日期不会包含在匹配应力数据的条件中。其余参数也适用相同的逻辑。

BuildLambdaExpressionForQueryCriteria 方法返回的值是一个 Expression 对象。Expression 类型将强类型 lambda 表达式表示为表达式树形式的数据结构。类型参数是一个委托，指示 lambda 表达式的形式。在 BuildLambdaExpressionForQueryCriteria 方法中，lambda 表达式采用 TestResult 对象并返回一个布尔值，该值指示是否应将此对象包含在运行 lambda 表达式生成的结果中。

此方法中的现有代码创建对名为 lambda 的 Expression 对象的引用。您将添加代码，使用表示与 12 个参数指定的查询条件匹配的 lambda 表达式的表达式树来填充此对象。如果用户未指定任何查询条件，则此方法返回 null 值。





注意：Expression 类位于 System.Linq.Expressions 命名空间中。应用程序为该命名空间创建了一个名为 Expressions 的别名。在 WPF 应用程序中，如果不加限定命名空间，则无法引用 Expression 类，因为 WPF 程序集中也包含一个名为 Expression 的类。

- 2. 删除 TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法注释，然后添加代码以执行以下任务：

  - a. 为 TestResult 类型创建名为 testResultType 的 Type 引用

  提示：以这种方式创建类型引用可使您反复引用对象类型，而无需反复调用 typeof 方法。与检索对象引用相比，typeof 方法是一种代价相对较高的方法。

  - b. 使用 Expressions.Expression.Parameter 静态方法创建名为 itemBeingQueried 的 Expressions.ParameterExpression 对象。将 testResultType 类型引用指定为参数的类型，并使用字符串 "item" 作为参数的名称。

  提示：作为方法调用第二个参数传递的字符串定义了 lambda 表达式如何引用正在查询的对象。在此示例中，生成的表达式的一部分将类似于 "item.TestDate > startDate"。

- 3. 向方法中添加代码以创建以下 Expressions.BinaryExpression 对象；每个对象的初始值应为 null：

  - a. dateCondition

  - b. temperatureCondition

  - c. appliedStressCondition

  - d. deflectionCondition

  您将使用与传递到方法的参数匹配的查询条件填充这些表达式对象。然后，您将把这些表达式对象组合在一起，以形成完整的 lambda 表达式树。

- 4. 向方法中添加代码以调用 BuildDateExpressionBody 方法，并将结果存储在 dateCondition 对象中。将以下值作为参数传递给方法调用：

  - a. dateRangeSpecified

  - b. startDate

  - c. endDate

  - d. testResultType

  - e. itemBeingQueried

  注意：BuildDateExpressionBody 方法返回一个 BinaryExpression 对象，用于检查压力测试数据与 startDate 和 endDate 值。您将在以下任务中更新 BuildDateExpressionBody 方法。

- 5. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 temperatureCondition 对象中。将以下值作为参数传递给方法调用：

  - a. temperatureRangeSpecified

  - b. fromTemperature

  - c. toTemperature

  - d. testResultType

  - e. 包含值 "Temperature" 的字符串

  - f. itemBeingQueried

  注意：BuildNumericExpressionBody 方法也将返回一个 BinaryExpression 对象，该对象将构成动态 LINQ 查询的一部分。在此示例中，查询此部分检查的数据将包含数值数据，而不是 DateTime 值，并且正在检查的字段名为 Temperature。您将在实验的后面部分更新 BuildNumericExpressionBody 方法。

- 6. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 appliedStressCondition 对象中。将以下值作为参数传递给方法调用：

  - a. appliedStressRangeSpecified

  - b. fromStressRange

  - c. toStressRange

  - d. testResultType

  - e. 包含值 "AppliedStress" 的字符串

  - f. itemBeingQueried

- 7. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 deflectionCondition 对象中。将以下值作为参数传递给方法调用：

  - a. deflectionRangeSpecified

  - b. fromDeflection

  - c. toDeflection

  - d. testResultType

  - e. 包含值 "Deflection" 的字符串

  - f. itemBeingQueried

- 8. 向方法中添加代码以调用 BuildLambdaExpressionBody 方法，并将结果存储在名为 body 的新 Expressions.Expression 对象中。将 dateCondition、temperatureCondition、appliedStressCondition 和 deflectionCondition 对象作为参数传递给该方法。

  注意：BuildLambdaExpressionBody 方法接受四个表达式对象，每个对象都对 TestResult 对象中的单个属性进行求值，并将它们组合成一个完整的 lambda 表达式，以求值用户指定条件的所有属性。您将在实验的后面部分完成 BuildLambdaExpressionBody 方法。

- 9. 向方法中添加代码以调用 Expression.Lambda 泛型方法，并将响应存储在 lambda 对象中。Expression.Lambda 方法应从 body Expression 对象中的 lambda 表达式主体和 itemBeingQueried ParameterExpression 对象构造 lambda 表达式。将委托类型 Func<TestResult, bool> 指定为方法的类型参数。

  提示：静态 Expression.Lambda 方法构建一个表示已完成 lambda 表达式的表达式树，包括表达式正在查询的数据。

- 10. 生成项目并更正任何错误。

## 任务 3：动态构建日期表达式树

- 1. 在任务列表中，找到 TODO - 完成 BuildDateExpressionBody 方法任务，然后双击此任务。此任务位于 BuildDateExpressionBody 方法中。

  此方法中的现有代码定义了一个名为 dateCondition 的 BinaryExpression 对象。该对象将用于返回评估日期值的表达式树。然后，该方法检查 dateRangeSpecified 参数是否为 true。您将向此条件语句添加代码，以构建与以下代码示例中的条件等效的表达式树。

  ```
  item.TestDate >= startDate && item.TestDate <= endDate
  ```

  如果用户未指定任何日期条件，则此方法返回一个 null 表达式树。

- 2. 删除 TODO - 完成 BuildDateExpressionBody 方法注释，然后添加代码以创建名为 testDateProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成从 testResultType 类型参数中检索 TestDate 属性的代码。将字符串 "TestDate" 作为参数传递给 GetProperty 方法。

- 3. 向方法中添加代码以创建名为 testDateMember 的 MemberExpression 对象。通过调用 Expression.MakeMemberAccess 方法并将 itemBeingQueried 参数和 testDateProperty 值作为参数传递给该方法，用返回的值填充该对象。

  > 注意：MemberExpression 对象是表示访问正在查询的对象的属性的表达式。在此示例中，该对象表示 item.TestDate 属性。

- 4. 添加代码以创建名为 lowerDate 的 Expressions.ConstantExpression 对象，并通过调用 Expressions.Expression.Constant 方法将结果填充到该对象中。将 startDate 参数作为参数传递给方法调用。

  > 注意：ConstantExpression 对象是表示求出常量值结果的表达式。在此示例中，该对象表示 startDate 变量中的值。

- 5. 添加代码以创建名为 lowerDateCondition 的 Expressions.BinaryExpression 对象，并通过调用 Expressions.Expression.GreaterThanOrEqual 方法将结果填充到该对象中。将 testDateMember 和 lowerDate 对象作为参数传递给方法调用。

  > 注意：GreaterThanOrEqual 方法生成一个二元表达式，该表达式将 testDateMember 对象（表示表达式的“this.startDate”部分）和 lowerDate 对象（表示表达式的“startDate”部分）组合起来，以生成表达式“this.startDate >= startDate”的树。

- 6. 使用在步骤 4 和 5 中看到的相同原理，添加代码以执行以下任务：

  - a. 通过将 endDate 参数作为参数传递给方法调用，创建名为 upperDate 的 ConstantExpression 对象。

  - b. 通过调用 Expression.LessThanOrEqual 方法，创建名为 upperDateCondition 的 BinaryExpression 对象。将 testDateMember 和 upperDate 对象作为参数传递给方法调用。

  > 注意：此代码应构建日期求值表达式的第二部分，该部分表示“endDate <= testDateMember”。

- 7. 添加代码以将 lowerDate 和 upperDate Expression 对象中的表达式组合成一个单个布尔表达式树，如果两个条件都为 true 则返回 true，否则返回 false；调用 Expressions.Expression.AndAlso 静态方法将表达式组合在一起，并将结果存储在 dateCondition 对象中。

  > 注意：Expressions.Expression.AndAlso 方法将您刚刚创建的两个离散表达式，“Item.TestDate >= startDate”和“Item.TestDate <= endDate”组合成一个 BinaryExpression 对象，该对象表示表达式“Item.TestDate >= startDate && Item.TestDate <= endDate”。

- 8. 生成项目并更正任何错误。





## Task 4: 动态构建数值表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildNumericExpressionBody 方法”任务，然后双击该任务。此任务位于 BuildNumericExpressionBody 方法中。

此方法中的现有代码定义了一个名为 booleanCondition 的 BinaryExpression 对象。该对象将用于返回基于 short 整数值评估条件的表达式树。你将向此条件语句添加代码，以构建与以下代码示例中的表达式等效的表达式树，其中 propertyName 表示 propertyName 参数中的值。

```
item.PropertyName >= lowerRange && item.PropertyName <= upperRange
```

- 2. 删除“TODO - 完成 BuildNumericExpressionBody 方法”注释，然后通过执行以下任务添加代码以生成表达式的前半部分：

- a. 创建一个名为 testProperty 的新 MemberInfo 对象。调用 GetProperty 方法，生成从 testResultType 类型参数中检索 propertyName 参数指定的属性的代码。

- b. 创建一个名为 testMember 的 MemberExpression 对象，表示访问 testProperty 对象指定的属性；调用静态 Expression.MakeMemberAccess 方法，将 itemBeingQueried 参数和 testProperty 对象作为参数传递。

- c. 通过调用 Expression.Constant 方法创建一个名为 lowerValue 的 ConstantExpression 对象。将 lowerRange 参数作为参数传递给方法调用。

- d. 创建一个名为 lowerValueCondition 的 BinaryExpression 对象，将 testMember 和 lowerValue 表达式对象组合成 GreaterThanOrEqual 二元表达式。

> 提示：你的代码应构建目标表达式的前半部分，该部分表示“item.PropertyName >= lowerRange”，其中 PropertyName 表示 propertyName 参数的值。你的代码应使用与生成 Task 3 中表达式时类似的语法。

- 3. 通过执行以下任务添加代码以生成目标表达式的后半部分：

- a. 通过调用静态 `Expression.Constant` 方法创建一个名为 `upperValue` 的 `ConstantExpression` 对象。将 `upperRange` 参数作为参数传递给方法调用。

- b. 创建一个名为 `upperValueCondition` 的 `BinaryExpression` 对象，将 `testMember` 和 `upperValue` 表达式对象组合成 `LessThanOrEqual` 二元表达式。

> > 提示：你的代码应构建目标表达式的后半部分，该部分表示 "item.PropertyName <= upperRange"，其中 `PropertyName` 表示 `propertyName` 参数的值。你的代码应再次使用与生成 Task 3 中表达式时类似的语法。

- 4. 在方法末尾，添加代码以将 `booleanCondition` 对象设置为使用静态 `Expression.AndAlso` 方法组合 `lowerValueCondition` 和 `upperValueCondition` 表达式的表达式。

- 5. 生成项目并更正任何错误。

## Task 5: 合并表达式树

- 1. 在任务列表中，找到“TODO - 完成 `BuildLambdaExpressionBody` 方法”任务，然后双击该任务。此任务位于 `BuildLambdaExpressionBody` 方法中。此方法采用四个参数，这些参数定义了用户可以输入的每个可能条件的表达式树。如果缺少任何条件，则相应的表达式树为 null。此方法的目的是将这些表达式树合并在一起，形成一个包含用户输入的所有条件的总体表达式树。此方法中的现有代码创建了一个名为 `body` 的 `Expression` 对象。该对象将包含构成 LINQ 查询主体的组合二元表达式。如果用户未指定任何条件，则 `body` 对象将被分配一个包含布尔常量 `true` 的表达式树。此表达式树会导致检索所有项。

- 2. 删除“TODO - 完成 `BuildLambdaExpressionBody` 方法”注释，然后添加代码以检查 `dateCondition` 参数是否为 null。如果不是，则将 `body` 对象设置为 `dateCondition` 表达式树。

- 3. 添加代码以检查 `temperatureCondition` 参数是否为 null，如果不是，则执行以下任务：
- a. 如果 **body** 对象为 null，则将 **body** 对象设置为 `temperatureCondition` 表达式树。
- b. 如果 **body** 对象不为 null，则使用静态 `Expression.AndAlso` 方法将 body 对象中的表达式树与 `temperatureCondition` 参数中的表达式树合并。将结果分配给 **body** 对象。

- 4. 重复步骤 3 中的逻辑，并将 `appliedStressCondition` 参数定义的表达式树添加到 **body** 表达式树中。

- 5. 重复步骤 3 中的逻辑，并将 `deflectionCondition` 参数定义的表达式树添加到 **body** 表达式树中。

- 6. 生成项目并更正任何错误。

## Task 6: 为 OrderBy 语句构建 lambda 表达式

- 1. 在任务列表中，找到“TODO - 在 BuildLambdaExpressionForOrderBy 方法中创建类型引用和 ParameterExpression”任务，然后双击该任务。此任务位于 BuildLambdaExpressionForOrderBy 方法中。

此方法的目的是构建一个表达式，用于指定数据应以何种顺序重新排列。此方法的参数是 OrderByKey 枚举的一个值。该枚举作为应用程序的一部分定义，包含以下值：ByDate、ByTemperature、ByAppliedStress、ByDeflection 和 None。以下代码示例显示了此方法生成的 lambda 表达式的形式。

```
item => item.Property
```

在此示例中，`Property` 引用 TestResult 类型中与传入方法的参数对应的属性。如果用户未指定排序键，此方法将返回 null 值。

- 2. 删除“TODO - 在 BuildLambdaExpressionForOrderBy 方法中创建类型引用和 ParameterExpression”注释，然后通过执行以下任务向方法添加代码，以创建定义 lambda 表达式参数的 ParameterExpression 对象：

注意：你需要创建对 TestResult 对象的 Type 引用，并且 lambda 表达式应引用对象 item。

- a. 使用 typeof 运算符并将 TestResult 对象作为参数传递，创建一个名为 testResultType 的 Type 引用。

- b. 使用静态 Expression.Parameter 方法创建一个名为 itemBeingQueried 的 ParameterExpression 对象。将 testResultType 对象和包含文本 "item" 的字符串作为参数指定给方法。

- 3. 在 BuildLambdaExpressionForOrderBy 方法中，将“TODO - 创建 MemberExpression 和 MemberInfo 对象”注释替换为执行以下任务的代码：

- a. 创建一个名为 sortKey 的 MemberExpression 对象，并将此对象初始化为 null。

- b. 创建一个名为 property 的 MemberInfo 对象，并将此对象初始化为 null。

- 4. 将“TODO - 计算 orderByKey 参数以确定要排序的属性”注释替换为计算 orderByKey 参数的代码。使用 testResultType 变量的 GetProperty 方法生成代码，以从指定为 lambda 表达式参数的项中检索相应的属性值。将结果存储在 property 变量中。以下表格列出了根据 orderByKey 参数的值要使用的每个属性的名称。

| orderByKey 值 | 要使用的 testResultType 属性 |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

注意：在 BuildLambdaExpressionForOrderBy 方法开头附近，一个条件语句会阻止方法在 orderByKey 参数的值为 OrderByKey.None 时执行此代码；因此，你不需要检查此值。





- 5. 将“TODO - 构造指定 OrderBy 字段的注释”替换为代码，该代码从 itemBeingQueried 变量指定的项中检索 property 变量指定的值。为此，请调用静态 Expressions.Expression.MakeMemberAccess 方法，并将 itemBeingQueried 表达式树和 property 对象作为参数传递给此方法。

- 6. 将“TODO - 创建 UnaryExpression 对象以将 sortKey 对象转换为 ValueType 的注释”替换为代码，该代码通过调用静态 Expressions.Expression.Convert 方法创建名为 convert 的新 UnaryExpression 对象。将 sortKey 对象和 ValueType 类型的类型作为参数传递给方法调用。此步骤是必要的，因为可能的排序键都是值类型，并且必须将它们转换为 ValueType 对象才能使排序正确运行。

- 7. 将“TODO - 创建 OrderBy lambda 表达式的注释”替换为代码，该代码使用静态 Expression.Lambda 泛型方法将包含排序键的转换后一元表达式与 itemBeingQueried 变量组合为 lambda 表达式。将类型 Func<TestResult, ValueType> 指定为 Lambda 方法的类型参数；生成的 lambda 表达式将 TestResult 对象作为参数并返回 ValueType 对象。

- 8. 生成项目并更正任何错误。

## Task 7: 检查 CreateQuery 方法

- 在任务列表中，找到“TODO - 检查 CreateQuery 方法”任务，然后双击此任务。此任务位于 CreateQuery 方法中。

此方法是 lambda 表达式生成的起点。该方法接受参数，指示 lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构造包含查询条件的 lambda 表达式。然后，它调用 BuildLambdaExpressionForOrderBy 方法来构造定义检索数据排序顺序的 lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，则这些表达式中的任何一个仍可能为 null。

在方法创建表达式对象后，它会创建一个基于 TestResult 类型的名为 query 的 `IEnumerable` 泛型集合，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 lambda 表达式不为 null，则该方法会通过在集合上调用 `Where` LINQ 扩展方法来筛选 `IEnumerable` 集合中的数据。传递给 `Where` 方法的参数是包含查询条件的 lambda 表达式。请注意，`Expression<TDelegate>` 对象的 `Compile` 方法将表达式树转换为 CLR 可执行的已编译 lambda 表达式。

如果定义排序顺序的 lambda 表达式不为 null，则此方法会使用 `OrderBy` LINQ 扩展方法将此 lambda 表达式应用到 `IEnumerable` 集合。与之前一样，`Compile` 方法将定义排序键的表达式树转换为可由 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则会将 `Take` LINQ 扩展方法应用到 `IEnumerable` 集合，并使用用户指定的限制。

最后，`IEnumerable` 集合将返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 `DisplayResults_Click` 方法中，当代码调用 `IEnumerable` 集合的 `Count` 方法时。

## Task 8: 测试解决方案

- 1. 运行应用程序。

- 2. 在 Stress Data Analyzer 窗口中，单击 **显示** 以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

> **注意：** 此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用了包含所有属性条件的 lambda 表达式，而此测试不使用任何条件。因此，操作速度应更快。

- 3. 选择 **测试日期** 和 **温度** 复选框，将搜索条件修改为以下表中的值，然后再次单击 **显示**。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下部框中的内容。搜索应返回 1,676 个值，如练习 1 中的测试一样。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。

- 5. 清除测试日期和温度复选框，然后选择 **限制？** 复选框。将限制值设置为 2,000，然后单击显示。请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“按以下排序”部分中，选择温度，然后再次单击显示。请注意，当表达式中包含排序键时，表达式执行所需的时间会大幅延长。

- 7. 关闭 Stress Data Analyzer 窗口，然后返回到 Visual Studio。

- 8. 关闭 Visual Studio。

## Module 15

## 实验说明：将 Visual C# 代码与动态语言和 COM 组件集成

## 内容：

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中 4

- 练习 2：从 Visual C# 应用程序使用 COM 组件 13

## 实验：将 Visual C# 代码与动态语言和 COM 组件集成

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

- 练习 2：从 Visual C# 应用程序使用 COM 组件

## 登录信息

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

## 目标

完成本实验后，您将能够：

- 实例化使用动态语言定义的对象，并从 Visual C# 应用程序调用其方法。

- 实例化 COM 组件，并从 Visual C# 应用程序调用其方法。

## 简介

在本实验中，您将使用 DLR 从 Visual C# 应用程序访问在 IronRuby 或 IronPython 脚本中定义的对象。您还将使用 COM 互操作从 Visual C# 应用程序实例化和使用 COM 组件。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：

- 用户名：Student

- 密码：Pa$$w0rd

![](img/58e665958d3e4db56638a29e85f2aad9_307_0.png)

## 实验场景

Fabrikam, Inc. 使用除 Visual C# 以外的技术和编程语言来驱动其开发的一些设备。此外，Fabrikam, Inc. 将 Microsoft Office 等软件产品的功能集成到其某些应用程序中。您已被要求将使用这些技术编写的某些组件集成到支持各种设备的 Visual C# 软件中。

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 场景

Fabrikam, Inc. 拥有大量包含经过验证和彻底测试的代码的 Python 和 Ruby 脚本。尽管 Visual C# 现在是 Fabrikam, Inc. 的首选开发语言，但使用 Visual C# 重新实现并完全测试这些脚本将耗费大量成本和时间。相反，您已被要求将这些脚本提供的功能直接集成到您的 Visual C# 应用程序中。

您将使用 DLR 调用 IronRuby 脚本和 IronPython 脚本（两种语言的脚本均已提供），使用这些脚本中定义的类型创建对象，并调用这些对象公开的方法。

本练习的主要任务如下：

- 1. 检查 Python 和 Ruby 代码。

- 2. 打开入门项目。

- 3. 创建 Python 对象并调用 Python 方法。

- 4. 测试 Python 代码。

- 5. 创建 Ruby 对象并调用 Ruby 方法。

- 6. 测试 Ruby 代码。

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Visual Studio 2010。

- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件。

- 4. 在记事本中，检查 Python 代码。

Shuffler.py 文件包含名为 Shuffler 的 Python 类，该类提供名为 Shuffle 的方法。Shuffle 方法接受名为 data 的参数，该参数包含项的集合。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项。

Python 类还公开名为 CreateShuffler 的函数，该函数创建 Shuffler 类的新实例。您将从 Visual C# 使用此方法来创建 Shuffler 对象。

- 5. 关闭记事本。

- 6. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件。

- 7. 在记事本中，检查 Ruby 代码。

Trapezoid.rb 文件包含名为 Trapezoid 的 Ruby 类，该类模拟简单的梯形。构造函数期望左下角顶点的角度，



梯形的底边长、上底长和高。剩余边和角的长度将被计算。

注意：Trapezoid 类模拟可能梯形的一个子集。底边长必须大于上底长，且指定顶点必须是锐角。

边长、各顶点角和高作为属性公开。

to_s 方法返回梯形的字符串表示。

注意：to_s 方法是 .NET Framework 中 ToString 方法的 Ruby 等效方法。DLR 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用。

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 8. 关闭记事本。

## Task 2: 打开入门项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。

## Task 3: 创建 Python 对象并调用 Python 方法

- 检查 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为 **Python 测试** 和 **Ruby 测试**。

**Python 测试** 选项卡允许您在 **数据** 框中键入值，并指定这是文本数据还是数值数据。当您单击 **混洗** 时，数据将被打包成一个数组，并传递给 Python Shuffler 对象的 **混洗** 方法。混洗后的数据将显示在 **已混洗数据** 框中。

创建 Python 对象并调用 **混洗** 方法的功能尚未实现；您将在本任务中完成此操作。

- 向下表列出的程序集添加引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |

- 查看任务列表。

- 在任务列表中，找到 "TODO: Add Namespaces containing IronPython and IronRuby runtime support and interop types" 任务，然后双击该任务。该任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 在注释之后，添加 using 语句以将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间带入作用域。

- 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。

pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。

pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 在任务列表中，找到 "TODO: Create an instance of the Python runtime, and add a reference to the folder holding the "random" module" 任务，然后双击该任务。该任务位于 ShuffleData 方法中。

shuffle_Click 方法在用户单击 **混洗数据** 按钮时调用 ShuffleData 方法。shuffle_Click 方法从窗体收集用户输入并将其解析为对象数组。然后它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler Python 对象，然后使用数组作为参数调用 **混洗** 方法。当 ShuffleData 方法完成时，shuffle_Click 方法将在 Windows Presentation Foundation (WPF) 窗口中显示混洗后的数据。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 使用 Python 类的静态 CreateEngine 方法创建一个名为 pythonEngine 的 ScriptEngine 对象。
  - 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。
  - 将 pythonLibPath 字符串中指定的路径添加到 paths 集合中。
  - 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

- 在注释 "TODO: Run the script and create an instance of the Shuffler class by using the CreateShuffler method in the script" 之后，添加执行以下任务的代码：

  - 创建一个名为 pythonScript 的 dynamic 对象。使用调用 pythonEngine 对象的 ExecuteFile 方法返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。

  此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，您可以使用该引用来调用在该脚本中定义的函数和访问类。

  - 创建另一个名为 pythonShuffler 的 dynamic 对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。

  此语句调用 Python 脚本中的 CreateShuffler 函数。该函数创建 Shuffler 类的一个实例并将其返回。pythonShuffler 对象随后保存对该对象的引用。

> 注意：pythonScript 变量是一个 dynamic 对象，因此 IntelliSense 不会显示 CreateShuffler 方法（或任何其他方法或属性）。

- 在注释 "TODO: Shuffle the data" 之后，添加调用 pythonShuffler 对象的 **混洗** 方法的代码。将数据数组作为参数传递给 **混洗** 方法。

此语句在 Python 对象中运行 **混洗** 方法。DLR 将 **数据** 数组封送到 Python 集合中，然后调用 **混洗** 方法。当方法完成时，DLR 将混洗后的集合封送回 **数据** 数组。

- 生成应用程序并更正任何错误。

## Task 4: 测试 Python 代码

- 运行应用程序。

- 在 **动态语言互操作测试** 窗口中，在 **Python 测试** 选项卡上，在 **数据** 框中，键入一些由空格分隔的随机单词。

- 单击 **文本** 选项按钮，然后单击 **混洗**。验证混洗后的数据是否出现在 **已混洗数据** 框中。

- 再次单击 **混洗**。数据应再次混洗并以不同的顺序出现。

- 将 **数据** 框中的文本替换为整数值，单击 **整数**，然后单击 **混洗**。验证数值数据是否已混洗。

- 关闭 **动态语言互操作测试** 窗口，然后返回到 Visual Studio。

## Task 5: 创建 Ruby 对象并调用 Ruby 方法

- 检查 InteropTestWindow.xaml 文件中的 **Ruby 测试** 选项卡。

**Ruby 测试** 选项卡允许您使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长、上底长和高）。当您单击 **可视化** 按钮时，应用程序将创建 Ruby **梯形** 类的一个实例，并在窗口下半部分的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；您将在本任务中完成此操作。

- 向下表列出的程序集添加引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

- 查看任务列表。

- 在任务列表中，找到 "TODO: Add Namespaces containing IronPython and IronRuby runtime support and interop types" 任务，然后双击该任务。

- 添加 using 语句以将 IronRuby 命名空间带入作用域。

- 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。

rubyCode 常量指定包含 Trapezoid 类的 Ruby 脚本的名称和位置。

- 在任务列表中，找到 "TODO: Retrieve the values specified by the user. These values are used to create the trapezoid" 任务，然后双击该任务。该任务位于 visualize_Click 方法中。当用户单击 **可视化** 按钮时（在用户指定了梯形数据之后）会调用此方法。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 创建一个名为 vertexAngleDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。

  提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此请使用强制转换将其转换为整数。此强制转换是安全的，因为滑块控件配置为在小范围内返回整数值，因此不会丢失任何数据。

  - 创建一个名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。

  - 创建一个名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。

  - 创建一个名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。





- 9. 在注释 TODO: Call the CreateTrapezoid method and build a trapezoid object 之后，添加一条语句，创建一个名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexALnDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  你将在后续步骤中实现 CreateTrapezoid 方法。该方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

- 10. 在注释 TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid 之后，添加一条调用 DisplayStatistics 方法的语句。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

  你将在后续步骤中实现 DisplayStatistics 方法。该方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

- 11. 在注释 TODO: Display a graphical representation of the trapezoid 之后，添加一条调用 RenderTrapezoid 方法的语句。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

  RenderTrapezoid 方法已完成。该方法将查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下方的画布上绘制梯形的表示。

- 12. 在任务列表中，找到 TODO: Create an instance of the Ruby runtime task 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除抛出 NotImplementedException 异常的语句。在注释之后，添加一条创建名为 rubyRuntime 的 ScriptRuntime 对象的语句。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

- 14. 在注释 TODO: Run the Ruby script that defines the Trapezoid class 之后，添加一条创建名为 rubyScript 的动态对象的语句。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

  此语句会导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用它来调用在该脚本中定义的函数和访问类。

- 15. 在注释 TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object 之后，添加一条创建名为 rubyTrapezoid 的动态对象的语句。使用 rubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAlnDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  此语句调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将指定的参数进行封送处理，并将其作为参数传递给 CreateTrapezoid 函数。该函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后保存对该对象的引用。

  > 注意：rubyScript 变量是一个动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

- 16. 在注释 TODO: Return the trapezoid object 之后，添加一条返回 rubyTrapezoid 变量中值的语句。

- 17. 在任务列表中，找到 TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid task 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条创建名为 builder 的新 StringBuilder 对象的语句。

- 19. 在注释 TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string 之后，添加一条调用 trapezoid 变量的 ToString 方法并将结果追加到 builder 对象末尾的语句。

  DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串将被反序列化为 .NET Framework 字符串。

- 20. 在注释 TODO: Calculate the area of the trapezoid object by using the area method of the trapezoid class 之后，添加代码，调用 trapezoid 变量的 area 方法，将结果转换为字符串，并将此字符串追加到 builder 对象末尾。

- 21. 在注释 TODO: Display the details of the trapezoid in the TextBlock control 之后，添加一条语句，将 trapezoidStatistics 控件的 Text 属性设置为 builder 对象构建的字符串。

- 22. 生成应用程序并更正任何错误。

## 任务 6：测试 Ruby 代码

- 1. 运行应用程序。

- 2. 在 Dynamic Language Interop Tests 窗口中，单击 Ruby Test 选项卡。

- 3. 将 Vertex A 滑块设置为 75，将 Length of Base 滑块设置为 200，将 Length of Top 滑块设置为 100，将 Height 滑块设置为 150，然后单击 Visualize。

  验证窗口下半部分的画布中是否显示梯形的表示，以及梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

- 4. 尝试滑块控件的不同值，然后单击 Visualize。如果指定的值超出 Trapezoid 类可以建模的梯形集合范围，则应显示一个消息框以指示问题。此错误消息由 Trapezoid 类中的构造函数引发。DLR 捕获该错误并将其转换为 .NET Framework Exception 对象。visualize_Click 方法捕获此异常并在消息框中显示错误。

- 5. 关闭 Dynamic Language Interop Tests 窗口，然后返回到 Visual Studio。

## 练习 2：从 Visual C# 应用程序使用 COM 组件

### 场景

用于分析从测量设备检索的数据的 WPF 应用程序之一需要使用这些数据来绘制一系列图表。与其编写自己的例程来绘制和绘图，不如使用 Office Excel 已提供的广泛图表功能。

你将使用来自 Visual C# 应用程序的 COM 互操作来调用 Office Excel，并使用 Visual C# 应用程序提供的数据生成图表。

本练习的主要任务如下：

- 1. 检查数据文件。
- 2. 打开入门项目并检查 StressData 类型。
- 3. 检查 GraphWindow 测试 harness。
- 4. 将数据复制到 Office Excel 工作表。
- 5. 生成 Office Excel 图表。
- 6. 完成测试 harness。
- 7. 测试应用程序。

### 任务 1：检查数据文件

- 1. 使用 Windows 资源管理器移动到 E:\Labfiles\Lab 15 文件夹，然后验证该文件夹包含以下三个文本文件：
  - 298K.txt
  - 318K.txt
  - 338K.txt
- 2. 使用记事本打开 298K.txt 文件。

  此文件包含在 298 开尔文温度下对钢梁施加各种压力的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力（以千牛顿 kN 为单位）和梁的挠度（以毫米为单位）。

- 3. 关闭记事本。
- 4. 使用记事本打开 318K.txt 文件。

  此文件与 298K.txt 文件格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力下停止了。

- 5. 关闭记事本。
- 6. 使用记事本打开 338K.txt 文件。





此文件与其他两个文件类似。它包含在 338 Kelvin 温度下进行的挠度测试结果。测试在 800 kN 的力下停止。

- 7. 关闭记事本。

## 任务 2：打开启动项目并检查 StressData 类型

- 1. 使用 Visual Studio，打开 E:\Labfiles\Lab 15\Starter\GenerateGraph 文件夹中的 GenerateGraph 解决方案。

- 2. 打开 StressData.cs 文件。

StressData 类型充当给定温度的应力数据容器。它包含以下公共属性：

- **温度**。这是一个 short 值，用于记录测试的温度。

- **数据**。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化字符串，列出对象中存储的应力测试数据。

## 任务 3：检查 GraphWindow 测试装置

- 1. 打开 GraphWindow.xaml 文件。

此窗口提供一个简单的测试装置，用于从数据文件读取数据并调用 Office Excel 使用这些数据生成图表。

当用户单击 Get Data 时，系统会提示其选择要加载的数据文件。该文件将读入新的 StressData 对象，文件内容将显示在占据窗口主体部分的 TreeView 控件中。用户可以多次单击 Get Data 并加载多个文件；所有文件都将被读取并显示。StressData 对象存储在 GraphWindow 类的私有字段中保存的 List 集合中，该字段名为 graphData。此代码已为你编写。

当用户单击 Graph 时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

- 2. 打开 GraphWindow.xaml.cs 代码文件。

- 3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取并解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

- 4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项显示在窗口的 TreeView 控件中。

此方法也已完成。

- 5. 找到 getData_Click 方法。

当用户单击 Get Data 按钮时，此方法将运行。它使用 OpenFileDialog 对象提示用户输入数据文件名，然后将文件名连同一个新的 StressData 对象一起传递给 populateFromFile 方法。随后，它将已填充的 StressData 对象添加到 graphData 集合中，然后再调用 displayData 方法将数据添加到窗口的 TreeView 控件中。

此方法已完成。

- 6. 找到 generateGraph_Click 方法。

当用户单击 Generate 按钮时，此方法将运行。它提示用户输入要创建的 Office Excel 工作簿名称。然后，它将创建此新工作簿，并将 graphData 集合中的数据复制到该工作簿中的工作表，之后生成图表。

此方法尚未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

## 任务 4：将数据复制到 Office Excel 工作表

- 1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。

这是实现 Office Excel 对象模型的 COM 对象库。

- 2. 查看任务列表。

- 3. 在任务列表中，找到“TODO: 添加 Microsoft.Office.Interop.Excel 命名空间”任务，然后双击该任务。该任务位于 GraphWindow.xaml.cs 文件的顶部附近。

- 4. 将 Microsoft.Office.Interop.Excel 命名空间引入作用域，并为其指定别名 Excel。此别名可帮助你区分该命名空间中的项目并避免名称冲突，而无需在歧义对象引用中指定完整的命名空间。

- 5. 找到 transferDataToExcelSheet 方法。

generateGraph_Click 方法将调用此方法。它接受三个参数：

- 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是你将复制数据到的 Office Excel 工作表的引用。

- 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。你将使用此对象指示工作表中包含数据复制后所在区域的范围。

- 一个名为 excelData 的 List<StressData> 对象。这是一个包含 StressData 对象的集合，这些对象包含你将复制到 Office Excel 工作表的数据。

如果成功将数据复制到 Office Excel 工作表，则此方法返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释“TODO: 将应用应力的数据复制到工作表的第一列”之后，添加执行以下任务的代码：

- a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。

- b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。

- c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格值设置为文本“应用应力”。

提示：你可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性的行为类似于二维数组。

- d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象中的键。

提示：请记住，**StressData** 对象包含名为 **Data** 的 **字典** 属性，该字典中的键值是测试的应用应力（100、200、300，最高可达 1,500 kN）。你可以使用 **字典** 对象的 **键** 属性来获取可遍历的键集合。

- e. 在 **foreach** 循环体中，递增 **rowNum** 变量，并将找到的每个键的值存储在 **excelWS** 工作表对象中位置 **rowNum**、**colNum** 处的单元格中。

- 7. 找到注释 **TODO: 为每个列添加指定温度的标题。**

此注释位于一个 **foreach** 循环中，该循环遍历 **excelData** 集合中的每个项。这些项是 **StressData** 对象，每个 **StressData** 对象包含给定温度的测试数据。完成后，此 **foreach** 循环中的代码将把每个 **StressData** 对象的数据复制到 **excelWS** 工作表对象的新列中，并且每个列都将有一个指定温度的标题。

- 8. 在注释之后，添加执行以下任务的代码：

- a. 递增 **colNum** 变量，使其引用工作表中的下一列。

- b. 将 **rowNum** 变量设置为 1。

- c. 从 **deflectionData StressData** 对象中检索温度，将其格式化为末尾附加字母“K”（表示 Kelvin）的字符串，并将此字符串存储在 **excelWS** 工作表对象中位置 **rowNum**、**colNum** 处的单元格中。

- 9. 找到注释 **TODO: 仅在挠度值不为 null 时复制。**

此注释位于一个嵌套 **foreach** 循环中，该循环遍历 **StressData** 对象中的每个值。请记住，并非所有应力都有挠度值。在这种情况下，**StressData** 对象中的数据为 null。**if** 语句检测当前挠度值是否为 null。

- 10. 在注释之后，在 **if** 语句体中，添加执行以下任务的代码：

- a. 递增 **rowNum** 变量，使其引用工作表中的下一行。

- b. 将包含挠度数据的挠度变量的值复制到 **excelWS** 工作表对象中位置 **rowNum**、**colNum** 处的单元格中。





- 11. 找到注释 TODO: 指定电子表格中包含数据的单元格范围，该范围存储在 dataRange 变量中。

  此注释位于所有 foreach 循环完成且所有数据已复制到工作表之后。

- 12. 在注释之后，添加一条语句，使用已填充单元格集的相关信息填充 dataRange 变量。

  提示：可以通过查询 Office Excel 工作表的 UsedRange 属性来确定已填充区域的边界。该属性返回一个 Excel.Range 对象。

- 13. 生成解决方案并更正任何错误。

## Task 5: 生成 Office Excel 图表

1. 找到 generateExcelChart 方法。

generateGraph_Click 方法会在数据复制到 Office Excel 工作表后调用此方法。它接受三个参数：

- 一个名为 fileName 的字符串对象。创建图表后，该方法将使用此文件名将 Office Excel 工作簿保存到文件。
- 一个名为 excelWB 的 Excel.Workbook 对象。这是对包含用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。
- 一个名为 dataRange 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含用于图表的数据的位置。

2. 在 generateExcelChart 方法中，在注释 TODO: 根据 dataRange 范围中的数据生成折线图之后，添加执行以下任务的代码：

- a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

  提示：可以使用 Office Excel 工作簿对象的 Charts 属性的 Add 方法创建新图表。Add 方法不接受参数，并返回对图表对象的引用。

- b. 调用图表对象的 ChartWizard 方法来生成图表。

  下表列出了应指定的参数。

  | 参数名称 | 值 |
  | :--- | :--- |
  | Title | "Applied Stress (kN) versus Deflection (mm)" |
  | Source | dataRange |
  | Gallery | Excel.XlChartType.xlLine |
  | PlotBy | Excel.XlRowCol.xlColumns |
  | CategoryLabels | 1 |
  | SeriesLabels | 1 |
  | ValueTitle | "Deflection" |
  | CategoryTitle | "Applied Stress" |

- 3. 在注释 TODO: 保存 Excel 工作簿之后，添加一条语句，使用 fileName 参数中的值保存 Office Excel 工作簿。

  提示：使用 Office Excel Workbook 对象的 SaveAs 方法保存工作簿。此方法接受名为 Filename 的参数，用于指定要使用的文件名。

- 4. 生成解决方案并更正任何错误。

## Task 6: 完成测试框架

- 1. 返回到 generateGraph_Click 方法。

- 2. 在注释 TODO: 如果用户指定了有效文件名，则启动 Excel 并创建新工作簿和工作表以保存数据之后，添加执行以下任务的代码：

  - a. 创建一个名为 excelApp 的新 Excel Application 对象。

  - b. 通过将 excelApp 对象的 Visible 属性设置为 true，使应用程序在用户桌面上可见。（默认情况下，Office Excel 将在后台运行。）

  - c. 将 excelApp 对象的 AlertBeforeOverwriting 属性设置为 false。这可确保 SaveAs 方法始终保存工作表。

  - d. 将 excelApp 对象的 DisplayAlerts 属性设置为 false。

  - e. 创建一个新工作簿，并将对该工作簿的引用存储在名为 excelWB 的 Excel.Workbook 变量中。

    提示：可以使用 Excel.Application 对象的 Workbooks 属性的 Add 方法创建新工作簿。此方法不接受参数，并返回对新工作簿的引用。

  - f. 创建一个名为 excelWS 的 Excel.Worksheet 类型变量，并将其设置为新工作簿中的活动工作表。

    提示：可以使用 Office Excel 工作簿的 ActiveSheet 属性获取对活动工作表的引用。

- 3. 在注释 TODO: 将 graphData 变量中的数据复制到新工作表并生成图表之后，添加执行以下任务的代码：

  - a. 创建一个名为 dataRange 的 Excel.Range 对象并将其初始化为 null。

  - b. 调用 transferDataToExcelSheet 方法，并将 excelWS 对象、dataRange 对象和 graphData 变量作为参数传递。请注意，dataRange 对象应为输出参数。

  - c. 如果 transferDataToExcelSheet 方法返回的值为 true，则调用 generateExcelChart 方法。传递 SaveDialog 对象的 FileName 属性、excelWB 对象和 dataRange 对象作为参数。

- 4. 在 generateGraph_Click 方法的末尾，在 finally 块中，在注释 TODO: 关闭 Excel 并释放任何资源之后，添加代码以检查 excelApp 变量是否为 null；如果不是，则关闭 Office Excel 应用程序。

  提示：使用 Excel.Application 对象的 Quit 方法关闭 Office Excel。

- 5. 生成解决方案并更正任何错误。

## Task 7: 测试应用程序

- 1. 在调试模式下启动应用程序。

- 2. 在 Graphing Data 窗口中，单击 Get Data。

- 3. 在 Graph Data 对话框中，单击 298K.txt 文件，然后单击 Open。

- 4. 在 Graphing Data 窗口中，在树视图中展开 Temperature: 298K 节点。验证数据是否已正确加载。

- 5. 重复步骤 2、3 和 4，加载 318K.txt 文件和 338K.txt 文件中的数据。验证树视图是否列出所有三个文件的数据。

  注意：displayData 方法会对任何缺失的挠度数据显示值 –1。

- 6. 单击 Graph。

- 7. 在 Graph Data 对话框中，接受要生成的 Office Excel 工作簿的默认文件名 StressData.xlsx，然后单击 Save。

  您将看到 Office Excel 开始运行，您的数据被复制到新工作表中。您还将简要看到生成的图表，然后工作表被保存且 Office Excel 关闭。

- 8. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹。验证该文件夹是否包含 Office Excel 工作簿 StressData.xlsx。

- 9. 双击 StressData.xlsx 文件以启动 Office Excel 并打开工作簿。

  工作簿应包含一个图表，该图表使用您指定的数据和设置显示应力测试结果。

- 10. 在 Office Excel 中，单击 Sheet1 选项卡。

  这是您的代码生成的工作表。第一列包含应用应力值，其余三列包含在三个温度下记录的挠度值。

- 11. 关闭 Office Excel。

- 12. 关闭 Graphing Data 窗口。

- 13. 关闭 Visual Studio。

## 模块 1

## 实验室参考答案：介绍 C# 和 .NET Framework

目录：

- 练习 1：构建简单的控制台应用程序 2
- 练习 2：构建 WPF 应用程序 8
- 练习 3：验证应用程序 14
- 练习 4：为应用程序生成文档 18

## 实验室 1：介绍 C# 和 .NET Framework

## 练习 1：构建简单的控制台应用程序

### 任务 1：创建新的控制台应用程序项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 计算机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：

  - 单击 Start，指向 All Programs，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 在 E:\Labfiles\Lab 1\Ex1\Starter 文件夹中创建名为 ConsoleApplication 的新控制台应用程序项目：

  - a. 在 Visual Studio 中，在 File 菜单上，指向 New，然后单击 Project。

  - b. 在 New Project 对话框中，在 Installed Templates 窗格中，展开 Visual C#，然后单击 Windows。

  - c. 在 Templates 窗格中，单击 Console Application。

  - d. 为对话框中的每个属性指定以下值，然后单击 OK：

    - Name: ConsoleApplication
    - Location: E:\Labfiles\Lab 1\Ex1\Starter
    - Solution name: ConsoleApplication
    - Create directory for solution: 选择复选框。

### 任务 2：添加代码以读取用户输入并将输出写入控制台

- 1. 在 Main 方法中，添加以下代码示例中显示为粗体的语句，这些语句从键盘读取一行文本并将其存储在名为 line 的字符串变量中。

```
static void Main(string[] args)
{
```



```
// Buffer to hold a line as it is read in
string line;

// Read a line of text from the keyboard
line = Console.ReadLine();
}
```

这段代码使用 Console.ReadLine 方法读取输入，并在每行代码中包含指示其用途的注释。

- 2. 将以下代码示例中以粗体显示的语句和注释添加进去，这些语句和注释将使用 Console.WriteLine 方法将文本回显到控制台。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Read a line of text from the keyboard
    line = Console.ReadLine();

    // Write the results out to the console window
    Console.WriteLine(line);
}
```

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。你应该能够输入一行文本，并看到该行回显到控制台：
  - a. 在“调试”菜单上，单击“启动但不调试”。
  - b. 在控制台窗口中，键入一些文本，然后按 ENTER。
  - c. 验证你键入的文本是否回显到控制台。
  - d. 按 ENTER 返回到 Visual Studio。

## 任务 3：修改程序以读取并回显文本，直到检测到文件结束

- 1. 在 Main 方法中，修改以下代码示例中以粗体显示的语句和注释，这些语句和注释从键盘读取一行文本。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
    }

    // Write the results out to the console window
    Console.WriteLine(line);
}
```

这段代码将语句包含在一个 **while** 循环中，该循环反复从键盘读取文本，直到 Console.ReadLine 方法返回 null 值（当 Console.ReadLine 方法检测到文件结束，或用户键入 CTRL+Z 时会发生这种情况）。

- 2. 将 Console.WriteLine 语句移动到以下代码示例中以粗体显示的 **while** 循环体内。该语句回显用户输入的每一行文本。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。你应该能够反复输入多行文本，并看到这些行回显到控制台。应用程序应仅在你按 CTRL+Z 时停止：
  - a. 在“调试”菜单上，单击“启动但不调试”
  - b. 在控制台窗口中，键入一些文本，然后按 ENTER。
  - c. 验证你键入的文本是否回显到控制台。
  - d. 再键入一些文本，然后再次按 ENTER。
  - e. 验证这一行是否也回显到控制台。
  - f. 按 CTRL+Z，然后验证应用程序是否结束。
  - g. 按 ENTER 返回到 Visual Studio。

## 任务 4：添加代码以格式化数据并显示它

- 1. 在 while 循环体中，在以下代码示例的 Console.WriteLine 语句之前添加以粗体显示的语句和注释。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(",", " y:");

        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

这段代码将从键盘读取的输入中每个逗号字符 `","` 替换为文本 `" y:"`。它使用 line 字符串变量的 Replace 方法。然后代码将结果重新赋值给 line 变量。

- 2. 将以下代码示例中以粗体显示的语句添加到 while 循环体中的代码中。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(",", " y:");
        line = "x:" + line;
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

这段代码在 Console.WriteLine 语句之前，使用字符串连接运算符 `+` 将前缀 `"x:"` 添加到 line 变量。然后代码将结果重新赋值给 line 变量。

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。

应用程序期望的输入如下代码示例所示。

```
23.54367,25.6789
```

你的代码应将输出格式化为如下代码示例所示。

```
x:23.54367 y:25.6789
```

- a. 在“调试”菜单上，单击“启动但不调试”
- b. 在控制台窗口中，键入 23.54367,25.6789 然后按 ENTER。
- c. 验证控制台上是否显示文本 x:23.54367 y:25.6789。
- d. 再键入一些由逗号分隔的数字对文本，然后再次按 ENTER。
- e. 验证该数据是否已正确格式化并在控制台上显示。
- f. 按 CTRL+Z。
- g. 按 ENTER 返回到 Visual Studio。

## 任务 5：使用数据文件测试应用程序

- 1. 执行以下步骤，将包含示例数据的 DataFile.txt 文件添加到项目中。该文件位于 E:\LabFiles\Lab 1\Ex1\Starter 文件夹中。这些步骤指定在生成项目时，该文件应复制到包含已编译应用程序的文件夹：
  - a. 在“解决方案资源管理器”中，右键单击 ConsoleApplication 项目，指向“添加”，然后单击“现有项”。
  - b. 在“添加现有项 – ConsoleApplication”对话框中，移动到 E:\LabFiles\Lab 1\Ex1\Starter 文件夹，在“文件名”文本框旁边的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。
  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为 None，然后将“复制到输出目录”属性更改为“始终复制”。

- 2. 重新生成应用程序：
  - 在“生成”菜单上，单击“重新生成解决方案”。

- 3. 打开 Visual Studio 命令提示符窗口，然后移动到 E:\LabFiles\Lab 1\Ex1\Starter\ConsoleApplication\bin\Debug 文件夹：
  - a. 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，单击 Visual Studio Tools，然后单击 Visual Studio 命令提示符 (2010)。
  - b. 在 Visual Studio 命令提示符 (2010) 窗口中，移动到 E:\LabFiles\Lab 1\Ex1\Starter\ConsoleApplication\bin\Debug 文件夹。

- 4. 运行 ConsoleApplication 应用程序，并将输入重定向为来自 DataFile.txt。

验证生成的输出如下代码示例所示。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.2134
```

在命令提示符窗口中，键入以下代码示例中的命令。

```
ConsoleApplication < DataFile.txt
```

- 5. 关闭命令提示符窗口，然后返回到 Visual Studio。

- 6. 修改项目属性，以便在使用 Visual Studio 运行项目时将输入从 DataFile.txt 文件重定向：
  - a. 在“解决方案资源管理器”中，右键单击 ConsoleApplication 项目，然后单击“属性”。
  - b. 在“调试”选项卡上的“命令行参数”文本框中，键入 < DataFile.txt
  - c. 在“文件”菜单上，单击“全部保存”。
  - d. 关闭 ConsoleApplication 属性窗口。

- 7. 从 Visual Studio 在调试模式下运行应用程序：
  - 单击“调试”，然后单击“开始调试”。

应用程序将运行，但在生成输出后控制台窗口会立即关闭。这是因为仅在不调试的情况下运行程序时，Visual Studio 才会提示用户关闭控制台窗口。在调试模式下运行程序时，Visual Studio 会在程序结束后立即自动关闭控制台窗口。

- 8. 在 Main 方法末尾的右大括号上设置断点：
  - 在 Program.cs 文件中，将光标移动到对应 Main 方法末尾的右大括号 (})，右键单击，指向“断点”，然后单击“插入断点”。

- 9. 再次在调试模式下运行应用程序。验证生成的输出与程序从命令行运行时生成的输出相同：
  - a. 单击“调试”，然后单击“开始调试”。应用程序将运行，然后当控制到达 Main 方法末尾且 Visual Studio 获得焦点时，程序将停止。
  - b. 在 Windows 任务栏上，单击 ConsoleApplication.exe 的图标。
  - c. 验证在 ConsoleApplication.exe 窗口中显示的输出与之前相同。
  - d. 返回到 Visual Studio，然后在“调试”菜单上，单击“继续”。应用程序将结束。





## 练习 2：构建 WPF 应用程序

### 任务 1：创建新的 WPF 应用程序项目

- 在 E:\Labfiles\Lab 1\Ex2\Starter 文件夹中使用 Windows Presentation Foundation (WPF) 应用程序模板创建名为 WpfApplication 的新项目：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
  - b. 在“新建项目”对话框中，在“项目类型”窗格中，展开“Visual C#”，然后单击“Windows”。
  - c. 在“模板”窗格中，单击“WPF 应用程序”。
  - d. 在对话框中为每个属性指定以下值，然后单击“确定”：
    - 名称：WpfApplication
    - 位置：E:\Labfiles\Lab 1\Ex2\Starter
    - 解决方案名称：WpfApplication
    - 为解决方案创建目录：选中复选框

### 任务 2：创建用户界面

- 1. 将 TextBox、Button 和 TextBlock 控件添加到 MainWindow 窗口。将它们放在窗口中的任意位置：
  - a. 单击“工具箱”选项卡。
  - b. 如果“工具箱”的“常用 WPF 控件”部分尚未打开，请将其展开。
  - c. 单击 TextBox 控件，然后将其拖动到 MainWindow 窗口的任意位置。
  - d. 单击“工具箱”选项卡。
  - e. 单击 Button 控件，然后将其拖动到 MainWindow 窗口的任意位置。
  - f. 单击“工具箱”选项卡。
  - g. 单击 TextBlock 控件，然后将其拖动到 MainWindow 窗口的任意位置。

- 2. 使用“属性”窗口，使用以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | 名称 | testinput |
| | 高度 | 28 |
| | 水平对齐方式 | Left |
| | 外边距 | 12,12,0,0 |
| | 垂直对齐方式 | Top |
| | 宽度 | 302 |
| Button | 名称 | testButton |
| | 内容 | Format Data |
| | 高度 | 23 |
| | 水平对齐方式 | Left |
| | 外边距 | 320,17,0,0 |
| | 垂直对齐方式 | Top |
| | 宽度 | 80 |
| TextBlock | 名称 | formattedText |
| | 高度 | 238 |
| | 水平对齐方式 | Left |
| | 外边距 | 14,50,0,0 |
| | 文本 | blank |
| | 垂直对齐方式 | Top |
| | 宽度 | 384 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的 textBox1 文本，然后将名称更改为 testInput。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 e 中描述的过程，为此控件设置指定的属性。
- g. 在 MainWindow 窗口中，单击 TextBlock 控件。
- h. 按照步骤 b 到 e 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_336_0.png)

### 任务 3：添加代码以格式化用户输入的数据

- 1. 为按钮的 Click 事件创建事件处理程序：
  - a. 在 MainWindow 窗口中，单击 Button 控件。
  - b. 在“属性”窗口中，单击“事件”选项卡。
  - c. 在事件列表中，双击 Click 事件。

- 2. 将以下代码示例中以粗体显示的代码添加到事件处理程序方法中。

```
private void testButton_Click(object sender, RoutedEventArgs e)
{
    // Copy the contents of the TextBox into a string
    string line = testInput.Text;

    // Format the data in the string
    line = line.Replace(",", " y:");
    line = "x:" + line;

    // Store the results in the TextBlock
    formattedText.Text = line;
}
```

此代码将 TextBox 控件的内容读入名为 line 的字符串变量，以与练习 1 中的控制台应用程序相同的方式格式化该字符串，然后在 TextBlock 控件中显示格式化后的结果。请注意，可以通过使用 Text 属性来访问 TextBox 控件和 TextBlock 控件的内容。

- 3. 生成解决方案，然后更正任何错误：
  - 在“生成”菜单上，单击“重新生成解决方案”。

- 4. 运行应用程序，并验证其工作方式与练习 1 中的原始控制台应用程序类似：
  - a. 在“调试”菜单上，单击“启动但不调试”
  - b. 在 MainWindow 窗口中，将 23.654,67.823 键入 TextBox 控件。
  - c. 单击 Format Data。
  - d. 验证 x:23.654 y:67.823 是否出现在 TextBox 控件下方的 TextBlock 控件中。

- 5. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

### 任务 4：修改应用程序以从文件读取数据

- 1. 为 Window_Loaded 事件创建事件处理程序。当窗口即将显示（即应用程序启动后）时，会发生此事件：
  - a. 显示 MainWindow.xaml 文件。
  - b. 单击 MainWindow 窗口的标题栏。
  - c. 在“属性”窗口中，单击“事件”选项卡。
  - d. 在事件列表中，双击 Loaded 事件。

- 2. 在事件处理程序方法中，添加以下代码示例中以粗体显示的代码。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Buffer to hold a line read from the file on standard input
    string line;

    // Loop until the end of the file
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data in the buffer
        line = line.Replace(",", " y:");
        line = "x:" + line + "\\n";
        // Put the results into the TextBlock
        formattedText.Text += line;
    }
}
```

此代码从标准输入读取文本，以与练习 1 相同的方式对其进行格式化，然后将结果追加到 TextBlock 控件的末尾。它将继续从标准输入读取所有文本，直到检测到文件结束。

请注意，可以使用 += 运算符将数据追加到 TextBlock 控件的 Text 属性，并且可以在行之间添加换行符 ("\n") 以进行格式化输出，以确保每个项目在 TextBlock 控件中都显示在新行上。

- 3. 执行以下步骤以修改项目设置，将标准输入重定向到来自 DataFile.txt 文件。此文件的副本位于 E:\Labfiles\Lab 1\Ex2\Starter 文件夹中。
  - a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，指向“添加”，然后单击“现有项”。
  - b. 在“添加现有项 - WpfApplication”对话框中，移动到 E:\Labfiles\Lab 1\Ex2\Starter 文件夹，在“文件名”文本框旁边的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。
  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为 None，然后将“复制到输出目录”属性更改为 Copy Always。
  - d. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”。
  - e. 在“调试”选项卡上的“命令行参数”文本框中，键入 <DataFile.txt
  - f. 在“文件”菜单上，单击“全部保存”。
  - g. 关闭 WpfApplication 属性窗口。

- 4. 在调试模式下生成并运行应用程序。验证应用程序启动时，它是否从 DataFile.txt 读取数据，并在 TextBlock 控件中显示以下代码示例中的结果。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.2134
```

- 在“调试”菜单上，单击“开始调试”

- 5. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 3：验证应用程序

### 任务 1：修改 DataFile.txt 文件中的数据

- 按以下代码示例所示修改 DataFile.txt 文件的内容。

```
1.2543, 0.342
32525. 7639,99811.9463
24.8293,12.2135
23.8976,12.3218
25.7639,11.9463
24.8293,12.2135
```

- a. 在“解决方案资源管理器”中，双击 DataFile.txt。
- b. 编辑文件中的数据，使其类似于所示的数据。
- c. 在“文件”菜单上，单击“全部保存”。
- d. 关闭 DataFile.txt 窗口。

**注意：** DataFile.txt 文件末尾必须有一个空行。

### 任务 2：使用 Visual Studio 2010 调试器逐步执行应用程序

- 1. 在 Window_Loaded 事件处理程序的开头设置断点：
  - a. 显示 MainWindow.xaml.cs 文件。
  - b. 向下滚动到 Window_Loaded 事件。
  - c. 右键单击以下代码示例中的语句，指向“断点”，然后单击“插入断点”。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
```

- 2. 在调试模式下启动应用程序：
  - 在“调试”菜单上，单击“开始调试”。

当应用程序运行 Window_Loaded 事件处理程序时，它会到达断点并进入 Visual Studio。方法的左大括号会被高亮显示。

- 3. 逐语句进入 Window_Loaded 方法中第一个包含可执行代码的语句：
  - 在“调试”菜单上，单击“逐语句进入”，或按 F11。

while 语句应被高亮显示。这是因为声明 line 变量的语句不包含任何可执行代码。

- 4. 检查 line 变量的值。它应该为 null，因为它尚未被赋值：
  - 在“局部变量”窗口中，验证 line 的值是否为 null。

- 5. 逐语句进入下一条语句：
  - 在“调试”菜单上，单击“逐语句进入”，或按 F11。





- 光标移动到 while 循环体开始处的左花括号。

6. 检查 line 变量的值。它应该是 1.2543,0.342。这是 DataFile.txt 文件第一行的文本。while 语句中的 Console.ReadLine 语句从文件中读取此文本：

- 在“局部变量”窗口中，验证 line 的值是否为 1.2543,0.342。

7. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

光标移动到以下代码示例中的行。

```
line = line.Replace(",", " y:");
```

8. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

9. 检查 line 变量的值。它现在应该是 1.2543 y:0.342。这是调用 Replace 方法并将结果重新赋值给 line 的结果：

- 在“局部变量”窗口中，验证 line 的值是否为 1.2543 y:0.342。

10. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

11. 检查 line 变量的值。它现在应该是 x:1.2543 y:0.342\n。这是在 line 前面加上文本 "x:" 并在后面加上换行符的结果：

- 在“局部变量”窗口中，验证 line 的值是否为 x:1.2543 y:0.342\n。

12. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

光标移动到 while 循环末尾的右花括号。

13. 在“即时”窗口中，检查 formattedText TextBlock 控件的 Text 属性的值。它应包含与 line 变量相同的文本：

**注意：** 如果“即时”窗口不可见，请按 CTRL+ALT+I。

a. 在“即时”窗口中，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

b. 验证是否显示文本 "x:1.2543 y:0.342\n"。

14. 在 while 循环末尾设置另一个断点：

右键单击 while 循环末尾的右花括号，指向“断点”，然后单击“插入断点”。

15. 继续运行程序以进行 while 循环的下一次迭代。当它到达循环末尾的断点时应停止：

在“调试”菜单上，单击“继续”，或按 F5。

16. 检查 line 变量的值。它现在应该是 x:32525.7639 y:99811.9463\n。这是 DataFile.txt 第二行的数据：

在“局部变量”窗口中，验证 line 的值是否为 x:32525.7639 y:99811.9463\n。

17. 在“即时”窗口中，再次检查 formattedText TextBlock 控件的 Text 属性的值。它现在应包含 DataFile.txt 前两行的格式化结果：

a. 在“即时”窗口中，在上一结果后的空白行上，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

b. 验证是否显示文本 "x:1.2543 y:0.342\n x:32525.7639 y:99811.9463\n"。

18. 从 while 循环末尾删除断点：

右键单击 while 循环末尾的右花括号，指向“断点”，然后单击“删除断点”。

19. 继续运行程序。Window_Loaded 方法现在应运行完成并显示 MainWindow 窗口。TextBlock 控件应包含 DataFile.txt 中的所有数据，并正确格式化：

a. 在“调试”菜单上，单击“继续”，或按 F5。

b. 验证 TextBlock 控件是否显示 DataFile.txt 文件中每一行的格式化结果。

20. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 4：为应用程序生成文档

### 任务 1：打开启动项目

- 在 Visual Studio 中，打开位于 E:\Labfiles\Lab 1\Ex4\Starter 文件夹中的 WPF Application 解决方案。此解决方案是练习 2 中解决方案的工作副本：

a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

b. 移动到 E:\Labfiles\Lab 1\Ex4\Starter 文件夹，单击 WpfApplication.sln，然后单击“打开”。

### 任务 2：向应用程序添加 XML 注释

1. 显示 MainWindow.xaml.cs 文件：

- 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

2. 在 MainWindow 类声明之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// WPF application to read and format data
/// </summary>
```

3. 在 MainWindow 构造函数之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Constructor for MainWindow
/// </summary>
```

4. 在 testButton_Click 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Read a line of data entered by the user.
/// Format the data and display the results in the
/// formattedText TextBlock control.
/// </summary>
```

```
/// <summary>
/// <param name="sender"></param>
/// <param name="e"></param>
/// </summary>
```

5. 在 Window_Loaded 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// After the Window has loaded, read data from the standard input.
/// Format each line and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

6. 保存 MainWindow.xaml.cs。

### 任务 3：生成 XML 注释文件

1. 设置项目属性，以便在生成项目时生成 XML 文档文件：

a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”

b. 在“生成”选项卡上，选择“XML 文档文件”复选框，然后验证文件名是否设置为：bin\Debug\comments.XML。

c. 在“文件”菜单上，单击“全部保存”。

d. 关闭 WpfApplication 属性窗口。

2. 生成解决方案，然后更正任何错误：

- 在“生成”菜单上，单击“重新生成解决方案”。

3. 验证名为 comments.xml 的 XML 注释文件是否已生成在 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹中，然后检查它：

a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹。

b. 双击 comments.xml 文件。该文件应在 Internet Explorer 中显示。验证它是否包含你添加到 WPF 应用程序的 XML 注释文本（它还将包含 Visual Studio 生成的其他注释）。

c. 关闭 Internet Explorer。

4. 将 comments.xml 文件复制到 E:\Labfiles\Lab 1\Ex4\Helpfile 文件夹。

### 任务 4：生成 .chm 文件

1. 以管理员身份打开 Windows 命令提示符窗口。管理员密码是 Pa$$w0rd：

a. 单击“开始”，指向“所有程序”，单击“附件”，右键单击“命令提示符”，然后单击“以管理员身份运行”。

b. 在“用户帐户控制”对话框中，在“密码”文本框中键入 Pa$$w0rd，然后单击“是”。

2. 移动到 E:\Labfiles\Lab 1\Ex4\HelpFile 文件夹。

3. 使用记事本编辑 builddoc.cmd 脚本，然后验证 input 变量是否设置为 "E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"。

a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
notepad builddoc.cmd
```

b. 验证第 13 行是否如以下代码示例所示。

```
set input="E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"
```

c. 关闭记事本。

4. 运行 builddoc.cmd 脚本：

a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
builddoc.cmd
```

b. 当脚本提示时，按 ENTER。

5. 打开 builddoc.cmd 脚本生成的 test.chm 文件：

a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 1\Ex4\HelpFile\Output 文件夹。

b. 双击 test.chm 文件。

6. 浏览为你的应用程序生成的文档，然后关闭 test.chm。





## 模块 2

## 实验答案键：使用 C# 编程构造

### 内容：

- 练习 1：使用提高精度的方法计算平方根 2
- 练习 2：将整数数值数据转换为二进制 14
- 练习 3：乘以矩阵 22

## 实验 2：使用 C# 编程构造

### 练习 1：使用提高精度的方法计算平方根

### 任务 1：创建新的 WPF 应用程序项目

- 1. 以 Student 身份使用密码 Pa$$word 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。
- 3. 在 E:\Labfiles\Lab 2\Ex1\Starter 文件夹中使用 Windows Presentation Foundation (WPF) 应用程序模板创建名为 SquareRoots 的新项目：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
  - b. 在“新建项目”对话框中，在“项目类型”窗格中，展开“Visual C#”，然后单击“Windows”。
  - c. 在“模板”窗格中，单击“WPF 应用程序”。
  - d. 在对话框中为每个属性指定以下值，然后单击“确定”
    - 名称：SquareRoots
    - 位置：E:\Labfiles\Lab 2\Ex1\Starter
    - 解决方案名称：SquareRoots
    - 为解决方案创建目录：选择复选框。

### 任务 2：创建用户界面

- 1. 将 TextBox、Button 和两个 Label 控件添加到 MainWindow 窗口。将它们放在窗口中的任何位置：
  - a. 在“解决方案资源管理器”中，双击 MainWindow.xaml。
  - b. 单击“工具箱”选项卡。
  - c. 如果“工具箱”的“常用 WPF 控件”部分尚未打开，请将其展开。
  - d. 将 TextBox 控件拖到 MainWindow 窗口中的任何位置。
  - e. 单击“工具箱”选项卡。
  - f. 将 Button 控件拖到 MainWindow 窗口中的任何位置。
  - g. 单击“工具箱”选项卡。
  - h. 将 Label 控件拖到 MainWindow 窗口中的任何位置。
  - i. 单击“工具箱”选项卡。
  - j. 将 Label 控件拖到 MainWindow 窗口中的任何位置。

- 2. 使用“属性”窗口，使用以下表中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,12,0,0 |
| | Text | 0.00 |
| | VerticalAlignment | Top |
| | Width | 398 |
| Button | Name | calculateButton |
| | Content | 计算 |
| | Height | 23 |
| | HorizontalAlignment | Right |
| | Margin | 0,11,12,0 |
| | VerticalAlignment | Top |
| | Width | 75 |
| Label | Name | frameworkLabel |
| | Content | 0.00（使用 .NET Framework） |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,41,0,0 |
| | VerticalAlignment | Top |
| | Width | 479 |
| Label | Name | newtonLabel |
| | Content | 0.00（使用 Newton） |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,75,0,0 |
| | VerticalAlignment | Top |
| | Width | 479 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的文本 textBox1，然后将名称更改为 inputTextBox。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- g. 在 MainWindow 窗口中，单击其中一个 Label 控件。
- h. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- i. 在 MainWindow 窗口中，单击另一个 Label 控件。
- j. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_351_0.png)

### 任务 3：使用 .NET Framework 的 Math.Sqrt 方法计算平方根

- 1. 为按钮的 Click 事件创建事件处理程序：
  - 在 MainWindow 窗口中，单击 Button 控件。
  - 在“属性”窗口中，单击“事件”选项卡。
  - 在事件列表中，双击 Click 事件。
- 2. 在 calculateButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 double。将 double 值存储在名为 numberDouble 的变量中。使用 double 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示带有文本 "Please enter a double" 的消息框，然后执行 return 语句以退出方法：

注：可以使用 MessageBox.Show 方法在消息框中显示消息。

- 将以下代码示例中的代码添加到 calculateButton_Click 方法中。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;
    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }
}
```

- 3. 检查用户输入的值是否为正数。如果不是，则显示带有文本 "Please enter a positive number" 的消息框，然后从方法返回：

- 将以下代码示例中的语句添加到 calculateButton_Click 方法中，位于上一步添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }
}
```

- 4. 使用 Math.Sqrt 方法计算 numberDouble 变量中值的平方根。将结果存储在名为 squareRoot 的 double 变量中

- 将以下代码示例中的语句添加到 calculateButton_Click 方法中，位于上一步添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Use the .NET Framework Math.Sqrt method
    double squareRoot = Math.Sqrt(numberDouble);
}
```

- 5. 使用以下代码示例中显示的布局格式化 squareRoot 变量中的值，然后在 frameworkLabel Label 控件中显示它。

99.999（使用 .NET Framework）

使用 string.Format 方法格式化结果。设置 Label 控件的 Content 属性以显示格式化的结果：

- 将以下代码示例中的语句添加到 calculateButton_Click 方法中，位于上一步添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Format the result and display it
    frameworkLabel.Content = string.Format("{0} (Using the .NET Framework)", squareRoot);
}
```

此时，您的代码应类似于以下代码示例。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;
    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }

    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }
    // Use the .NET Framework Math.Sqrt method
    double squareRoot = Math.Sqrt(numberDouble);
    // Format the result and display it
    frameworkLabel.Content = string.Format("{0} (Using the .NET Framework)", squareRoot);
}
```

- 6. 生成并运行应用程序以测试代码。使用以下表中显示的测试值，然后验证是否正确计算和显示了平方根（为此测试忽略“Using Newton”标签）。

| 测试值 | 预期结果 |
|---|---|
| 25 | 5 |
| 625 | 25 |
| 0.00000001 | 0.0001 |
| -10 | 消息框显示消息 "Please enter a positive number" |
| Fred | 消息框显示消息 "Please enter a double" |
| 10 | 3.16227766016838 |
| 8.8 | 2.96647939483827 |
| 2.0 | 1.4142135623731 |
| 2 | 1.4142135623731 |

- a. 在“调试”菜单上，单击“开始调试”
- b. 在 TextBox 控件中输入表中“测试值”列的第一个值，然后单击“计算”。
- c. 验证结果是否与“预期结果”列中的文本匹配。





## 任务 4：使用牛顿法计算平方根

- d. 对表格中的每一行重复步骤 b 和 c。
- 7. 关闭应用程序并返回到 Visual Studio。

- 1. 在 calculateButton_Click 方法中，在你在上一个任务中添加的代码之后，创建一个名为 numberDecimal 的 decimal 变量。使用用户在 inputTextBox TextBox 控件中输入的数据初始化此变量，但将其转换为 decimal 类型（之前，你将其读取为 double）。如果用户输入的文本无效，则显示文本为“请输入一个十进制数”的消息框，然后执行 return 语句退出方法：

- 将以下代码示例中的代码添加到 calculateButton_Click 方法的末尾。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // ...
    // Newton's method for calculating square roots

    // Get user input as a decimal
    decimal numberDecimal;
    if (decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
    MessageBox.Show("Please enter a decimal");
    return;
    }
}
```

注意：此步骤是必要的，因为 decimal 和 double 类型具有不同的范围。用户输入的有效 double 数字可能超出 decimal 类型的范围。

- 2. 声明一个名为 delta 的 decimal 变量，并将其初始化为表达式 Math.Pow(10, -28) 的值。这是 decimal 类型支持的最小值，你将使用此值来确定使用牛顿法生成的答案是否足够准确。当两个连续估计值之间的差小于此值时，你将停止。

注意：Math.Pow 方法返回一个 double。你需要在将此值赋给 decimal 变量之前，使用 Convert.ToDecimal 方法将其转换为 decimal。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.
    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));
}
```

- 3. 声明另一个名为 guess 的 decimal 变量，并用平方根的初始猜测值对其进行初始化。这个初始猜测值应该是将 numberDecimal 中的值除以 2 的结果。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
}
```

- 4. 声明另一个名为 result 的 decimal 变量。你将使用此变量根据上一次迭代的值生成算法每次迭代的值。使用表达式 ((numberDecimal / guess) + guess) / 2 将 result 变量初始化为第一次迭代的值。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
}
```

- 5. 添加一个 while 循环来生成进一步改进的猜测值。while 循环体应将 result 赋给 guess，并使用表达式 ((numberDecimal / guess) + guess) / 2 为 result 生成一个新值。当 result 和 guess 之间的差小于或等于 delta 时，while 循环应终止。

注意：使用 Math.Abs 方法计算 result 和 guess 之间差值的绝对值。使用牛顿算法时，随着差值减小，两个变量之间的差可能会在正负值之间交替。因此，如果不使用 Math.Abs 方法，算法可能会在结果不准确的情况下提前终止。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;

        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }
}
```

- 6. 当 while 循环终止后，格式化并显示 result 变量中的值在 newtonLabel Label 控件中。以类似于上一个任务的方式格式化数据。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

你的完成代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox

    double numberDouble;

    if (double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }

    // Check that the user has entered a positive number

    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }

    // Use the .NET Framework Math.Sqrt method

    double squareRoot = Math.Sqrt(numberDouble);
    // Format the result and display it

    frameworkLabel.Content = string.Format("{0} (Using .NET Framework)", squareRoot);

    // Newton's method for calculating square roots
    // Get the user input as a decimal

    decimal numberDecimal;
    if (decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
        MessageBox.Show("Please enter a decimal");
        return;
    }

    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.

    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));

    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;

        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }

    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

## 任务 5：测试应用程序

- 1. 在调试模式下生成并运行应用程序以测试你的代码。使用下表中显示的测试值，并验证是否正确计算并显示了平方根。比较两个标签中的值，然后验证使用牛顿法计算的平方根比使用 Math.Sqrt 方法计算的平方根更准确。

| 测试值 | .NET Framework | 牛顿算法 |
| :--- | :--- | :--- |
| 25 | 5 | 5.000000000000000000000000 |
| 625 | 25 | 25.000000000000000000000000000 |
| 0.0000001 | 0.0001 | 0.0001000000000000000000000000 |
| 10 | 3.16227766016838 | 3.1622776601683793319988935444 |
| 8.8 | 2.96647939483827 | 2.9664793948382651794845589763 |
| 2.0 | 1.4142135623731 | 1.4142135623730950488016887242 |
| 2 | 1.4142135623731 | 1.4142135623730950488016887242 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表中“测试值”列的第一个值，然后单击“计算”。
- c. 对表中的每一行重复步骤 b。

- 2. 作为最终测试，尝试值 0.00000000000000000000000000000001（小数点后 27 个零）。你能解释结果吗？

- - 程序停止并报告 DivideByZeroException 未经处理。此异常发生是因为指定的值小于 decimal 类型允许的值范围，因此 guess 变量中的值为 0。你将在后续模块中学习如何捕获和处理异常。

- 3. 关闭应用程序并返回到 Visual Studio：

- - 在“调试”菜单上，单击“停止调试”。

## 练习 2：将整数数值数据转换为二进制

## 任务 1：创建新的 WPF 应用程序项目

- 在 E:\Labfiles\Lab 2\Ex2\Starter 文件夹中使用 WPF 应用程序模板创建名为 IntegerToBinary 的新项目：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
- b. 在“新建项目”对话框中，在“项目类型”窗格中，展开 Visual C#，然后单击 Windows。
- c. 在“模板”窗格中，单击 WPF 应用程序。
- d. 在对话框中为每个属性指定以下值，然后单击“确定”：

- - 名称：IntegerToBinary。
- - 位置：E:\Labfiles\Lab 2\Ex2\Starter
- - 解决方案名称：IntegerToBinary
- - 为解决方案创建目录：选择复选框。




## 任务 2：创建用户界面

- 1. 将 TextBox、Button 和 Label 控件添加到 MainWindow 窗口中。将它们放置在窗口中的任何位置。
- a. 在“解决方案资源管理器”中，双击 MainWindow.xaml。
- b. 单击“工具箱”选项卡。
- c. 如果“工具箱”的“常见 WPF 控件”部分尚未打开，请将其展开。
- d. 将 TextBox 控件拖到 MainWindow 窗口中的任何位置。
- e. 单击“工具箱”选项卡。
- f. 将 Button 控件拖到 MainWindow 窗口中的任何位置。
- g. 单击“工具箱”选项卡。
- h. 将 Label 控件拖到 MainWindow 窗口中的任何位置。

- 2. 使用“属性”窗口，根据下表中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| TextBox | Height | 28 |
| TextBox | HorizontalAlignment | Left |
| TextBox | Margin | 12,12,0,0 |
| TextBox | Text | 0 |
| TextBox | VerticalAlignment | Top |
| TextBox | Width | 120 |
| Button | Name | convertButton |
| Button | Content | Convert |
| Button | Height | 23 |
| Button | HorizontalAlignment | Left |
| Button | Margin | 138,12,0,0 |
| Button | VerticalAlignment | Top |
| Button | Width | 75 |
| Label | Name | binaryLabel |
| Label | Content | 0 |
| Label | Height | 28 |
| Label | HorizontalAlignment | Left |
| Label | Margin | 12,41,0,0 |
| Label | VerticalAlignment | Top |
| Label | Width | 120 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的文本 textBox1，然后将名称更改为 inputTextBox。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- g. 在 MainWindow 窗口中，单击其中一个 Label 控件。
- h. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- i. 在 MainWindow 窗口中，单击另一个 Label 控件。
- j. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_363_0.png)

## 任务 3：添加代码以生成整数值的二进制表示

- 1. 为按钮的 Click 事件创建事件处理程序：
- a. 在 MainWindow 窗口中，单击 Button 控件。
- b. 在“属性”窗口中，单击“事件”选项卡。
- c. 在事件列表中，双击 Click 事件。

- 2. 在 convertButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 int 类型。将输入值存储在名为 i 的变量中。使用 int 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本 "TextBox does not contain an integer" 的消息框，然后执行 return 语句退出方法：
- * 将以下代码示例中的代码添加到 convertButton_Click 方法中。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Get the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }
}
```

- 3. 检查用户输入的值不是负数（整数到二进制转换算法不适用于负数）。如果是负数，则显示包含文本“请输入正数或零”的消息框，然后从方法返回：
- * 将以下代码示例中的语句添加到 convertButton_Click 方法中，位于您在上一步中添加的代码之后。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }
}
```

- 4. 声明一个名为 remainder 的整数变量并将其初始化为零。您将使用此变量在算法的每次迭代中保存将 i 除以 2 后的余数。
- 您的代码应类似于以下代码示例。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;
}
```

- 5. 声明一个名为 binary 的 StringBuilder 变量并实例化它。您将使用此变量构造表示 i 作为二进制值的位字符串。

您的代码应类似于以下代码示例。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();
}
```

- 6. 添加一个 do 循环，执行以下任务：
- a. 计算将 i 除以 2 后的余数，然后将此值存储在 remainder 变量中。
- b. 将 i 除以 2。
- c. 将 remainder 的值作为前缀添加到 binary 变量正在构建的字符串的开头。

当 i 小于或等于零时终止 do 循环。

> 注意：要将数据作为前缀插入 StringBuilder 对象，请使用 StringBuilder 类的 Insert 方法，然后在位置 0 插入数据的值。

您的代码应类似于以下代码示例。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    } while (i > 0);
}
```

- 7. 在 binaryLabel Label 控件中显示 binary 变量的值。

> 注意：使用 ToString 方法检索 StringBuilder 对象构建的字符串。将 Label 控件的 Content 属性设置为显示此字符串。

您的代码应类似于以下代码示例。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

您的完成代码应类似于以下代码示例。

```csharp
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Get the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }

    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }

    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;

    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();

    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    while (i > 0);

    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

## 任务 4：测试应用程序

- 1. 在调试模式下生成并运行应用程序以测试您的代码。使用下表中显示的测试值，并验证二进制表示是否已生成并显示。

| 测试值 | 预期结果 |
| :--- | :--- |
| 0 | 0 |
| 1 | 1 |
| -1 | 消息框将显示消息“请输入正数或零” |
| 10.5 | 消息框将显示消息“TextBox 不包含整数” |
| Fred | 消息框将显示消息“TextBox 不包含整数” |
| 4 | 100 |
| 999 | 1111100111 |
| 65535 | 1111111111111111 |
| 65536 | 10000000000000000 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表中“测试值”列的第一个值，然后单击 Calculate。
- c. 验证结果是否与“预期结果”列中的文本匹配。
- d. 对表中的每一行重复步骤 b 和 c。

- 2. 关闭应用程序并返回到 Visual Studio：
- * 在“调试”菜单上，单击“停止调试”。




## 练习 3：矩阵乘法

### 任务 1：打开 MatrixMultiplication 项目并查看启动代码

- 1. 打开位于 E:\Labfiles\Lab 2\Ex3\Starter 文件夹中的 MatrixMultiplication 项目：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 2\Ex3\Starter 文件夹。
  - c. 单击 MatrixMultiplication.sln，然后单击“打开”。

- 2. 检查 MainWindow 窗口定义的用户界面：
  - * 在“解决方案资源管理器”中，双击 MainWindow.xaml。

用户界面包含三个 Grid 控件、三个 Combo Box 控件和一个 Button 控件。

当应用程序运行时，第一个 Grid 控件（标记为 Matrix 1）表示第一个矩阵，第二个 Grid 控件（标记为 Matrix 2）表示第二个矩阵。用户可以使用 ComboBox 控件指定矩阵的维度，然后在其中的每个单元格中输入数据。有几条规则管理要相乘的矩阵的兼容性，并且 Matrix 2 会根据 Matrix 1 中的列数自动配置为具有适当数量的行。

当用户单击 Calculate 按钮时，Matrix 1 和 Matrix 2 会相乘，结果显示在标记为 Result Matrix 的 Grid 控件中。结果的维度由 Matrix 1 和 Matrix 2 的形状决定。

以下屏幕截图显示了运行中的完成应用程序。用户已将一个 2x3 矩阵与一个 3x2 矩阵相乘，结果是一个 3x3 矩阵。

![](img/58e665958d3e4db56638a29e85f2aad9_369_0.png)

### 任务 2：定义矩阵数组并使用 Grid 控件中的数据填充它们

- 1. 在 Visual Studio 中，查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 MainWindow.xaml.cs 文件：
  - • 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

- 3. 在 MainWindow 类的顶部，删除注释 TODO Task 2 declare variables，然后添加声明名为 matrix1、matrix2 和 result 的三个二维数组的语句。这些数组中元素的类型应为 double，但应省略每个维度的大小，因为数组将根据用户提供的输入动态调整大小。第一个维度将设置为列数，第二个维度将设置为行数。

您的代码应类似于以下代码示例。

```
public partial class MainWindow : Window
{
    // Declare three arrays of doubles to hold the 3 matrices:
    // The two input matrices and the result matrix
    double[,] matrix1;
    double[,] matrix2;
    double[,] result;
    ...
}
```

- 4. 在任务列表中，双击任务 TODO Task 2 Copy data from input Grids。此任务位于 buttonCalculate_Click 方法中。

- 5. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 2 Copy data from input Grids。添加两条调用 getValuesFromGrid 方法的语句。此方法（在启动代码中提供）期望一个 Grid 控件的名称和一个要用该 Grid 控件中的数据填充的数组的名称。在第一条语句中，指定该方法应使用 grid1 中的数据填充 matrix1。在第二条语句中，指定该方法应使用 grid2 中的数据填充 matrix2。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    // Retrieve the contents of the first two grids
    // into the first two matrices
    getValuesFromGrid(grid1, matrix1);
    getValuesFromGrid(grid2, matrix2);
    ...
}
```

- 6. 删除注释 TODO Task 2 Get the matrix dimensions。声明四个名为 m1columns、m2rows、m1rows 和 m2columns 的整数变量。使用数组第一个维度的 GetLength 方法，用 matrix1 数组中的列数初始化 m1columns 和 m2rows（这也与 matrix2 数组中的行数相同）。使用数组第二个维度的 GetLength 方法，用 matrix1 数组中的行数初始化 m1rows。用 matrix2 数组中的列数初始化 m2columns。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Discover the dimensions of the input matrices
    // (Remember that the number of columns in the first matrix will
    // always be the same as the number of rows in the second matrix)
    int m1columns = m2rows = matrix1.GetLength(0);
    int m1rows = matrix1.GetLength(1);
    int m2columns = matrix2.GetLength(0);
    ...
}
```

### 任务 3：相乘两个输入矩阵并计算结果

- 1. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 3 Calculate the result。定义一个 for 循环，遍历 matrix1 数组中的所有行。数组的维度是整数，因此请使用名为 row 的整数变量作为此 for 循环中的控制变量。保留 for 循环体为空；您将在下一步向此循环添加代码。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
    }
    ...
}
```

- 2. 在 for 循环体中，添加一个嵌套 for 循环，遍历 matrix2 数组中的所有列。使用名为 column 的整数变量作为此 for 循环中的控制变量。保留此 for 循环体为空。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...

    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
        }
    }
    ...
}
```

- 3. **result** 数组中每个单元格的内容是通过将 **matrix1** 中由 row 变量标识的行中的每个项与 **matrix2** 中由 column 变量标识的列中的每个项的乘积相加来计算的。您需要另一个循环来执行此计算，以及一个变量来在循环计算时存储结果。

在内部 **for** 循环中，声明一个名为 accumulator 的 double 变量，然后将其初始化为零。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...

    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
        }
    }
    ...
}
```

- 4. 在 accumulator 变量声明之后，添加另一个嵌套 **for** 循环。此循环应遍历 **matrix1** 数组中当前行的所有列。使用名为 cell 的整数变量作为此 **for** 循环中的控制变量。保留此 **for** 循环体为空。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            // Iterate over the rows in the column in matrix2
            for (int cell = 0; cell < m1columns; cell++)
            {
            }
        }
    }
    ...
}
```

- 5. 在此 `for` 循环体中，将 `matrix1[cell, row]` 中的值与 `matrix2[column, cell]` 中的值相乘，然后将结果添加到 accumulator。

您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;

            // Iterate over the columns in the row in matrix1
            // Iterate over the rows in the column in matrix2
            for (int cell = 0; cell < m1columns; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                accumulator +=
                    matrix1[cell, row] * matrix2[column, cell];
            }
        }
    }
    ...
}





- 6. 在最内层 **for** 循环的右花括号之后，将 accumulator 中的值存储到结果数组中。该值应存储在 column 和 row 变量所标识的单元格中。

- 你的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < mRows; row++)
    {
        for (int column = 0; column < mColumns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;

            // Iterate over the columns in the row in matrix1
            for (int cell = 0; cell < mColumns_m2rows; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                matrix1[cell, row] * matrix2[column, cell];
            }
            result[column, row] = accumulator;
        }
    }
    ...
}
```

## 任务 4：显示结果并测试应用程序

- 1. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 4 Display the result。入门代码包含一个名为 initializeGrid 的方法，该方法在 WPF 窗口的 Grid 控件中显示数组的内容。添加一条调用此方法的语句。指定该方法应使用 grid3 Grid 控件显示 result 数组的内容。

- 你的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the results of your calculation in the third Grid
    //initializeGrid(grid3, result);
}
```

- 2. 生成解决方案并更正任何错误：
- * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 3. 在调试模式下运行应用程序：
- * 在“调试”菜单上，单击“开始调试”

- 4. 在 MainWindow 窗口中，将矩阵 1 定义为 3x2 矩阵，将矩阵 2 定义为 3x3 矩阵。

> 注意：矩阵 2 矩阵的行数由矩阵 1 矩阵的列数决定。

- a. 在第一个 ComboBox 控件中，选择矩阵 1：3 列。
- b. 在第二个 ComboBox 控件中，选择矩阵 1：2 行。
- c. 在第三个 ComboBox 控件中，选择矩阵 2：3 列。

- 5. 按以下表格所示指定矩阵中单元格的值。

| 矩阵 1 | | |
|---|---|---|
| 1 | 5 | -9 |
| 3 | -7 | 11 |

| 矩阵 2 | | |
|---|---|---|
| 2 | -8 | 14 |
| 4 | -10 | 16 |
| 6 | -12 | 18 |

- 6. 单击“计算”。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
| --- | --- | --- |
| -32 | 50 | -68 |
| 44 | -86 | 128 |

- 7. 按以下表格所示更改矩阵 2 中的数据。

| 矩阵 2 | | |
| --- | --- | --- |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 1 |

- 8. 单击“计算”。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
| --- | --- | --- |
| 1 | 5 | -9 |
| 3 | -7 | 11 |

矩阵 2 是单位矩阵的示例。当将矩阵与单位矩阵相乘时，结果与原始矩阵定义的数据相同（这相当于在常规算术中将值乘以 1）。在此示例中，结果矩阵中的值与矩阵 1 中的值相同。

- 9. 再次按以下表格所示更改矩阵 2 中的数据。

| 矩阵 2 | | |
| --- | --- | --- |
| -1 | 0 | 0 |
| 0 | -1 | 0 |
| 0 | 0 | -1 |

- 10. 单击“计算”。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
|---|---|---|
| -1 | -5 | 9 |
| -3 | 7 | -11 |

这一次，结果中的值与矩阵 1 中的值相同，只是每个元素的符号都反转了（矩阵 2 相当于常规算术中的 -1）。

- 11. 关闭 MainWindow 窗口。

- 12. 关闭 Visual Studio：
- • 在“文件”菜单上，单击“退出”。

## 模块 3

## 实验室答案：声明和调用方法

## 内容：

- - 练习 1：使用欧几里得算法计算两个整数的最大公约数 2
- - 练习 2：计算三个、四个或五个整数的最大公约数 8
- - 练习 3：比较两种算法的效率 16
- - 练习 4：以图形方式显示结果 27
- - 练习 5：求解联立方程（可选） 31

## 实验室 3：声明和调用方法

### 练习 1：使用欧几里得算法计算两个整数的最大公约数

### 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft® Visual Studio® 2010：
- • 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。

- 3. 从 E:\Labfiles\Lab 3\Snippets 文件夹导入代码片段：
- a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
- b. 在“代码片段管理器”对话框中，单击“添加”。
- c. 在“代码片段目录”对话框中，移到 E:\Labfiles \Lab 3\Snippets 文件夹，然后单击“选择文件夹”。
- d. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 打开 E:\Labfiles\Lab 3\Ex1\Starter 文件夹中的 Euclid 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex1 \Starter 文件夹，单击 Euclid.sln，然后单击“打开”。

### 任务 2：实现欧几里得算法

- 1. 查看任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 使用“任务列表”窗口导航到 TODO 练习 1，任务 2 任务。

此任务位于 GCDAlgorithms.cs 文件中：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
- c. 在“任务列表”窗口中，双击 TODO 练习 1，任务 2。

- 3. 在 GCDAlgorithms 类中，删除 TODO 练习 1，任务 2 注释，并声明一个名为 FindGCDEuclid 的公共静态方法。该方法应接受名为 a 和 b 的两个整数参数，并返回一个整数值。

你的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
    }
}
...
```

- 4. 在 FindGCDEuclid 方法中，添加代码，使用欧几里得算法计算并返回参数 a 和 b 指定的值的最大公约数 (GCD)。

欧几里得算法的工作原理如下：

- a. 如果 a 为零，则 a 和 b 的最大公约数为 b。
- b. 否则，当 a 大于 b 时，反复从 a 中减去 a，或者当 b 大于 a 时，从 b 中减去 a，直到 b 为零。
- c. 两个原始参数的最大公约数是 a 中的新值。

你的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
        if (a == 0) return b;
        while (b != 0)
        {
        if (a > b)
        {
    a = a - b;
}
else
{
    b = b - a;
}
}
return a;
}
...
```

### 任务 3：测试 FindGCDEuclid 方法

- 1. 使用“任务列表”窗口导航到 TODO 练习 1，任务 3 任务。

此任务位于 MainWindow.xaml.cs 文件中。这是用于测试 FindGCDEuclid 方法并显示结果的 Windows® Presentation Foundation (WPF) 窗口的代码隐藏文件。

- * 在“任务列表”窗口中，双击 TODO 练习 1，任务 3。

- 2. 删除 TODO 练习 1，任务 3 注释，添加代码以调用 GCDAlgorithms 类的静态 FindGCDEuclid 方法，并在 resultEuclid 标签控件中显示结果。在方法调用中，使用 firstNumber 和 secondNumber 变量作为参数（这些变量包含用户在 WPF 窗口中输入的值）。最后，结果应按以下代码示例所示格式化。

> 提示：设置标签控件的 Content 属性以在标签中显示数据。使用 String.Format 方法创建格式化字符串。

你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid for two integers
{

```




```
// Invoke the FindGCD method and display the result
this.resultEuclid.Content =
String.Format("Euclid: {0}",
GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber));
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序的 MainWindow 窗口中，在第一个文本框中键入 2806

- 6. 在第二个文本框中键入 345，然后单击“查找 GCD (2 个整数)”。应显示结果 23，如下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_382_0.png)

| 欧几里得 | 斯坦 | 方向 |
| :--- | :--- | :--- |
| 红色 | 红色 | 垂直 |
| 绿色 | 绿色 | 水平 |
| 蓝色 | 蓝色 | |
| 黑色 | 黑色 | |

| 第一个数字 | 第二个数字 | 结果 |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 0 | 10 | 10 |
| 25 | 10 | 5 |
| 25 | 100 | 25 |
| 26 | 100 | 2 |
| 27 | 100 | 1 |

- 8. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 任务 4：为 FindGCDEuclid 方法创建单元测试

- 1. 打开 GCDAlgorithms.cs 文件：
  - 在“解决方案资源管理器”中，双击 GCDAlgorithms.cs。

- 2. 在 GCDAlgorithms 类中，为 FindGCDEuclid 方法创建单元测试。创建一个名为 GCD Test Project 的新测试项目来保存单元测试：
  - a. 在 GCDAlgorithms 类中，右键单击 FindGCDEuclid 方法，然后单击“创建单元测试”。
  - b. 在“创建单元测试”对话框中，确保已选中 FindGCDEuclid(System.Int32, System.Int32) 复选框，确保输出项目设置为“创建新的 Visual C# 测试项目”，然后单击“确定”。
  - c. 在“新建测试项目”对话框中，在“为新项目输入名称”中键入 GCD Test Project，然后单击“创建”。
  - d. 如果显示“你已对测试所做更改”对话框，请单击“确定”。
  - e. 在“添加 InternalsVisibleTo 特性”对话框中，单击“是”。

- 3. 在 GCD Test Project 项目的 GCDAlgorithmsTest.cs 文件中，查找 FindGCDEuclidTest 方法：
  - 在“代码编辑器”窗口的 GCDAlgorithmsTest 类中，查找 FindGCDEuclidTest 方法。

- 4. 在 FindGCDEuclidTest 方法中，将 a 变量设置为 2806，将 b 变量设置为 345，将 expected 变量设置为 23，然后删除 Assert.Inconclusive 方法调用。

代码应类似于以下代码示例。

```csharp
...
[TestMethod()]
public void FindGCDEuclidTest()
{
    int a = 2806; // TODO: Initialize to an appropriate value
    int b = 345; // TODO: Initialize to an appropriate value
    int expected = 23; // TODO: Initialize to an appropriate value
    int actual;
    actual = GCDAlgorithms.FindGCDEuclid(a, b);
    Assert.AreEqual(expected, actual);
}
...
```

- 5. 打开“测试视图”窗口，如果未列出单元测试，请刷新显示：
  - a. 在“测试”菜单上，指向“窗口”，然后单击“测试视图”。
  - b. 如果出现“你已对测试所做更改”对话框，请单击“确定”。
  - c. 在“测试视图”窗口中，单击“刷新”按钮。

- 6. 运行 FindGCDEuclidTest 测试并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，右键单击 FindGCDEuclidTest，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证 FindGCDEuclidTest 测试是否已通过。

## 练习 2：计算三个、四个或五个整数的最大公约数

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 3\Ex2\Starter 文件夹中的 Euclid 解决方案。
  此解决方案包含练习 1 中代码的已完成副本：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，转到 E:\Labfiles\Lab 3\Ex2\Starter 文件夹，单击 Euclid.sln，然后单击“打开”。

### 任务 2：向 GCDAlgorithms 类添加重载方法

- 1. 在 Visual Studio 中，查看任务列表：
  - a. 如果任务列表不可见，请在“视图”菜单上单击“任务列表”。
  - b. 如果任务列表显示用户任务，请在下拉列表框中单击“注释”。

- 2. 使用任务列表窗口导航到 TODO Exercise 2, Task 2 任务：
  - 在任务列表窗口中，双击 TODO Exercise 2, Task 2。

- 3. 在 GCDAlgorithms 类中，删除 TODO Exercise 2, Task 2 注释，然后声明 FindGCDEuclid 方法的重载版本。该方法应接受名为 a、b 和 c 的三个整数参数，并返回整数值。

代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
   ...
   public static int FindGCDEuclid(int a, int b, int c)
   {
   }
}
...
```

- 4. 在新方法中，添加使用原始 FindGCDEuclid 方法查找参数 a 和 b 的最大公约数的代码。将结果存储在名为 d 的新变量中。代码应类似于以下代码示例。

```
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
    ...
}
```

- 5. 向原始 FindGCDEuclid 方法添加第二次调用，以查找变量 d 和参数 c 的最大公约数。将结果存储在名为 e 的新变量中。代码应类似于以下代码示例。

```
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
    int e = FindGCDEuclid(d, c);
    ...
}
```

- 6. 添加代码以从 FindGCDEuclid 方法返回参数 e。代码应类似于以下代码示例。

```
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
    int e = FindGCDEuclid(d, c);
    return e;
    ...
}
```

- 7. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c 和 d 的四个整数参数，并返回整数值。使用其他 FindGCDEuclid 方法重载查找这些参数的最大公约数并返回结果。代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c, int d)
{
    int e = FindGCDEuclid(a, b, c);
    int f = FindGCDEuclid(e, d);
    return f;
}
...
```

- 8. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c、d 和 e 的五个整数参数，并返回整数值。使用其他 FindGCDEuclid 方法重载查找这些参数的最大公约数并返回结果。

代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c, int d, int e)
{
    int f = FindGCDEuclid(a, b, c, d);
    int g = FindGCDEuclid(f, e);
    return g;
}
...
```

此任务结束时，GCDAlgorithms 类应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    ...
    // TODO Exercise 2, Task 2
    // Add overloaded methods for 3,4, and 5 integers
    public static int FindGCDEuclid(int a, int b, int c)
    {
        int d = FindGCDEuclid(a, b);
        int e = FindGCDEuclid(d, c);
        return e;
    }

    public static int FindGCDEuclid(int a, int b, int c, int d)
    {
        int e = FindGCDEuclid(a, b, c);
        int f = FindGCDEuclid(e, d);
        return f;
    }
    public static int FindGCDEuclid(int a, int b, int c, int d, int e)
{
    int f = FindGCDEuclid(a, b, c, d);
    int g = FindGCDEuclid(f, e);
    return g;
}
...
```

### 任务 3：测试重载方法

- 1. 使用任务列表窗口导航到 TODO Exercise 2, Task 3 任务。

此任务位于可用于测试代码的 WPF 窗口代码中：

- 在任务列表窗口中，双击 TODO Exercise 2, Task 3。

- 2. 删除 TODO Exercise 2, Task 3 注释，找到 else if (sender == findGCD3) 块，并按如下方式修改设置 resultEuclid 标签的 Content 属性为“N/A”的语句：
  - a. 调用接受三个参数的 FindGCDEuclid 重载，并将变量 firstNumber、secondNumber 和 thirdNumber 作为参数传递。
  - b. 在 resultEuclid 标签控件中显示结果。结果应按以下代码示例所示格式化。

# 欧几里得：结果

代码应类似于以下代码示例。

```
else if (sender == findGCD3) // Euclid for three integers
{
    this.resultEuclid.Content =
    String.Format("Euclid = {0}",
    GCDAlgorithms.FindGCDEuclid(
    firstNumber,
    secondNumber,
    thirdNumber));
    this.resultStein.Content = "N/A";
}
...
```





3. 找到 else if (sender == findGCD3) 块、else if (sender == findGCD4) 块和 else if (sender == findGCD5) 块，并修改设置 resultEuclid 标签的 Content 属性为 'N/A' 的语句。使用 firstNumber、secondNumber、thirdNumber、fourthNumber 和 fifthNumber 变量作为参数调用相应的 FindGCDEuclid 重载。在 resultEuclid 标签控件中显示结果。你的代码应类似于以下代码示例。

```
private void FindGCD_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 2, Task 3
    // Call the overloaded methods for 3, 4 and 5 integers
    else if (sender == findGCD3) // Euclid for three integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber), thirdNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD4) // Euclid for four integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber, thirdNumber), fourthNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD5) // Euclid for five integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber,
            thirdNumber, fourthNumber, fifthNumber));
        this.resultStein.Content = "N/A";
    }
    ...
}
```

4. 生成解决方案并更正任何错误：
   - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

5. 运行 GreatestCommonDivisor 应用程序：
   - 在“调试”菜单上，单击“开始调试”。

6. 在 GreatestCommonDivisor 应用程序的 MainWindow 窗口中，键入值 7396 1978 1204 430 258，然后单击“查找 GCD (5 个整数)”。验证是否显示结果 86。

7. 使用窗口计算以下表中指定值的 GCD，并验证显示的结果是否与表中的结果匹配。

| 第一个数字 | 第二个数字 | 第三个数字 | 第四个数字 | 第五个数字 | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2806 | 345 | 0 | 0 | 0 | 23 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 12 | 24 | 36 | 48 | 60 | 12 |
| 13 | 24 | 36 | 48 | 60 | 1 |
| 14 | 24 | 36 | 48 | 60 | 2 |
| 15 | 24 | 36 | 48 | 60 | 3 |
| 16 | 24 | 36 | 48 | 60 | 4 |
| 0 | 24 | 36 | 48 | 60 | 12 |

8. 关闭 GreatestCommonDivisor 应用程序：
   - 在“调试”菜单上，单击“停止调试”。

## Task 4: 为重载方法创建单元测试

1. 在 Visual Studio 中，查看任务列表：
   - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   - 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

2. 使用任务列表窗口导航到 TODO Exercise 2, Task 4 任务：
   - 在任务列表窗口中，双击 TODO Exercise 2, Task 4。

3. 删除 TODO Exercise 2, Task 4 注释并添加名为 FindGCDEuclidTest1 的测试方法。

你的代码应类似于以下代码示例。

```
...
[TestMethod()]
public void FindGCDEuclidTest1()
{
}
...
```

4. 在 FindGCDEuclidTest1 方法中，声明名为 a、b、c 和 expected 的四个变量，并分别为它们赋值 7396、1978、1204 和 86。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
}
```

5. 声明名为 actual 的变量，并为其赋值为对 FindGCDEuclid 方法调用的结果。使用变量 a、b 和 c 作为参数。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
}
```

6. 调用 Assert 类的 AreEqual 静态方法，并将 expected 和 actual 变量作为参数传递。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
    Assert.AreEqual(expected, actual);
}
```

7. 重复步骤 4–6 以创建另外两个测试方法来测试其他 FindGCDEuclid 方法重载。创建名为 FindGCDEuclidTest2 和 FindGCDEuclidTest3 的测试方法。对 FindGCDEuclidTest2 方法使用值 7396、1978、1204 和 430，对 FindGCDEuclidTest3 方法使用值 7396、1978、1204、430 和 258。两种情况下结果应为 86。

你的代码应类似于以下代码示例。

```
...
[TestClass()]
public class GCDAlgorithmsTest
{
    ...
    // Add unit tests for the new methods

    [TestMethod()]
    public void FindGCDEuclidTest1()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
        Assert.AreEqual(expected, actual);
    }

    [TestMethod()]
    public void FindGCDEuclidTest2()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int d = 430;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c, d);
        Assert.AreEqual(expected, actual);
    }

    [TestMethod()]
    public void FindGCDEuclidTest3()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int d = 430;
        int e = 258;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c, d, e);
        Assert.AreEqual(expected, actual);
    }
}
...
```

8. 打开测试视图窗口，如果未列出单元测试，请刷新显示：
   - 在“测试”菜单上，指向“窗口”，然后单击“测试视图”。
   - 在测试视图窗口中，单击“刷新”按钮。

9. 运行 FindGCDEuclidTest、FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 测试并验证测试是否成功运行：
   - 在测试视图窗口中，选择 FindGCDEuclidTest、FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 测试，右键单击，然后单击“运行选定内容”。
   - 在测试结果窗口中，验证测试是否通过。

## Exercise 3: 比较两种算法的效率

### Task 1: 打开启动项目

- 在 E:\Labfiles\Lab 3\Ex3\Starter 文件夹中打开 Stein 解决方案。

此解决方案包含练习 2 中代码的已完成副本：
- 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 3\Ex3\Starter 文件夹，单击 Stein.sln，然后单击“打开”。

### Task 2: 实现 Stein 算法。

1. 打开 GCDAlgorithms.cs 文件：
   - 在解决方案资源管理器中，双击 GCDAlgorithms.cs。

2. 在 GCDAlgorithms 类的末尾，删除 TODO 注释并声明名为 FindGCDStein 的公共静态方法。该方法应接受名为 u 和 v 的两个整数值，并返回一个整数值。你的代码应类似于以下代码示例。

```
static class GCDAlgorithms
{
    ...
    public static int FindGCDStein(int u, int v)
    {
    }
}
...
```

3. 在 FindGCDStein 方法中，添加以下代码示例中的代码，该代码使用 Stein 算法计算并返回参数 u 和 v 指定的值的最大公约数。你可以手动键入此代码，或使用 Mod03Stein 代码片段。

> 注：出于此练习的目的，您无需理解此代码。但是，如果您有时间，可能希望将此方法与练习场景中描述的算法进行比较。请注意，此代码使用左移 (<<) 和右移 (>>) 运算符来执行乘以 2 和除以 2 的快速操作。如果将整数值左移一位，结果与将整数值乘以 2 相同。同样，如果将整数值右移一位，结果与将整数值除以 2 相同。此外，| 运算符在两个整数值之间执行按位 OR 操作。因此，如果 u 或 v 中有一个为零，表达式 u | v 是返回非零变量值（如果两者都为零则返回零）的快速方法。同样，& 运算符执行按位 AND 操作，因此表达式 u & 1 是确定 u 的值是奇数还是偶数的快速方法。

```
static public int FindGCDStein(int u, int v)
```



```
{
    int k;

    // Step 1.
    // gcd(0, v) = v, because everything divides zero,
    // and v is the largest number that divides v.
    // Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
    // defined, but it is convenient to set gcd(0, 0) = 0.
    if (u == 0 || v == 0)
        return u | v;

    // Step 2.
    // If u and v are both even, then gcd(u, v) = 2·gcd(u/2, v/2),
    // because 2 is a common divisor.
    for (k = 0; ((u | v) & 1) == 0; ++k)
    {
        u >>= 1;
        v >>= 1;
    }

    // Step 3.
    // If u is even and v is odd, then gcd(u, v) = gcd(u/2, v),
    // because 2 is not a common divisor.
    // Similarly, if u is odd and v is even,
    // then gcd(u, v) = gcd(u, v/2).
    while ((u & 1) == 0)
        u >>= 1;

    // Step 4.
    // If u and v are both odd, and u >= v,
    // then gcd(u, v) = gcd((u - v)/2, v).
    // If both are odd and u < v, then gcd(u, v) = gcd((v - u)/2, u).
    // These are combinations of one step of the simple
    // Euclidean algorithm with subtraction
    // which uses subtraction at each step, and an application
    // of step 3 above.
    // The division by 2 results in an integer because the
    // difference of two odd numbers is even.
    do
    {
        while ((v & 1) == 0)   // Loop x
            v >>= 1;

        // Now u and v are both odd, so diff(u, v) is even.
        // Let u = min(u, v), v = diff(u, v)/2.
        if (u < v)
        {
            v -= u;
            v >>= 1;
        }
        else
        {
            int diff = u - v;
            u = v;
            v = diff;
        }
        v >>= 1;
    } while (v != 0);
    u <<= k;
    return u;
}
```

## 任务 3：测试 FindGCDStein 方法

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在解决方案资源管理器中，双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类中，在 FindGCD_Click 方法中，找到 TODO Exercise 3, Task 2 注释。删除此注释，并使用变量 firstNumber 和 secondNumber 作为参数调用 FindGCDStein 方法的代码，替换设置 resultStein 标签 Content 属性的语句。在 resultStein 标签控件中显示结果。结果应按以下代码示例所示格式化。

Stein: result

你的代码应类似于以下代码示例。

```
if (sender == findGCD) // Euclid for two integers
{
    // Do the calculations

    this.resultEuclid.Content =
        String.Format("Euclid: {0}",
        GCDAlgorithms.FindGCD_Euclid(firstNumber, secondNumber));
    // Call the method that implements Stein's algorithm and display
    // the results
    this.resultStein.Content =
        String.Format("Stein: {0}",
        GCDAlgorithms.FindGCDStein(firstNumber, secondNumber)); ... }
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。验证两个标签中是否显示值 4。

- 6. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

- 7. 打开 GCDAlgorithmsTest.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithmsTest.cs。

- 8. 在 GCDAlgorithmsTest 类的末尾，找到 TODO Exercise 3, Task 2 注释，删除该注释，然后添加一个名为 FindGCDSteinTest 的测试方法。你的代码应类似于以下代码示例。

```
... [TestMethod()] public void FindGCDSteinTest() { ... }
```

- 9. 在 FindGCDSteinTest 方法中，声明三个名为 u、v 和 expected 的变量，并分别为它们赋值 298467352、569484 和 4。你的代码应类似于以下代码示例。

```
[TestMethod()] public void FindGCDSteinTest() { int u = 298467352; int v = 569484;
int expected = 4;
}
```

- 10. 声明一个名为 actual 的变量，并将其赋值为对 FindGCDStein 方法调用的结果。使用变量 u 和 v 作为参数。
你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{
 int u = 298467352;
 int v = 569484;
 int expected = 4;
 int actual = GCDAlgorithms.FindGCDStein(u, v);
}
```

- 11. 调用 Assert 类的静态 AreEqual 方法，并将 expected 和 actual 变量作为参数传递。
你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{
 int u = 298467352;
 int v = 569484;
 int expected = 4;
 int actual = GCDAlgorithms.FindGCDStein(u, v);
 Assert.AreEqual(expected, actual);
}
```

- 12. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 在“测试视图”窗口中，单击“刷新”按钮。

- 13. 运行 FindGCDSteinTest 测试，并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，右键单击 FindGCDSteinTest 测试，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## 任务 4：添加代码以测试算法的性能

- 1. 打开 GCDAlgorithms.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithms.cs。

- 2. 在 GCDAlgorithms 类中，找到接受两个参数的 FindGCDEuclid 方法，并修改方法签名以接受名为 time 的 long 类型 out 参数。

你的代码应类似于以下代码示例。

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
}
...
```

- 3. 在 FindGCDEuclid 方法开始处，添加代码将 time 参数初始化为零，创建名为 sw 的新 Stopwatch 对象，并启动秒表。

Stopwatch 类适用于计时代码。Start 方法启动内部计时器。随后，可以使用 Stop 方法停止计时器，并通过查询 ElapsedMilliseconds 或 ElapsedTicks 属性来确定启动和停止计时器之间的间隔时间。

你的代码应类似于以下代码示例。

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
    time = 0;
    Stopwatch sw = new Stopwatch();
    sw.Start();
    ...
}
...
```

- 4. 在 FindGCDEuclid 方法末尾，在 return 语句之前，添加代码停止 Stopwatch 对象，并将 time 参数设置为 Stopwatch 对象的经过滴答数。

你的代码应类似于以下代码示例。

```
static public int FindGCDEuclid(int a, int b, out long time)
{
    time = 0;
    Stopwatch sw = new Stopwatch();
    sw.Start();
    ...
    sw.Stop();
    time = sw.ElapsedTicks;
    return a;
}
...
```

- 5. 注释掉其他 FindGCDEuclid 方法重载。

- 6. 修改 FindGCDStein 方法以包含 time 输出参数，并添加代码记录每个方法运行所需的时间。请注意，FindGCDStein 方法包含两个 return 语句，应在每个 return 语句之前记录时间。

你的代码应类似于以下代码示例。

```
static public int FindGCDStein(int u, int v, out long time)
{
    time = 0;
    Stopwatch sw = new Stopwatch();
    sw.Start();
    int k;
    // Step 1.
    // gcd(0, v) = v, because everything divides zero, and
    // v is the largest number that divides v.
    // Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
    // defined, but it is convenient to set gcd(0, 0) = 0.
    if (u == 0 || v == 0)
    {
        sw.Stop();
        time = sw.ElapsedTicks;
        return u | v;
    }
    ...
    sw.Stop();
    time = sw.ElapsedTicks;
    return u;
}
...
```





- 7. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 8. 在 FindGCD_Click 方法中，修改对 FindGCDEuclid 方法和 FindGCDStein 方法的每个调用，以使用更新的方法签名，如下所示：
  - a. 对于调用欧几里得算法，创建一个名为 timeEuclid 的 long 变量。
  - b. 对于调用 Stein 算法，创建一个名为 timeStein 的 long 变量。
  - c. 按以下代码示例所示格式化标签中显示的结果。

```
[Euclid]
Euclid: result, Time (ticks): result
[Stein]
Stein: result, Time (ticks): result
```

你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    long timeEuclid;
    long timeStein;

    // Do the calculations
    this.resultEuclid.Content =
        String.Format("Euclid: {0}, Time (ticks): {1}",
        GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber,
        out timeEuclid), timeEuclid);
    this.resultStein.Content = String.Format("Stein: {0}, Time
    (ticks): {1}", GCDAlgorithms.FindGCDStein(firstNumber,
    secondNumber, out timeStein), timeStein);
}
```

- 9. 注释掉调用 FindGCDEuclid 方法重载版本的代码。

你的代码应类似于以下代码示例。

```
...
else if (sender == findGCD3) // Euclid for three integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCDEuclid(firstNumber,
// secondNumber, thirdNumber});
}
else if (sender == findGCD4) // Euclid for four integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    //     GCDAlgorithms.FindGCD4Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber));
    this.resultStein.Content = "N/A";
}
else if (sender == findGCD5) // Euclid for five integers
{
    // this.resultEuclid.Content = String.Format("Euclid: {0}",
    //     GCDAlgorithms.FindGCD4Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber, fifthNumber));
    this.resultStein.Content = "N/A";
}
...
```

- 10. 打开 GCDAlgorithmsTest.cs 文件：
  - 在“解决方案资源管理器”中，双击 GCDAlgorithmsTest.cs。

- 11. 修改 FindGCD4EuclidTest 和 FindGCDSteinTest 方法以使用新的方法签名。注释掉 FindGCD4EuclidTest1、FindGCD4EuclidTest2 和 FindGCD4EuclidTest3 方法

你的代码应类似于以下代码示例。

```
[TestClass()]
public class GCDAlgorithmsTest
{
    ...
    [TestMethod()]
    public void FindGCD4EuclidTest()
    {
        int a = 298467352;
        int b = 569484;
        long time;
        int expected = 4;
        int actual;
        actual = GCDAlgorithms.FindGCD4Euclid(a, b, out time);
        Assert.AreEqual(expected, actual);
    }
...
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    long time;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v, out time);
    Assert.AreEqual(expected, actual);
}
}
```

- 12. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 13. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 14. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD (2 个整数)”。应显示结果 4。欧几里得算法报告的时间应大约是 Stein 算法时间的三倍。

> **注意：** 两个值之间的差异越大，Stein 算法相对于欧几里得算法就越高效。如果有时间，请尝试使用不同的值进行实验。

- 15. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

- 16. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 在“测试视图”窗口中，单击“刷新”按钮。

- 17. 运行 FindGCDEuclidTest 和 FindGCDSteinTest 方法并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，选择 FindGCDEuclidTest 和 FindGCDSteinTest 测试，右键单击，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## 练习 4：以图形方式显示结果

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 3\Ex4\Starter 文件夹中的 Charting 解决方案。

此解决方案包含练习 3 中代码的已完成副本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 3\Ex4\Starter 文件夹，单击 Charting.sln，然后单击“打开”。

### 任务 2：以图形方式显示算法计时

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 2. 在 FindGCD_Click 方法中，找到“调用 DrawGraph”注释，并添加对 DrawGraph 方法的调用，使用 timeEuclid 和 timeStein 变量作为参数。

你的代码应类似于以下代码示例。

```
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...
    DrawGraph(timeEuclid, timeStein);
}
...
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 **查找 GCD (2 个整数)**。应显示结果 4。两种算法报告的时间应以窗口中的简单条形图表示。

- 6. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

### 任务 3：修改 DrawGraph 方法

- 1. 在 MainWindow 类中，找到 DrawGraph 方法并添加以下三个可选参数：
  - a. 一个名为 orientation 的参数，类型为 Orientation，默认值为 Orientation.Horizontal。
  - b. 一个名为 colorEuclid 的参数，类型为 string，默认值为 "Red"。
  - c. 一个名为 colorStein 的参数，类型为 string，默认值为 "Blue"。

你的代码应类似于以下代码示例。

```
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
}
```

- 2. 在 DrawGraph 方法中，找到“使用可选 orientation 参数”注释，并删除 orientation 变量的现有声明。

- 3. 找到“使用可选颜色参数”注释，并修改 bEuclid 和 bStein 变量的赋值，以使用方法签名中的可选参数。为此，您需要使用 BrushConverter 类和 ConvertFromString 实例方法，如以下代码示例所示。

```
private void DrawGraph(long euclidTime, long steinTime,
Orientation orientation = Orientation.Horizontal,
string colorEuclid = "Red",
string colorStein = "Blue")
{
...
BrushConverter bc = new BrushConverter();
Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
Brush bStein = (Brush)bc.ConvertFromString(colorStein);
...
}
...
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 5. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD (2 个整数)”。图形应与之前一样显示，只不过 DrawGraph 方法调用现在使用默认参数值，图形显示为一对红色和蓝色垂直条。

- 7. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

### 任务 4：修改调用 DrawGraph 方法的代码

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 2. 在 FindGCD_Click 方法中，找到“修改对 DrawGraph 的调用以使用可选参数”注释，并按以下方式修改 DrawGraph 方法调用以使用 orientation、colorEuclid 和 colorStein 可选参数：
  - a. orientation - 设置为 chartOrientation 列表框的选定值。
  - b. colorEuclid - 设置为 euclidColor 列表框的选定项。
  - c. colorStein - 设置为 steinColor 列表框的选定项。




这些列表框已包含在用户界面中；它们出现在窗口的下半部分。用户可以选择这些列表框中的值以更改所显示图表的外观。

你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...

    // Get the preferred colors and orientation
    string selectedEuclidColor =
        ((ListBoxItem)this.euclidColor.SelectedItem).
        Content.ToString();
    string selectedSteinColor =
        ((ListBoxItem)this.steinColor.SelectedItem).
        Content.ToString();

    Orientation orientation;
    if (this.chartOrientation.SelectedIndex == 0)
    {
        orientation = Orientation.Vertical;
    }
    else
    {
        orientation = Orientation.Horizontal;
    }

    DrawGraph(timeEuclid, timeStein, orientation: orientation,
        colorStein: selectedSteinColor,
        colorEuclid: selectedEuclidColor);
}
...
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序的 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484。

- 6. 在 Euclid 列表框中选择 Green，在 Stein 列表框中选择 Black，在 Orientation 框中选择 Horizontal，然后单击 Find GCD (2 Integers)。图表应按指定的颜色和方向显示。

- 7. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 练习 5：求解联立方程（可选）

### 任务 1：打开入门项目

- 1. 在 E:\Labfiles\Lab 3\Ex5\Starter 文件夹中打开 SimultaneousEquations 解决方案。
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex5\Starter 文件夹，单击 SimultaneousEquations.sln，然后单击“打开”。

- 2. 打开 MainWindow.xaml 文件：
  - 在“解决方案资源管理器”中，展开 GaussianElimination 项目，然后双击 MainWindow.xaml。

这是与之前练习所用应用程序不同的应用程序。它是一个 WPF 应用程序，使用户能够输入包含四个变量（w、x、y 和 z）的四个联立方程的系数，然后使用高斯消元法求解这些方程的解。结果显示在屏幕的下半部分。

### 任务 2：创建用于复制数组的方法

- 1. 打开 Gauss.cs 文件：
  - 在“解决方案资源管理器”中，双击 Gauss.cs。

此文件包含一个名为 Gauss 的类，该类提供一个名为 SolveGaussian 的方法。该方法接受两个数组作为参数：

- 一个二维 double 值数组，包含用户为每个方程指定的变量 w、x、y 和 z 的系数。
- 一个 double 值数组，包含用户指定的每个方程的结果（等号右侧的值）。

该方法返回一个 double 值数组，该数组将填充为提供这些方程解的 w、x、y 和 z 的值。

你将在本练习中实现此方法的主体。

- 2. 在 Gauss 类中，找到 TODO Exercise 5, Task 2 注释。删除此注释，并声明一个名为 DeepCopy1D 的私有静态方法。该方法应接受并返回一个 double 数组。

SolveGaussian 方法将复制作为参数传入的数组，以避免更改用户提供的原始数据。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
}
...
```

- 3. 在 DeepCopy1D 方法中，添加代码以创建传入方法的一维数组的深拷贝。你的代码应执行以下任务：

- a. 创建并初始化一个与传入数组具有相同列数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
    // Get dimensions
    int columns = array.GetLength(0);

    // Initialize a new array
    double[] newArray = new double[columns];

    // Copy the values
    for (int i = 0; i < columns; i++)
        newArray[i] = array[i];
    return newArray;
}
...
```

- 4. 在 Gauss 类中，声明另一个名为 DeepCopy2D 的私有静态方法。该方法应接受并返回一个二维 double 数组。你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
...
```

- 5. 在 DeepCopy2D 方法中，添加代码以创建传入方法的二维数组的深拷贝。你的代码应执行以下操作：

- a. 创建并初始化一个与传入数组具有相同列数和行数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
    // Get dimensions
    int columns = array.GetLength(0);
    int rows = array.GetLength(1);

    // Initialize a new array
    double[,] newArray = new double[columns, rows];

    // Copy the values
    for (int i = 0; i < columns; i++)
    {
        for (int j = 0; j < rows; j++)
        {
            newArray[i,j] = array[i,j];
        }
    }
    return newArray;
}
...
```

### 任务 3：将方程转换为三角形形式

- 1. 在 SolveGaussian 方法中，使用 DeepCopy1D 和 DeepCopy2D 方法创建 rhs 和 coefficients 数组的深拷贝。

你的代码应类似于以下代码示例。

```
...
public static double[] SolveGaussian(double[,] coefficients,
double[] rhs)
{
    // TODO Exercise 5, Task 3
    // Make deep copies of the coefficients and rhs arrays
    double[,] a = DeepCopy2D(coefficients);
    double[] b = DeepCopy1D(rhs);

    ...
}
```

- 2. 找到“将方程转换为三角形形式”注释，并添加代码，将由 coefficients 和 rhs 数组的副本表示的方程转换为三角形形式。

注意：Gauss 类定义了一个名为 numberOfEquations 的常量整数，用于指定应用程序可以求解的系数数量。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 3
// Convert the equations to triangular form
double x, sum;
for (int k = 0; k < numberOfEquations - 1; k++)
{
    try
    {
        for (int i = k + 1; i < numberOfEquations; i++)
        {
            x = a[i, k] / a[k, k];
            for (int j = k + 1; j < numberOfEquations; j++)
                a[i, j] = a[i, j] - a[k, j] * x;
            b[i] = b[i] - b[k] * x;
        }
    }
    catch (DivideByZeroException e)
    {
        Console.WriteLine(e.Message);
    }
}
...
```

### 任务 4：执行回代

- • 在 Gauss 类的 SolveGaussian 方法中，找到“执行回代并返回结果”注释，然后添加代码以执行回代。为此，你需要从只有一个未知数的方程开始逆向操作，并替换每个阶段计算出的值来求解其余方程。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 4
// Perform the back substitution and return the result
b[numberOfEquations - 1] = b[numberOfEquations - 1] / a[numberOfEquations - 1, numberOfEquations - 1];
a[numberOfEquations - 1, numberOfEquations - 1];
for (int i = numberOfEquations - 2; i >= 0; i--)
{
    sum = b[i];
    for (int j = i + 1; j < numberOfEquations; j++)
        sum = sum - a[i, j] * b[j];
    b[i] = sum / a[i, i];
}
return b;
...
```

### 任务 5：测试解决方案

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类中，找到 TODO Exercise 5, Step 5 注释，并添加代码以调用 SolveGaussian 方法。使用 coefficients 和 rhs 变量作为参数，并将 answers 数组设置为结果。

你的代码应类似于以下代码示例。

```
private void CmdSolve_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 5, Step 5
    // Invoke the solveGaussian method
    answers = Gauss.SolveGaussian(coefficients, rhs);
    ...
}
```

- 3. 运行 GaussianElimination 应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 4. 在 GaussianElimination 应用程序的 MainWindow 窗口中，输入以下方程，然后单击 Solve。

注意：如果以下方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

```
2w + x - y + z = 8
-3w + x + 2y + z = -11
-2w + x - 2y = -3
3w - x + 2y - 2z = -5
```


验证是否显示以下结果：

```
w = 4
x = -17
y = -11
z = 6
```

- 5. 尝试其他方程。请注意，并非所有方程组都有解。你的代码如何处理这种情况？
- 6. 关闭 MainWindow 窗口。
- 7. 关闭 Visual Studio。

## 模块 4

## 实验答案：处理异常

- 内容：
  - 练习 1：使方法安全 2
  - 练习 2：检测异常情况 10
  - 练习 3：检查数值溢出 16

## 实验 4：处理异常

## 练习 1：使方法安全

### 任务 1：打开 Failsafe 解决方案并运行应用程序

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft® Visual Studio® 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 4\Ex1\Starter 文件夹中的 Failsafe 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 4\Ex1\Starter 文件夹，单击 Failsafe.sln，然后单击“打开”。
- 4. 运行 Failsafe 项目并反复单击 Shutdown，直到发生异常：

  注意：Switch 类旨在随机抛出异常，因此你第一次单击按钮时可能不会遇到异常。反复单击 Shutdown 按钮，直到发生异常。
  - a. 在“调试”菜单上，单击“开始调试”
  - b. 在 MainWindow 窗口中，单击 Shutdown，然后检查 Visual Studio 中出现的未处理异常消息。
  - c. 在 Visual Studio 中，在“调试”菜单上，单击“停止调试”。

### 任务 2：检查 Switch 类

- 1. 如果尚未打开，请在 Visual Studio 中打开 Switch.cs 文件：
  - a. 在“解决方案资源管理器”中的 Failsafe 解决方案里，展开 SwitchDevice 项目。
  - b. 右键单击 Switch.cs，然后单击“查看代码”。
- 2. 检查 Switch 类。

  请注意，该类包含多个方法，每个方法都可能根据随机数生成的结果抛出至少一个异常。在文件底部，请注意 Switch 类可以抛出的每个自定义异常的定义。这些是非常基本的异常类，仅封装一条错误消息。

### 任务 3：处理 Switch 类抛出的异常

SwitchTestHarness 项目包含对 SwitchDevice 类的引用，并调用 Switch 类中的每个方法以模拟轮询多个传感器和诊断设备。目前，该项目不包含异常处理，因此当发生异常时，应用程序将失败。你必须向 SwitchTestHarness 项目添加异常处理代码，以保护应用程序免受 Switch 类抛出的异常影响。

- 1. 在 Visual Studio 中打开 MainWindow.xaml.cs 文件：
  - a. 在“解决方案资源管理器”中，展开 SwitchTestHarness 项目。
  - b. 展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。
- 2. 在 MainWindow 类中，找到 Button1_Click 方法。当用户单击 Shutdown 按钮时，将运行此方法。
- 3. 删除注释 TODO - Add exception handling，然后找到注释 Step 1 - 断开与电源发生器的连接 和 Step 2 - 验证主冷却系统的状态。将这些注释之间的代码放入一个 try/catch 块中，该块捕获 SwitchDevices.PowerGeneratorCommsException 异常。这是 DisconnectPowerGenerator 方法可能抛出的异常。

  你的代码应类似于以下代码示例。

  ```csharp
  /// Step 1 - disconnect from the Power Generator
  try
  {
      if (sd.DisconnectPowerGenerator() ==
          SwitchDevices.SuccessFailureResult.Fail)
      {
          this.textBlock1.Text +=
              "\nStep 1: Failed to disconnect power generation system";
      }
      else
      {
          this.textBlock1.Text +=
              "\nStep 1: Successfully disconnected power generation system";
      }
  }
  catch (SwitchDevices.PowerGeneratorCommsException ex)
  {
  }
  // Step 2 - Verify the status of the Primary Coolant System
  ...
  ```

- 4. 在 catch 块中，添加代码以向 textBlock1 控件追加一行新文本，内容为消息 "*** Exception in step 1." 以及异常的 Message 属性内容。Message 属性包含 Switch 对象抛出异常时指定的错误消息。

  提示：要向 TextBlock 控件追加一行文本，请在控件的 Text 属性上使用 += 运算符。

  你的代码应类似于以下代码示例。

  ```csharp
  ...
  catch (SwitchDevices.PowerGeneratorCommsException ex)
  {
      this.textBlock1.Text +=
          "\n*** Exception in step 1: " + ex.Message;
  }
  ...
  ```

- 5. 将注释 Step 2 - 验证主冷却系统的状态 和 Step 3 - 验证备份冷却系统的状态 之间的代码放入一个 try/catch 块中，该块捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，按照步骤 3 的相同模式，在 textBlock1 控件中新行打印一条消息（请注意，这是关机过程的步骤 2，而不是步骤 1）。

  你的代码应类似于以下代码示例。

  ```csharp
  // Step 2 - Verify the status of the Primary Coolant System
  try
  {
      switch (sd.VerifyPrimaryCoolantSystem())
      {
          case SwitchDevices.CoolantSystemStatus.OK:
              this.textBlock1.Text += "\nStep 2: Primary coolant system OK";
              break;
          case SwitchDevices.CoolantSystemStatus.Check:
              this.textBlock1.Text += "\nStep 2: Primary coolant system requires manual check";
              break;
          case SwitchDevices.CoolantSystemStatus.Fail:
              this.textBlock1.Text += "\nStep 2: Problem reported with primary coolant system";
              break;
      }
  }
  catch (SwitchDevices.CoolantPressureReadException ex)
  {
      this.textBlock1.Text += "\n** Exception in step 2: " + ex.Message;
  }
  catch (SwitchDevices.CoolantTemperatureReadException ex)
  {
      this.textBlock1.Text += "\n** Exception in step 2: " + ex.Message;
  }
  // Step 3 - Verify the status of the Backup Coolant System
  ...
  ```

- 6. 将注释 Step 3 - 验证备份冷却系统的状态 和 Step 4 - 在关闭反应堆之前记录核心温度 之间的代码放入一个 try/catch 块中，该块捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 3）。你的代码应类似于以下代码示例。

  ```csharp
  // Step 3 - Verify the status of the Backup Coolant System
  try
  {
      switch (sd.VerifyBackupCoolantSystem())
      {
          case SwitchDevices.CoolantSystemStatus.OK:
              this.textBlock1.Text +=
                  "\nStep 3: Backup coolant system OK";
              break;
          case SwitchDevices.CoolantSystemStatus.Check:
              this.textBlock1.Text +=
                  "\nStep 3: Backup coolant system requires manual check";
              break;
          case SwitchDevices.CoolantSystemStatus.Fail:
              this.textBlock1.Text +=
                  "\nStep 3: Backup reported with primary coolant system";
              break;
      }
  }
  catch (SwitchDevices.CoolantPressureReadException ex)
  {
      this.textBlock1.Text +=
          "\n** Exception in step 3: " + ex.Message;
  }
  catch (SwitchDevices.CoolantTemperatureReadException ex)
  {
      this.textBlock1.Text +=
          "\n** Exception in step 3: " + ex.Message;
  }
  // Step 4 - Record the core temperature prior to shutting down the reactor
  ...
  ```

- 7. 将注释 Step 4 - 在关闭反应堆之前记录核心温度 和 Step 5 - 将控制棒插入反应堆 之间的代码放入一个 try/catch 块中，该块捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 4）。

  你的代码应类似于以下代码示例。

  ```csharp
  ...
  ```




```
// Step 4 - Record the core temperature prior to shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 4: Core temperature before shutdown: " +
        sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
        "\n\n* Exception in step 4: " + ex.Message;
}
```

- 8. 将 Step 5 - 将控制棒插入反应堆 和 Step 6 - 记录关闭反应堆后的核心温度 注释之间的代码用 try/catch 块括起来，该块捕获 SwitchDevices.RodClusterReleaseException 异常。在异常处理程序中，在 textBlock1 控件的新行上打印一条消息（这是步骤 5）。

您的代码应类似于以下代码示例。

```
...
// Step 5 - Insert the control rods into the reactor
try
{
    if (sd.InsertRodCluster() ==
        SwitchDevices.SuccessFailureResult.Success)
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rods successfully inserted";
    }
    else
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rod insertion failed";
    }
}
catch (SwitchDevices.RodClusterReleaseException ex)
{
    this.textBlock1.Text
    += "\n\n** Exception in step 5: " + ex.Message;
}
// Step 6 - Record the core temperature after shutting down the
reactor
...
```

- 9. 将 Step 6 - 记录关闭反应堆后的核心温度 和 Step 7 - 记录关闭反应堆后的核心辐射水平 注释之间的代码用 try/catch 块括起来，该块捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件的新行上打印一条消息（这是步骤 6）。您的代码应类似于以下代码示例。

```
...
// Step 6 - Record the core temperature after shutting down the
reactor
try
{
    this.textBlock1.Text +=
    "\nStep 6: Core temperature after shutdown: " +
    sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
    "\n** Exception in step 6: " + ex.Message;
}
// Step 7 - Record the core radiation levels after shutting down the
reactor
...
```

- 10. 将 Step 7 - 记录关闭反应堆后的核心辐射水平 和 Step 8 - 广播 "Shutdown Complete" 消息 注释之间的代码用 try/catch 块括起来，该块捕获 SwitchDevices.CoreRadiationLevelReadException 异常。在异常处理程序中，在 textBlock1 控件的新行上打印一条消息（这是步骤 7）。您的代码应类似于以下代码示例。

```
...
// Step 7 - Record the core radiation levels after shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 7: Core radiation level after shutdown: " +
        sd.GetRadiationLevel();
}
catch (SwitchDevices.CoreRadiationLevelReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 7: " + ex.Message;
}
// Step 8 - Broadcast "Shutdown Complete" message
...
```

11. 将 Step 8 - 广播 "Shutdown Complete" 消息 注释之后的两条语句用 try/catch 块括起来，该块捕获 SwitchDevices.SignallingException 异常。在每个异常处理程序中，在 textBlock1 控件的新行上打印一条消息（这是步骤 8）。您的代码应类似于以下代码示例。

```
...
// Step 8 - Broadcast "Shutdown Complete" message
try
{
    sd.SignalShutdownComplete();
    this.textBlock1.Text +=
        "\nStep 8: Broadcasting shutdown complete message";
}
catch (SwitchDevices.SignallingException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 8: " + ex.Message;
}

this.textBlock1.Text +=
    "\nText sequence complete: " +
    DateTime.Now.ToLongTimeString();
...
```

12. 生成解决方案并更正任何错误：

- • 在“生成”菜单上，单击“生成解决方案”。

### 任务 4：测试应用程序

- 运行应用程序，然后单击 Shutdown 按钮。检查 MainWindow 窗口中显示的消息，并验证现在已捕获并报告异常：

> **注意：** Switch 类会像之前一样随机生成异常，因此您第一次单击按钮时可能看不到任何异常消息。重复单击按钮并检查输出的过程，直到出现异常消息。

- a. 在“调试”菜单上，单击“开始调试”
- b. 在 MainWindow 窗口中，单击 Shutdown。
- c. 读取窗口中显示的消息，并验证在发生异常的地方，是否出现一条消息，其内容为 `*** Exception in step x: message"`，其中 x 是步骤号，message 是异常消息。
- d. 关闭应用程序并返回到 Visual Studio。

## 练习 2：检测异常条件

### 任务 1：打开 MatrixMultiplication 解决方案

- 1. 在 Visual Studio 中，打开 E:\Labfiles\Lab 4\Ex2\Starter 文件夹中的 MatrixMultiplication 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 4\Ex2\Starter 文件夹，单击 MatrixMultiplication.sln，然后单击“打开”。
- 2. 打开 Matrix.cs 文件，然后找到 MatrixMultiply 方法：
- a. 在“解决方案资源管理器”中的 MatrixMultiplication 项目里，右键单击 Matrix.cs，然后单击“查看代码”。
- b. 检查 MatrixMultiply 方法。

MatrixMultiply 方法执行乘以作为参数传递的两个矩阵并返回结果的算术运算。

目前，该方法接受任何大小的矩阵，并在计算结果之前不对矩阵中的数据进行验证。您将添加检查，以确保两个矩阵兼容（第一个矩阵的列数等于第二个矩阵的行数），并且两个矩阵中没有任何值为负数。

如果矩阵不兼容，或其中任何一个包含负值，该方法必须引发异常。

### 任务 2：在 MatrixMultiply 方法中添加引发异常的代码

- 1. 在 MatrixMultiply 方法中，找到并删除注释 TODO – 评估输入矩阵的兼容性。在注释块下方，添加代码以执行以下操作：
- a. 比较 matrix1 中的列数与 matrix2 中的行数。
- b. 如果值不相等，则引发 ArgumentException 异常。异常消息应指定列数和行数应匹配。

提示 您可以通过检查第一个维度的长度来获取矩阵中的列数。您可以通过检查第二个维度的长度来获取矩阵中的行数。

您的代码应类似于以下代码示例。

```
// Check the matrices are compatible
if (matrix1.GetLength(0) != matrix2.GetLength(1))
    throw new ArgumentException(
        "The number of columns in the first matrix must be the same as
        the number of rows in the second matrix");
// Get the dimensions
...
```

- 2. 找到并删除注释 TODO – 评估矩阵数据点的无效数据。此时，该方法遍历每个矩阵中的数据点，将 matrix1 中每个单元格的值与 matrix2 中相应单元格的值相乘。在注释块下方添加代码以执行以下操作：
- a. 检查 matrix1 中当前列和行的值是否大于零。cell 和 row 变量包含应检查的列和行。
- b. 如果值不大于零，则引发 ArgumentException 异常。异常应包含消息“Matrix1 contains an invalid entry in cell[x, y]”，其中 x 和 y 是单元格的列和行值。

提示：使用 String.Format 方法构造异常消息。

您的代码应类似于以下代码示例。

```
...
// Throw exceptions if either matrix contains a negative entry
if (matrix1[cell, row] < 0d)
    throw new ArgumentException(String.Format(
        "Matrix1 contains an invalid entry in cell[{0}, {1}]",
        cell, row));
accumulator += matrix1[cell, row] * matrix2[column, cell];
...
```

- 3. 添加另一块代码以检查 matrix2 中当前列和行的值是否大于零。如果不是，则引发带有消息“Matrix2 contains an invalid entry in cell[x, y]”的 ArgumentException 异常。column 和 cell 变量包含应检查的列和行。

您的代码应类似于以下代码示例。

```
...
if (matrix2[column, cell] < 0d)
    throw new ArgumentException(String.Format(
        "Matrix2 contains an invalid entry in cell[{0}, {1}]",
        column, cell));
accumulator += matrix1[cell, row] * matrix2[column, cell];
...
```





### 任务 3：处理 MatrixMultiply 方法抛出的异常

- 1. 在设计视图窗口中打开 MainWindow Windows® Presentation Foundation (WPF) 窗口并检查该窗口。

此窗口提供用户界面，使用户能够输入要相乘的两个矩阵的数据。用户单击“计算”按钮来计算并显示结果：

- 在“解决方案资源管理器”中，在 MatrixMultiplication 项目中，双击 MainWindow.xaml。

- 2. 打开 MainWindow WPF 窗口的代码文件：

- 在“解决方案资源管理器”中，在 MatrixMultiplication 项目中，展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。

- 3. 在 MainWindow 类中，找到 ButtonCalculate_Click 方法。当用户单击“计算”按钮时，此方法将运行。

- 4. 在 ButtonCalculate_Click 方法中，找到调用 Matrix.MatrixMultiply 方法的代码行，并将此代码行放在 try/catch 块中，以捕获名为 ex 的 ArgumentException 异常。

你的代码应类似于以下代码示例。

```
...
// Do the multiplication - checking for exceptions
try
{
    result = Matrix.MatrixMultiply(matrix1, matrix2);
}
catch (ArgumentException ex)
{
}

// Show the results
...
```

- 5. 在 catch 块中，添加一条语句，显示包含异常对象的 Message 属性内容的消息框。

提示：你可以使用 MessageBox.Show 方法显示消息框。将要显示的消息作为字符串参数传递给此方法。

你的代码应类似于以下代码示例。

```
...
catch (ArgumentException ex)
{
    MessageBox.Show(ex.Message);
}
...
```

- 6. 生成解决方案并更正任何错误：

    - 在“生成”菜单上，单击“生成解决方案”。

- 7. 不调试即启动应用程序：

    - 在“调试”菜单上，单击“启动但不调试”。

- 8. 在 MainWindow 窗口中，在第一个下拉列表框中选择“Matrix 1: 2 Columns”，在第二个下拉列表框中选择“Matrix 1: 2 Rows”，然后在第三个下拉列表框中选择“Matrix 2: 2 Columns”。
- 这将创建一对用零初始化的 2 × 2 矩阵。

- 9. 在两个矩阵的单元格中输入一些非负值，然后单击“计算”。
- 验证结果是否已计算并显示，且未发生任何异常。

- 10. 在任一矩阵的单元格中输入一个或多个负值，然后再次单击“计算”。
- 验证是否显示了相应的异常消息，并且该消息标识了出错的矩阵和单元格。

- 11. 关闭 MainWindow 窗口并返回到 Visual Studio。

该应用程序抛出并捕获异常，因此你需要测试应用程序是否按预期工作。虽然你可以使用应用程序界面测试负数据点，但用户界面不允许你创建不同维度的数组。因此，已为你提供了单元测试用例，这些用例将使用会导致异常的数据调用 MatrixMultiply 方法。这些测试已创建完毕；你只需运行它们以验证代码是否按预期工作。

### 任务 4：实现测试用例并测试应用程序

- 1. 在 Matrix 单元测试项目中，打开 MatrixTest 类，然后检查 MatrixMultiplyTest1 方法。

MatrixMultiplyTest1 方法创建四个矩阵：matrix1、matrix2、expected 和 actual。matrix1 和 matrix2 矩阵是在测试期间传递给 MatrixMultiply 方法的输入矩阵。expected 矩阵包含矩阵乘法的预期结果，actual 矩阵存储 MatrixMultiply 方法调用的结果。该方法在使用一系列 Assert 语句验证 expected 和 actual 矩阵是否相同之前调用 MatrixMultiply 方法。

此测试方法已完成，无需进一步操作：

- 在“解决方案资源管理器”中，展开“解决方案项”文件夹，展开 Matrix 单元测试项目，展开“测试引用”，然后双击 MatrixTest.cs。

- 2. 检查 MatrixMultiplyTest2 方法。

此方法创建两个兼容矩阵，但 matrix2 包含一个负值。这应导致 MatrixMultiply 方法抛出异常。

MatrixMultiplyTest2 方法带有 ExpectedException 特性前缀，指示测试方法预期会导致 ArgumentException 异常。如果测试未导致此异常，则测试将失败。

- 3. 检查 MatrixMultiplyTest3 方法。

此方法创建两个不兼容矩阵并将它们传递给 MatrixMultiply 方法，结果应抛出 ArgumentException 异常。同样，该方法带有 ExpectedException 特性前缀，指示如果未抛出此异常，测试将失败。

- 4. 运行解决方案中的所有测试，并验证所有测试是否正确执行：

- a. 在“生成”菜单上，单击“生成解决方案”。

- b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。

- c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否都已通过。

## 练习 3：检查数值溢出

### 任务 1：打开 IntegerOverflow 解决方案

- 1. 打开 E:\Labfiles\Lab 4\Ex3\Starter 文件夹中的 IntegerOverflow 解决方案：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 4\Ex3\Starter 文件夹，单击 IntegerOverflow.sln，然后单击“打开”。

- 2. 运行应用程序，然后单击“乘法”。观察显示的结果，并注意结果不正确。

该应用程序将 2147483647 乘以 2，并显示结果 -2。这是因为乘法导致整数数值溢出。默认情况下，此类溢出错误不会导致异常。但是，在许多情况下，捕获溢出错误比让应用程序使用不正确的数据继续运行要好：

- a. 在“调试”菜单上，单击“开始调试”。

- b. 在 MainWindow 窗口中，单击“乘法”。

- 3. 在 Visual Studio 中，在“调试”菜单上，单击“停止调试”。

### 任务 2：添加 checked 块

- 1. 在“解决方案资源管理器”中，打开 MainWindow.xaml.cs 文件：

- 在“解决方案资源管理器”中，在 IntegerMultiplySolution 解决方案中，展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。

- 2. 找到 DoMultiply_Click 方法。

当用户单击“乘法”按钮时，此方法将运行。

- 3. 删除 TODO - 将乘法放在 checked 块中 注释。在执行乘法操作的代码行周围添加 try/catch 块，然后捕获 OverflowException 异常。

你的代码应类似于以下代码示例。

```
...
return;
}
try
{
    labelAnswer.Content = (x * y).ToString();
}
catch (OverflowException ex)
{
    MessageBox.Show(ex.Message);
}...

```

- 4. 在 try 块内，在执行乘法运算的代码行周围添加 **checked** 块。

你的代码应类似于以下代码示例。

```
...
try
{
    checked
    {
        labelAnswer.Content = (x * y).ToString();
    }
}
catch (Exception ex)
...

```

- 5. 生成解决方案并更正任何错误：

    - 在 **“生成”** 菜单上，单击 **“生成解决方案”**。

### 任务 3：测试应用程序

- 1. 启动应用程序：

    - 在 **“调试”** 菜单上，单击 **“开始调试”**。

- 2. 单击 **“乘法”**。验证应用程序现在是否显示一条消息，告知你算术运算导致了溢出。

- 3. 单击 **“确定”**，关闭 MainWindow 窗口，然后返回到 Visual Studio。

- 4. 关闭 Visual Studio。

## 模块 5

## 实验室答案键：读取和写入文件

### 内容：

- 练习 1：构建简单的文件编辑器 2

- 练习 2：使编辑器支持 XML 10





## 实验 5：读取和写入文件

## 练习 1：构建简单文件编辑器

## 任务 1：打开 SimpleEditor 项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft® Visual Studio® 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。

- 3. 打开 E:\Labfiles\Lab 5\Ex1\Starter 文件夹中的 SimpleEditor 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹，单击 SimpleEditor.sln，然后单击“打开”。

## 任务 2：显示对话框以接受用户输入的文件名

- 1. 显示 MainWindow.xaml 窗口：
  - 在“解决方案资源管理器”中，展开 FileEditor 项目，然后双击 MainWindow.xaml。

MainWindow 窗口实现了一个非常简单的文本编辑器。窗口的主要部分包含一个文本框，用户可以使用它来显示和编辑文本。“打开”按钮使用户能够打开文件，“保存”按钮使用户能够将文本的更改保存回文件。您将添加实现这两个按钮逻辑的代码。

- 2. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。

- 3. 找到任务 TODO - 实现获取文件名的方法。双击此任务。

此任务位于 MainWindow.xaml.cs 类文件中。

- 4. 删除注释，然后定义一个名为 GetFileName 的新私有方法，该方法不接受参数，并返回一个字符串值，该值包含用户指定的文件名。

您的代码应类似于以下代码示例。

```
...
private string GetFileName()
{
}
...
```

- 5. 在方法体中，声明一个名为 fname 的新字符串成员，然后使用 String.Empty 值对其进行初始化。

您的代码应类似于以下代码示例。

```
...
private string GetFileName()
{
    string fname = String.Empty;
}
...
```

- 6. 在文件顶部 using 语句集合的末尾，添加一条语句以将 Microsoft.Win32 命名空间引入作用域。

您的代码应类似于以下代码示例。

```
...
using System.Windows.Shapes;
using Microsoft.Win32;
...
```

- 7. 在 GetFileName 方法中，在声明 fname 变量的语句之后，向方法添加代码以执行以下操作：

  - a. 创建 OpenFileDialog 对话框的新实例，名为 openFileDlg。

  - b. 将 openFileDlg 的 InitialDirectory 属性设置为指向 E:\Labfiles\Lab 5\Ex1\Starter 文件夹。

> 注意：在代码中包含文件路径时，应在字符串前加上 @ 符号。此符号指示 C# 编译器将任何 \ 字符视为文本而非转义字符。

  - c. 将 openFileDlg 的 DefaultExt 属性设置为 "*.txt"。

  - d. 将 openFileDlg 的 Filter 属性设置为 "Text Documents (.txt)|*.txt"。

您的代码应类似于以下代码示例。

```
... string fname = string.Empty;
OpenFileDialog openFileDlg = new OpenFileDialog();
openFileDlg.InitialDirectory =
    @"E:\Labfiles\Lab 5\Ex1\Starter";
openFileDlg.DefaultExt = ".txt";
openFileDlg.Filter = "Text Documents (.txt)|*.txt";
...
```

- 8. 添加代码以执行以下任务：

  - a. 调用 openFileDlg 的 ShowDialog 方法，然后保存结果。

> 注意：ShowDialog 返回的值是可空布尔值，因此请将结果保存在可空布尔变量中。

  - b. 如果结果为 true，则将 openFileDlg 的 FileName 属性的值赋给 fname 变量。

您的代码应类似于以下代码示例。

```
... bool? result = openFileDlg.ShowDialog();
if (result == true)
{
    fname = openFileDlg.FileName;
}
...
```

- 9. 在方法末尾，返回 fname 变量中的值。
您的代码应类似于以下代码示例。

```
...
    fname = openFileDlg.FileName;
    return fname;
}
...
```

## 任务 3：实现新类以读取和写入文件中的文本

- 1. 向 FileEditor 项目添加名为 TextFileOperations 的新类。
  您将使用此类来封装一些常见的文件操作。此方案使您能够更改文件的读取或写入方式，而不影响应用程序的其余部分：

  - a. 在“解决方案资源管理器”中，右键单击 FileEditor 项目，指向“添加”，然后单击“类”。

  - b. 在“添加新项 - FileEditor”对话框中，在“名称”框中键入 TextFileOperations.cs，然后单击“添加”。

- 2. 在类文件顶部，添加一条语句以将 System.IO 命名空间引入作用域。
  您的代码应类似于以下代码示例。

```
...
using System.Text;
using System.IO;

namespace FileEditor
{
    ...
}
```

- 3. 在 TextFileOperations 类中，添加一个名为 ReadTextFileContents 的公共静态方法。该方法应接受一个名为 fileName 的字符串参数，并返回一个字符串对象。
  您的代码应类似于以下代码示例。

```
... class TextFileOperations
 public static string ReadTextFileContents(string fileName)
 {
 }
 ...
```

- 4. 在 ReadTextFileContents 方法中，添加代码以返回 fileName 参数中指定路径的文本文件的全部内容。

提示：使用 File 类的静态 ReadAllText 方法。

您的代码应类似于以下代码示例。

```
... public static string ReadTextFileContents(string fileName)
 {
 return File.ReadAllText(fileName);
 }
 ...
```

- 5. 在 ReadTextFileContents 方法下方，添加一个名为 WriteTextFileContents 的公共静态方法。该方法不应返回值类型，并应接受以下参数：

  - a. 一个名为 fileName 的字符串参数。
  - b. 一个名为 text 的字符串参数。

您的代码应类似于以下代码示例。

```
... return File.ReadAllText(fileName);
 }
 public static void WriteTextFileContents
 (string fileName, string text)
 {
 }
 ...
```

- 6. 在 `WriteTextFileContents` 方法中，添加代码以将 `text` 参数中包含的文本写入 `fileName` 参数中指定的文件。

> 提示：使用 `File` 类的静态 `WriteAllText` 方法。

您的代码应类似于以下代码示例。

```
...
public static void WriteTextFileContents
(string filename, string text)
{
    File.WriteAllText(fileName, text);
}
...
```

- 7. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。
  - 审阅“错误列表”并检查是否有任何错误。

## 任务 4：更新 MainWindow 事件处理程序以使用 TextFileOperations 类

- 1. 在任务列表中，找到任务 TODO - 更新 OpenButton_Click 方法。双击此任务。

  此任务位于 MainWindow 类的 OpenButton_Click 方法中。

- 2. 删除注释，然后添加代码以执行以下任务：
  - a. 调用 GetFileName 方法。将方法的结果存储在 fileName 成员中。
  - b. 如果 fileName 不是空字符串，则调用 TextFileOperations 类的静态 ReadTextFileContents 方法，并将 fileName 作为参数传递。将结果存储在 Windows® Presentation Foundation (WPF) 窗口的 editor TextBox 控件的 Text 属性中。

您的代码应类似于以下代码示例。

```
... private void OpenButton_Click(object sender, RoutedEventArgs e) {
    // Call GetFileName to get the name of the file to load
    fileName = GetFileName();

    // Populate the editor text box with the file contents
    if (fileName != String.Empty)
    {
        editor.Text = TextFileOperations.ReadTextFileContents(fileName);
    }
}
...
```

- 3. 在任务列表中，找到任务 TODO - 更新 SaveButton_Click 方法。双击此任务。

  此任务位于 MainWindow 类的 SaveButton_Click 方法中。

- 4. 在 SaveButton_Click 方法中，删除注释，然后添加代码以执行以下任务：

  - a. 检查 fileName 成员不是空字符串。

  - b. 如果 fileName 不是空字符串，则调用 TextFileOperations 类的静态 WriteTextFileContents 方法。将 fileName 和 editor TextBox 控件的 Text 属性作为参数传递。

您的代码应类似于以下代码示例。

```
... private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    // Write the contents of the editor TextBox back to the file
    if (fileName != String.Empty)
        TextFileOperations.WriteTextFileContents(fileName,
            editor.Text);
}
...
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

- 6. 不调试启动应用程序：



- 在“调试”菜单上，单击“不启动调试”

- 7. 在 MainWindow 窗口中，单击“打开”。

- 8. 在“打开”对话框中，移到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹，单击 Commands.txt，然后单击“打开”。

- 9. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在编辑器 TextBox 控件中。

```
Move x, 10
Move y, 20
If x < y Add x, y
If x > y && x < 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。

- 10. 将 Store 30 行更改为 Save 50，然后单击“保存”。

- 11. 关闭 MainWindow 窗口。

- 12. 使用 Windows 资源管理器，移到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹。

- 13. 使用记事本打开 Commands.txt 文件：

  - 在 Windows 资源管理器中，右键单击 Commands.txt，指向“打开方式”，然后单击“记事本”。

- 14. 在记事本中，验证文件的最后一行是否包含文本 Save 50。

- 15. 关闭记事本并返回到 Visual Studio。

### 任务 5：实现测试用例

- 1. 在任务列表中，找到任务 TODO - 完成单元测试。双击此任务。

此任务位于 TextFileOperationsTest 类中。

- 2. 删除注释。

- 3. 检查 ReadTextFileContentsTest1 方法，然后取消注释被注释的行。

此方法创建三个字符串：

  - a. fileName 字符串包含预写文件的路径，该文件包含特定内容。

  - b. expected 字符串包含预写文件的内容，包括格式和转义字符。

  - c. actual 字符串通过调用你刚刚实现的 ReadTextFileContents 方法进行初始化。

测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同：

  - 取消注释第四行代码，以使该方法能够调用 FileEditor.TextFileOperations.ReadTextFileContents 方法。

- 4. 检查 WriteTextFileContentsTest1 方法，然后取消注释被注释的行。

此方法创建两个字符串：

  - a. fileName 字符串包含不存在文件的路径，运行该方法时将创建该文件。

  - b. text 字符串包含该方法将写入文件的一些文本。

该方法调用 WriteTextFileContents 方法，将 fileName 和 text 字符串作为参数传递。这将在指定位置创建文件并向其中写入内容。随后，该方法通过调用 File.ReadAllText 方法并从写入的文件中读取文本来创建另一个字符串 expected。然后，该方法检查 text 字符串和 expected 字符串是否相同，接着删除测试期间创建的文件：

  - 取消注释第三行代码，以使该方法能够调用 FileEditor.TextFileOperations.WriteTextFileContents 方法。

- 5. 运行解决方案中的所有测试，并验证所有测试是否都正确执行：

  - a. 在“生成”菜单上，单击“生成解决方案”。

  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。

  - c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否都已通过。

## 练习 2：使编辑器支持 XML

### 任务 1：打开启动项目

在 E:\Labfiles\Lab 5\Ex2\Starter 文件夹中打开 SimpleEditor 解决方案。

此项目是练习 1 中 SimpleEditor 项目的已完成版本：

  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 5\Ex2\Starter 文件夹，单击 SimpleEditor.sln，然后单击“打开”。

### 任务 2：向 TextFileOperations 类添加用于筛选 XML 字符的新方法

- 1. 查看任务列表：

  - a. 如果任务列表尚未可见，在“视图”菜单上，单击“任务列表”。

  - b. 如果任务列表显示的是用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到任务 TODO - 在 TextFileOperations 类中实现新方法。双击此任务。此任务位于 TextFileOperations 类中。

- 3. 删除注释，然后添加一个名为 ReadAndFilterTextFileContents 的新公共静态方法。该方法应接受名为 fileName 的字符串参数，并返回一个字符串。你的代码应类似于以下代码示例。

```
...
public static string ReadAndFilterTextFileContents(string fileName)
{
}
...
```

- 4. 在 ReadAndFilterTextFileContents 方法中，添加以下局部变量：

  - a. 名为 fileContents 的 StringBuilder 对象，初始化为 StringBuilder 类的新实例。

  - b. 名为 charCode 的整数变量。

你的代码应类似于以下代码示例。

```
... public static string ReadAndFilterTextFileContents(string fileName) {
    StringBuilder fileContents = new StringBuilder();
    int charCode;
}
...
```

- 5. 添加一条语句，使用 fileName 参数实例化名为 fileReader 的 StreamReader 对象。

你的代码应类似于以下代码示例。

```
... {
    StringBuilder fileContents = new StringBuilder();
    int charCode;
    StreamReader fileReader = new StreamReader(fileName);
}
...
```

- 6. 添加一个 while 语句，读取 StreamReader 对象中的每个字符，直到到达文件末尾。

提示：使用 StreamReader 类的 Read 方法从流中读取下一个字符。如果没有更多数据，此方法将返回 -1。

你的代码应类似于以下代码示例。

```
... StreamReader fileReader = new StreamReader(fileName);
while ((charCode = fileReader.Read()) != -1)
{
}
...
```

- 7. 在 while 块中，添加一个评估 charCode 变量的 switch 语句。

在 switch 语句中，为下表中的每个字符添加 case 语句。在每个语句中，使用表中显示的替代表示形式追加 fileContents StringBuilder 对象。

| charCode | 标准表示形式 | 替代表示形式 |
| :--- | :--- | :--- |
| 34 | " (直引号) | &quot; |
| 38 | & (和号) | &amp; |
| 39 | ' (撇号) | &apos; |
| 60 | < (小于号) | &lt; |
| 62 | > (大于号) | &gt; |

你的代码应类似于以下代码示例。

```
...
while ((charCode = fileReader.Read()) != -1)
{
    switch (charCode)
    {
        case 34: // "
            fileContents.Append("&quot;");
            break;

        case 38: // &
            fileContents.Append("&amp;");
            break;

        case 39: // '
            fileContents.Append("&apos;");
            break;

        case 60: // <
            fileContents.Append("&lt;");
            break;

        case 62: // >
            fileContents.Append("&gt;");
            break;
    }
}
...
```

- 8. 添加一个 default case 语句，将从流中读取的实际字符追加到 fileContents StringBuilder 对象。

注意：Read 方法将从文件中读取的值作为整数返回，并将其存储在 charCode 变量中。在将其追加到 StringBuilder 对象末尾之前，必须将此变量强制转换为字符。

你的代码应类似于以下代码示例。

```
...
    case 62: // >
        fileContents.Append("&gt;");
        break;

    default:
        fileContents.Append((char)charCode);
        break;
    }
...
```

- 9. 在方法末尾，将 fileContents StringBuilder 对象的内容作为字符串返回。

你的代码应类似于以下代码示例。

```
...
    public static string ReadAndFilterTextFileContents(string fileName)
    {
        ...
        return fileContents.ToString();
    }
...
```

- 10. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

### 任务 3：更新用户界面以调用新方法

- 1. 在任务列表中，找到任务 TODO - 更新 UI 以使用新方法。双击此任务。

此任务位于 MainWindow.xaml.cs 类的 OpenButton_Click 方法中。





2. 删除注释，然后修改调用 TextFileOperations.ReadTextFileContents 方法的代码行，改为调用 TextFileOperations.ReadAndFilterTextFileContents 方法。将 fileName 字段作为参数传递，然后将结果保存在 editor TextBox 控件的 Text 属性中。

你的代码应类似于以下代码示例。

```
...
if (filename != string.Empty)
{
    // Call the new read file contents method
    editor.Text =
    TextFileOperations.ReadAndFilterTextFileContents(filename);
}
...
```

3. 生成解决方案并更正任何错误：

在“生成”菜单上，单击“生成解决方案”。

4. 以非调试模式启动应用程序：

在“调试”菜单上，单击“不启动调试开始”。

5. 在 MainWindow 窗口中，单击 Open。

6. 在“打开”对话框中，移到 E:\Labfiles\Lab 5\Ex2\Starter 文件夹，单击 Commands.txt，然后单击 Open。

7. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在 editor TextBox 控件中。

```
Move x, 10
Move y, 20
If x &lt; y Add x, y
If x &gt; y &amp; x &lt; 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。请注意，<、> 和 & 字符已被替换为文本 &lt;、&gt; 和 &amp;。

8. 关闭 MainWindow 窗口并返回到 Visual Studio。

### 任务 4：实现测试用例

1. 在任务列表中，找到 TODO - 完成单元测试任务。双击此任务。

此任务位于 TextFileOperationsTest 类中。

2. 检查 ReadAndFilterTextFileContentsTest 方法，然后取消注释被注释的行。

此方法创建三个字符串：

- a. filename 字符串包含预写文件的路径，该文件包含特定内容。
- b. expected 字符串包含预写文件的内容，包括格式和转义字符。
- c. actual 字符串通过调用你刚刚实现的 ReadAndFilterTextFileContents 方法进行初始化。

测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同。

此方法已完成，无需进一步操作：

- • 取消注释第四行代码，以使该方法能够调用 FileEditor.TextFileOperations.ReadAndFilterTextFileContents 方法。

3. 运行解决方案中的所有测试，并验证所有测试是否都正确执行：

- a. 在“生成”菜单上，单击“生成解决方案”。
- b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
- c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否都已通过。

## 模块 6

## 实验答案：创建新类型

- 目录：
- 练习 1：使用枚举指定域 ... 2
- 练习 2：使用结构体模拟简单类型 ... 9
- 练习 3：使用类模拟更复杂的类型 ... 12
- 练习 4：使用可为 null 的结构体 ... 25

## 实验 6：创建新类型

### 练习 1：使用枚举指定域

### 任务 1：打开 Enumerations 解决方案

1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

3. 打开 E:\Labfiles\Lab 6\Ex1\Starter 文件夹中的 Enumerations 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex1\Starter 文件夹，单击 Enumerations.sln，然后单击 Open。

### 任务 2：向 StressTest 命名空间添加枚举

1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示的是用户任务，在下拉列表框中单击“注释”。

2. 找到 TODO - 实现 Material、CrossSection 和 TestResult 枚举任务，然后双击此任务。此任务位于 StressTestType.cs 文件中。

3. 在 StressTest 命名空间中，定义一个名为 Material 的新枚举。该枚举应包含以下值：
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete
  - d. Composite
  - e. Titanium

你的代码应类似于以下代码示例。

```csharp
namespace StressTest
{
    public enum Material
    {
        StainlessSteel,
        Aluminum,
        ReinforcedConcrete,
        Composite,
        Titanium
    }
}
...
```

4. 在 Material 枚举下方，定义一个名为 CrossSection 的新枚举。该枚举应包含以下值：

- a. IBeam
- b. Box
- c. ZShaped
- d. CShaped

你的代码应类似于以下代码示例。

```csharp
namespace StressTest
{
    ...
    public enum CrossSection
    {
        IBeam,
        Box,
        ZShaped,
        CShaped
    }
}
...
```

5. 在 CrossSection 枚举下方，定义一个名为 TestResult 的新枚举。该枚举应包含以下值：

- a. Pass
- b. Fail

你的代码应类似于以下代码示例。

```csharp
namespace StressTest
{
    ...
    public enum TestResult
    {
        Pass,
        Fail
    }
    ...
}
```

6. 生成解决方案并更正任何错误：

- • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：检索枚举值

1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：

- • 在解决方案资源管理器中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

TestHarness 项目的目的是使你能够显示每个枚举中的值。当应用程序运行时，三个列表将填充为为每个枚举定义的值。用户可以从每个列表中选择一项，应用程序将从相应的枚举构建一个字符串。

2. 在任务列表中，找到 TODO - 从 UI 检索用户选择任务，然后双击此任务。此任务位于 MainWindow.xaml.cs 类中。

3. 删除注释，并向 selectionChanged 方法添加代码以执行以下任务：

- a. 创建一个名为 selectedMaterial 的 Material 对象，并将其初始化为 materials 列表框中 SelectedItem 属性的值。
- b. 创建一个名为 selectedCrossSection 的 CrossSection 对象，并将其初始化为 crosssections 列表框中 SelectedItem 属性的值。
- c. 创建一个名为 selectedTestResult 的 TestResult 对象，并将其初始化为 testresults 列表框中 SelectedItem 属性的值。

提示：ListBox 控件的 SelectedItem 属性具有 object 类型。在将此属性分配给枚举变量时，必须将其强制转换为相应的类型。

你的代码应类似于以下代码示例。

```csharp
if (materials.SelectedIndex == -1 ||
crosssections.SelectedIndex == -1 ||
testresults.SelectedIndex == -1)
{
    return;
}

Material selectedMaterial = (Material)materials.SelectedItem;
CrossSection selectedCrossSection =
(CrossSection)crosssections.SelectedItem;
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
...
```

### 任务 4：显示选择结果

1. 在 selectionChanged 方法中，在你在上一任务中添加的代码之后，添加一条语句来创建名为 selectionStringBuilder 的新 StringBuilder 对象。

你的代码应类似于以下代码示例。

```csharp
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
StringBuilder selectionStringBuilder = new StringBuilder();
...
```

2. 添加一个 switch 语句来计算 selectedMaterial 变量。在 switch 语句中，为 Material 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Material: <selectedMaterial>: * 追加到 selectionStringBuilder 对象。将此字符串中的文本 <selectedMaterial> 替换为下表中显示的 selectedMaterial 变量的相应值。

| Material 枚举值 | <selectedMaterial> 字符串 |
|---|---|
| Material.StainlessSteel | 不锈钢 |





| Material 枚举值 | <selectedMaterial> 字符串 |
|---|---|
| Material.Aluminum | 铝 |
| Material.ReinforcedConcrete | 钢筋混凝土 |
| Material.Composite | 复合材料 |
| Material.Titanium | 钛 |

您的代码应类似于以下代码示例。

```
... switch (selectedMaterial) {
    case Material.StainlessSteel:
        selectionStringBuilder.Append("Material: Stainless Steel, ");
        break;
    case Material.Aluminum:
        selectionStringBuilder.Append("Material: Aluminum, ");
        break;
    case Material.ReinforcedConcrete:
        selectionStringBuilder.Append(
            "Material: Reinforced Concrete, ");
        break;
    case Material.Composite:
        selectionStringBuilder.Append("Material: Composite, ");
        break;
    case Material.Titanium:
        selectionStringBuilder.Append("Material: Titanium, ");
        break;
} ...
```

- 3. 添加另一个 switch 语句来计算 selectedCrossSection 变量。在此 switch 语句中，为 CrossSection 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Cross-section: <selectedCrossSection>" 追加到 selectionStringBuilder 对象。使用以下表中显示的 selectedCrossSection 变量的相应值替换此字符串中的 "<selectedCrossSection>" 文本。

| Material 枚举值 | <selectedCrossSection> 字符串 |
|---|---|
| CrossSection.IBeam | I-Beam |
| CrossSection.Box | Box |
| CrossSection.ZShaped | Z-Shaped |
| CrossSection.CShaped | C-Shaped |

您的代码应类似于以下代码示例。

```
... switch (selectedCrossSection)
{
    case CrossSection.IBeam:
        selectionStringBuilder.Append("Cross-section: I-Beam, ");
        break;
    case CrossSection.Box:
        selectionStringBuilder.Append("Cross-section: Box, ");
        break;
    case CrossSection.ZShaped:
        selectionStringBuilder.Append("Cross-section: Z-Shaped, ");
        break;
    case CrossSection.CShaped:
        selectionStringBuilder.Append("Cross-section: C-Shaped, ");
        break;
}
...
```

- 4. 添加一个最终 switch 语句来计算 selectedTestResult 成员。在此 switch 语句中，为 TestResult 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 Result: <selectedTestResult> 追加到 selectionStringBuilder 对象。使用以下表中显示的选定 TestResult 变量的相应值替换此字符串中的 "selectedTestResult" 文本。

| Material 枚举值 | <selectedTestResult> 字符串 |
|---|---|

您的代码应类似于以下代码示例。

```
...
switch (selectedTestResult)
{
    case TestResult.Pass:
        selectionStringBuilder.Append("Result: Pass.");
        break;
    case TestResult.Fail:
        selectionStringBuilder.Append("Result: Fail.");
        break;
}
...
```

- 5. 在 selectionChanged 方法的末尾，添加代码以在 testDetails 标签的 Content 属性中显示使用 selectionStringBuilder 对象构建的字符串。

```
...
private void selectionChanged
    (object sender, SelectionChangedEventArgs e)
{
    ...
    testDetails.Content = selectionStringBuilder.ToString();
}
...
```

### 任务 5：测试解决方案

- 1. 生成应用程序并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”
- 3. 在 MainWindow 窗口中，在 Material 列表中单击 Titanium，在 CrossSection 列表中单击 Box，然后在 Result 列表中单击 Fail。

  在窗口底部，验证标签是否随您的选择更新。
- 4. 通过从所有三个列表中选择更多值进行实验，并验证每次更改时标签是否更新以反映更改。
- 5. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2：使用结构体建模简单类型

## 任务 1：打开 Structures 解决方案

- 在 E:\Labfiles\Lab 6\Ex2\Starter 文件夹中打开 Structures 解决方案：

  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex2\Starter 文件夹，单击 Structures.sln，然后单击“打开”。

## 任务 2：添加 TestCaseResult 结构体

- 1. 查看任务列表：

  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 声明结构”任务，然后双击此任务。此任务位于 StressTestTypes.cs 文件中。

- 3. 删除注释，然后声明一个名为 TestCaseResult 的新结构体。在 TestCaseResult 结构体中，添加以下成员：

  - a. 名为 Result 的 TestResult 对象。
  - b. 名为 ReasonForFailure 的 string 对象。

```
...
public struct TestCaseResult
{
    public TestResult Result;

    public string ReasonForFailure;
}
...
```

## 任务 3：将 TestCaseResult 对象数组添加到用户界面项目

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：

  - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml

此项目模拟运行压力测试并显示结果。它跟踪成功和失败测试的数量，并且对于每个失败的测试，它会显示失败原因。

- 2. 在任务列表中，找到“TODO - 声明 TestCaseResult 数组”任务，然后双击此任务。

- 3. 删除注释，然后声明一个名为 results 的新 TestCaseResult 对象数组。

```
...
public partial class MainWindow : Window
{
    TestCaseResult[] results;

    public MainWindow()
    {
    ...
    }
    ...
```

## 任务 4：使用数据填充 results 数组

- 1. 在 RunTests_Click 方法中，在清除 reasonsList 列表的语句之后，添加代码以初始化 results 数组。将数组长度设置为 10。

```
...
private void RunTests_Click(object sender, RoutedEventArgs e)
{
    reasonsList.Items.Clear();
    results = new TestCaseResult[10];
```

```
// Fill the array with 10 TestCaseResult objects.

int passCount = 0;
...
...
...
```

- 2. 在创建数组的语句下方，添加代码以遍历数组中的项，并使用 TestManager 类的静态 GenerateResult 方法返回的值填充每一项。GenerateResult 方法模拟运行压力测试，并返回一个 TestCaseResult 对象，该对象包含测试结果以及任何失败的原因。

```
...
for (int i = 0; i < results.Length; i++)
{
    results[i] = TestManager.GenerateResult();
}
...
...
```

## 任务 5：显示数组内容

- 找到注释“TODO - 显示 TestCaseResult 数据”。删除注释，然后添加代码以遍历 results 数组。对于数组中的每个值，执行以下任务：

  - a. 计算结果值。如果结果值是 TestResult.Pass，则递增 passCount 值。
  - b. 如果结果值是 TestResult.Fail，则递增 failCount 值，并将 ReasonForFailure 字符串添加到窗口中显示的 reasonsList 列表框。

注意：若要向列表框添加项，请使用 ListBox.Items.Add 方法，并将要添加到列表的项作为参数传递给该方法。

您的代码应类似于以下代码示例。





...
for (int i = 0; i < results.Length; i++)
{
    if (results[i].Result == TestResult.Pass)
        passCount++;
    else
    {
        failCount++;
        reasonsList.Items.Add(results[i].ReasonForFailure);
    }
}
...

## 任务 6：测试解决方案

- 1. 生成应用程序并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 3. 在 MainWindow 窗口中，单击“运行测试”。
  验证是否显示“成功”和“失败”消息。还要验证如果发生失败，是否在“失败”列表中出现一条消息。

- 4. 再次单击“运行测试”以模拟运行另一批测试并显示这些测试的结果。

- 5. 关闭应用程序，然后返回到 Visual Studio。

## 练习 3：使用类建模更复杂的类型

### 任务 1：打开 Classes 解决方案

- 在 E:\Labfiles\Lab 6\Ex3\Starter 文件夹中打开 Classes 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex3\Starter 文件夹，单击 Classes.sln，然后单击“打开”。

### 任务 2：定义 StressTestCase 类

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
  - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

此项目是前两个练习中的测试框架的扩展版本。除了模拟压力测试结果外，它还显示受测梁的详细信息。

- 2. 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。

- 3. 在任务列表中，找到“TODO - 添加 StressTestCase 类”任务，然后双击此任务。

- 4. 删除注释，然后添加代码以声明一个名为 StressTestCase 的公共类，并包含以下公共成员：
  - 一个名为 GirderMaterial 的 Material 对象。
  - 一个名为 CrossSection 的 CrossSection 对象。
  - 一个名为 LengthInMm 的整数。
  - 一个名为 HeightInMm 的整数。
  - 一个名为 WidthInMm 的整数。
  - 一个名为 TestCaseResult 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    public Material GirderMaterial;
    public CrossSection CrossSection;
    public int LengthInMm;
    public int HeightInMm;
    public int WidthInMm;
    public TestCaseResult TestCaseResult;
}
```

### 任务 3：向类添加参数化构造函数和默认构造函数

- 1. 在成员声明下方，为 StressTestCase 类添加一个接受以下参数的构造函数：
  - 一个名为 girderMaterial 的 Material 对象。
  - 一个名为 crossSection 的 CrossSection 对象。
  - 一个名为 lengthInMm 的整数。
  - 一个名为 heightInMm 的整数。
  - 一个名为 widthInMm 的整数。

在构造函数中，添加代码以将每个参数的值存储在相应的成员中。

> **提示：** 在构造函数中，为了明确哪些项是成员变量、哪些项是参数，请对所有成员变量使用 this 关键字（它表示当前对象）。

你的代码应类似于以下代码示例。

```
public StressTestCase(Material girderMaterial,
CrossSection crossSection,
int lengthInMm,
int heightInMm,
int widthInMm)
{
this.GirderMaterial = girderMaterial;
this.CrossSection = crossSection;
this.LengthInMm = lengthInMm;
this.HeightInMm = heightInMm;
this.WidthInMm = widthInMm;
}
```

- 2. 在构造函数上方，添加一个默认构造函数。

![](img/58e665958d3e4db56638a29e85f2aad9_462_0.png)

> **提示：** 默认构造函数是不接受任何参数并实现创建类默认实例功能的构造函数。

在默认构造函数中，使用参数化构造函数和以下表中显示的数据，以默认值初始化 StressTestCase 对象的成员。

| 参数名称 | 值 |
|---|---|
| girderMaterial | Material.StainlessSteel |
| crossSection | CrossSection.IBeam |
| lengthInMm | 4000 |
| heightInMm | 20 |
| widthInMm | 15 |

![](img/58e665958d3e4db56638a29e85f2aad9_462_1.png)

> **提示：** 请记住，可以使用以下代码示例中的语法直接从一个构造函数调用另一个构造函数。

```
public MyDefaultConstructor() : this(parameter1, parameter2, ...)
{
    ...
}
```

你的代码应类似于以下代码示例。

```
public TestCaseResult TestCaseResult;
public StressTestCase() : this(Material.StainlessSteel, CrossSection.IBeam, 4000, 20, 15)
{
}
```

### 任务 4：向类添加 PerformStressTest 和 GetStressTestResult 方法

- 1. 在类构造函数下方，添加代码以声明一个名为 PerformStressTest 的新方法。PerformStressTest 方法不应接受任何参数且不应返回值。

此方法将模拟执行压力测试，然后使用测试详细信息填充 StressTestCase 对象。

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
}
```

- 2. 在 PerformStressTest 方法中，创建一个名为 failureReasons 的字符串数组，包含以下值：
  - "Fracture detected"
  - "Beam snapped"
  - "Beam dimensions wrong"
  - "Beam warped"
  - "Other"

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    string[] failureReasons =
    {
        "Fracture detected",
        "Beam snapped",
        "Beam dimensions wrong",
        "Beam warped",
        "Other"
    };
}
```

- 3. 添加一条语句，调用 Utility 类的静态 Rand 方法的 Next 方法。将值 10 作为参数传递。

**注意：** Utility.Rand.Next 方法接受一个整数参数，然后返回介于零和该整数参数值之间的随机整数值。在此情况下，该方法将返回 0 到 9 之间的整数。

如果 Rand 方法返回的值为 9，请添加代码以执行以下任务：
  - 将 TestCaseResult.Result 成员值设置为 TestResult.Fail。
  - 使用参数值 5 调用 Utility.Rand.Next 方法。将结果存储在名为 failureCode 的新整数成员中。
  - 将 TestCaseResult.ReasonForFailure 值设置为 failureCode 值所指示的 failureReasons 数组中的值。

**注意：** 此代码模拟测试用例失败的 10% 概率。failureReasons 数组包含五种可能的失败原因，此代码会随机选择其中一种原因。

你的代码应类似于以下代码示例。

```
if (Utility.Rand.Next(10) == 9)
{
    TestCaseResult.Result = TestResult.Fail;
    int failureCode = Utility.Rand.Next(5);
    TestCaseResult.ReasonForFailure = failureReasons[failureCode];
}
```

- 4. 如果 Rand 方法返回的值不是 9，请添加代码以将 TestCaseResult.Result 成员值设置为 TestResult.Pass。

你的代码应类似于以下代码示例。

```
else
{
    TestCaseResult.Result = TestResult.Pass;
}
```

- 5. 在 PerformStressTest 方法下方，添加一个名为 GetStressTestResult 的公共方法，该方法不接受任何参数并返回一个 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
public TestCaseResult GetStressTestResult()
{
}
```

- 6. 在 GetStressTestResult 方法中，添加代码以返回对 TestCaseResult 成员的引用。

你的代码应类似于以下代码示例。

```
public TestCaseResult GetStressTestResult()
{
    return TestCaseResult;
}
```

### 任务 5：重写 ToString 方法以返回自定义字符串表示形式

- 1. 在 GetStressTestResult 方法下方，添加以下名为 ToString 的公共方法。

> **注意：** 此方法重写从 object 类型继承的 ToString 方法。你将在后续模块中了解更多关于继承的内容。





public class StressTestCase
{
    ...
    public override string ToString()
    {
        ...
    }
    ...
}

- 2. 在 ToString 方法中，添加代码以返回具有以下代码示例中所示格式的字符串，其中尖括号内的每个值都替换为类中的相应成员。

```
Material: <girderMaterial>, CrossSection: <crossSection>, Length: <lengthInM>mm, Height: <heightInM>mm, Width:<widthInM>mm.
```

提示：使用 String.Format 方法构建字符串。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    public override string ToString()
    {
        return String.Format("Material: {0}, CrossSection: {1},
Length: {2}mm, Height: {3}mm, Width: {4}mm",
GirderMaterial.ToString(),
CrossSection.ToString(),
LengthInMm,
HeightInMm,
WidthInMm);
    }
    ...
}
```

## 任务 6：创建 StressTestCase 对象数组

- 1. 在任务列表中，找到“TODO - 创建示例 StressTestCase 对象数组”任务，然后双击此任务。此任务位于 MainWindow.xaml.cs 类中。

- 2. 删除注释，并添加一个名为 CreateTestCases 的私有方法。CreateTestCases 方法不应接受任何参数，并应返回一个 StressTestCase 对象数组。你的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
        ...
    }
}
```

- 3. 在 CreateTestCases 方法中，添加代码以创建一个名为 stressTestCases 的 StressTestCase 对象数组。该数组应能容纳 10 个对象。你的代码应类似于以下代码示例。

```
...
private StressTestCase[] CreateTestCases()
{
    StressTestCase[] stressTestCases = new StressTestCase[10];
}
...
```

- 4. 添加代码以生成 10 个 StressTestCase 对象，并将每个对象存储在 stressTestCases 数组中。使用以下表格确定要为每个实例传递给构造函数的参数。

| 数组位置 | 材料 | 截面 | 长度 | 高度 | 宽度 |
|---|---|---|---|---|---|
| 0 | 使用默认构造函数 | | | | |
| 1 | Material.Composite | CrossSection.CShaped | 3500 | 100 | 20 |
| 2 | 使用默认构造函数 | | | | |
| 3 | Material.Aluminium | CrossSection.Box | 3500 | 100 | 20 |
| 4 | 使用默认构造函数 | | | | |
| 5 | Material.Titanium | CrossSection.CShaped | 3600 | 150 | 20 |
| 6 | Material.Titanium | CrossSection.ZShaped | 4000 | 80 | 20 |
| 7 | Material.Titanium | CrossSection.Box | 5000 | 90 | 20 |
| 8 | 使用默认构造函数 | | | | |
| 9 | Material.StainlessSteel | CrossSection.Box | 3500 | 100 | 20 |

你的代码应类似于以下代码示例。

```
private StressTestCase[] CreateTestCases()
{
    ...
    stressTestCases[0] = new StressTestCase();
    stressTestCases[1] = new StressTestCase()
    (Material.Composite, CrossSection.CShaped, 3500, 100, 20);
    stressTestCases[2] = new StressTestCase();
    stressTestCases[3] = new StressTestCase()
    (Material.Aluminum, CrossSection.Box, 3500, 100, 20);
    stressTestCases[4] = new StressTestCase();
    stressTestCases[5] = new StressTestCase()
    (Material.Titanium, CrossSection.CShaped, 3600, 150, 20);
    stressTestCases[6] = new StressTestCase()
    (Material.Titanium, CrossSection.ZShaped, 4000, 80, 20);
    stressTestCases[7] = new StressTestCase()
    (Material.Titanium, CrossSection.Box, 5000, 90, 20);
    stressTestCases[8] = new StressTestCase();
    stressTestCases[9] = new StressTestCase()
    (Material.StainlessSteel, CrossSection.Box, 3500, 100, 20);
}
```

- 5. 在方法末尾，返回 stressTestCases 数组。

你的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
        ...
        return stressTestCases;
    }
    ...
}
```

## 任务 7：显示 StressTestCases 集合

- 1. 在任务列表中，找到“TODO - 遍历 StressTestCase 示例并显示结果”任务，然后双击此任务。此任务位于 doTests_Click 方法中，该方法在用户单击“运行压力测试”时运行。

- 2. 删除注释，然后添加代码以调用 CreateTestCases 方法。将方法调用的结果存储在一个名为 stressTestCases 的新 StressTestCase 对象数组中。你的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    testList.Items.Clear();
    resultList.Items.Clear();
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
}
...
```

- 3. 添加代码以创建一个名为 currentTestCase 的 StressTestCase 对象和一个名为 currentTestResult 的 TestCaseResult 对象。你将稍后添加代码来实例化这些对象。你的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
    StressTestCase currentTestCase;
    TestCaseResult currentTestResult;
}
...
```

- 4. 添加代码以遍历 stressTestCases 数组中的 StressTestCase 对象。对于每个 StressTestCase 对象，添加代码以执行以下任务：

  - a. 将 currentTestCase 对象设置为引用该 StressTestCase 对象。
  - b. 在 currentTestCase 对象上调用 currentTestCase.PerformStressTest 方法。
  - c. 将 currentTestCase 对象添加到窗口中显示的 testList 列表。
  - d. 调用 currentTestCase.GetStressTestResult 方法，并将结果存储在 currentTestResult 对象中。
  - e. 向窗口中显示的 resultList 列表框添加一个字符串。该字符串应由 currentTestResult.Result 值和 currentTestResult.ReasonForFailure 消息组成。

你的代码应类似于以下代码示例。

```
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentTestCase = stressTestCases[i];
    currentTestCase.PerformStressTest();
    testList.Items.Add(currentTestCase);
    currentTestResult = currentTestCase.GetStressTestResult();
    resultList.Items.Add(currentTestResult.Result + " " +
    currentTestResult.ReasonForFailure);
}
```

## 任务 8：测试解决方案

- 1. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 3. 在主调试窗口中，单击“运行压力测试”。

验证“已测试的梁列表”包含不同梁组成的列表，且“结果列表”包含一系列测试结果。

- 4. 再次单击“运行压力测试”。你应该会看到一组不同的结果。

- 5. 关闭应用程序，然后返回到 Visual Studio

## 任务 9：检查并运行单元测试

- 1. 在任务列表中，找到“TODO - 检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。

- 2. 检查 StressTestCaseConstructorTest 方法。
  该方法使用带参数的构造函数创建一个使用定义值的新 StressTestCase 对象。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与传递给构造函数的值匹配。

- 3. 检查 StressTestCaseConstructorTest1 方法。
  该方法使用默认构造函数创建一个新的 StressTestCase 对象，不传递任何参数。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与预期的默认值匹配。

- 4. 检查 GetStressTestResultTest 方法。
  该方法创建一个新的 StressTestCase 对象，然后通过调用 StressTestCase.GetStressTestResult 方法检索一个 TestCaseResult 对象。然后，测试方法使用 Assert 语句来确保 TestCaseResult.Result 和 TestCaseResult.ReasonForFailure 属性包含预期的值。

- 5. 检查 PerformStressTestTest 方法。
  该方法创建一个 StressTestCase 对象，调用 PerformStressTest 方法，然后检索 TestCaseResult 对象。然后，该方法检查如果测试失败，TestCaseResult.ReasonForFailure 成员是否包含一些文本。如果测试通过，该方法使用 Assert 语句验证 ReasonForFailure 成员是否不包含任何数据。该方法迭代 30 次。

- 6. 检查 ToStringTest 方法。
  该方法创建一个默认的 StressTestCase 对象，然后验证该对象的 ToString 方法是否返回包含正确详细信息的字符串。

- 7. 运行解决方案中的所有测试，并验证所有测试是否都成功执行：



- 在“生成”菜单上，单击“生成解决方案”。
- 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
- 等待测试运行，并在“测试结果”窗口中，验证所有测试均已通过。

## 练习 4：使用可为 null 的结构

### 任务 1：打开 NullableStructs 解决方案

- 在 E:\Labfiles\Lab 6\Ex4\Starter 文件夹中打开 NullableStructs 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex4\Starter 文件夹，单击 NullableStructs.sln，然后单击“打开”。

### 任务 2：修改 TestCaseResult 字段以使其可为 null

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
- 在任务列表中，找到 TODO - 使 TestCaseResult 可为 null 任务，然后双击此任务。此任务位于 StressTestTypes 类中。
- 删除注释，然后修改 TestCaseResult 成员定义以允许其存储 null 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? TestCaseResult;
...
```

### 任务 3：修改带参数的构造函数以初始化 TestCaseResult 成员

- 在 StressTestCase 带参数的构造函数中，删除注释 TODO – 将 TestCaseResult 初始化为 null，然后添加代码以将 TestCaseResult 成员初始化为 null。

你的代码应类似于以下代码示例。

```
...
public StressTestCase(Material girdlerMaterial,
CrossSection crossSection,
int LengthInNm,
int heightInNm,
int widthInNm)
{
this.GirdlerMaterial = girdlerMaterial;
this.CrossSection = crossSection;
this.LengthInNm = lengthInNm;
this.HeightInNm = heightInNm;
this.WidthInNm = widthInNm;
this.TestCaseResult = null;
}
...
```

### 任务 4：修改 PerformStressTest 方法

- 在 PerformStressTest 方法中，删除注释 TODO – 更新 PerformStressTest 方法并使用可为 null 的类型，然后添加代码以声明名为 currentTestCase 的新 TestCaseResult 变量。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
TestCaseResult currentTestCase = new TestCaseResult();
// List of possible reasons for a failure.
string[] failureReasons = { "Fracture detected",
...
}
...
```

- 修改 if 语句以执行以下任务：
  - 在所有情况下，修改 **currentTestCase** 对象，而不是 **TestCaseResult** 成员。
  - 在 **if** 块的末尾，将 **currentTestCase** 对象分配给 **TestCaseResult** 成员。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        currentTestCase.Result = TestResult.Fail;
        currentTestCase.ReasonForFailure =
            failureReasons[Utility.rand.Next(5)];
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

- 修改 **else** 块以执行以下任务：
  - 修改 **currentTestCase** 对象，而不是 **TestCaseResult** 成员。
  - 在 **if** 块的末尾，将 **currentTestCase** 对象存储在 **TestCaseResult** 成员中。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    else
    {
        currentTestCase.Result = TestResult.Pass;
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

### 任务 5：修改 GetStressTestResult 方法

- 在 GetStressTestResult 方法中，修改方法定义以返回可为 null 的 TestCaseResult 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
} ...
```

### 任务 6：修改 GetStressTestResult 方法调用

- 在任务列表中，找到 TODO - 修改对 GetStressTestResult 方法的调用以处理 null 任务，然后双击此任务。
- 删除注释，然后修改代码以创建名为 currentTestResult 的可为 null 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
...
```

- 在 for 块中，在从 currentStressTest.GetStressTestResult 方法检索 currentTestResult 对象的值后，添加代码以检查 currentTestResult 对象是否包含值。如果存在值，则添加包含 StressTestResult Result 和 ReasonForFailure 属性的字符串到 resultList 框中。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentTestResult = currentStressTest.GetStressTestResult();
    resultList.Items.Add(currentTestResult.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
{
    resultList.Items.Add(
        currentTestResult.Value.Result.ToString() + " " +
        currentTestResult.Value.ReasonForFailure);
}
```

### 任务 7：测试解决方案

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。
- 在 MainWindow 窗口中，单击“运行压力测试”。
  验证应用程序的功能与之前相同。
- 关闭应用程序，然后返回到 Visual Studio。

### 任务 8：更新单元测试

- 在任务列表中，找到 TODO - 检查并运行已更新以处理可为 null 类型的单元测试 任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。

> 注：大多数测试用例与练习 3 中的相同。唯一的更改在于 GetStressTestResult 和 PerformStressTestTest 方法。

- 检查 GetStressTestResult 方法。

此方法创建一个新的 StressTestCase 对象。然后它对 GetStressTestResult 方法调用的结果上的 HasValue 属性进行求值，以验证该属性不包含值。测试随后调用 PerformStressTest 方法，该方法在 StressTestCase 对象中生成一个 TestCaseResult 值。测试方法再次对 HasValue 属性进行求值，以验证现在存在一个值。

- 检查 PerformStressTestTest 方法的更改。

此方法创建一个 StressTestCase 对象，然后在该对象上调用 PerformStressTest 方法。该方法在 StressTestCase 对象上调用 GetStressTestResult 方法，并将结果存储在局部可为 null 的 TestCaseResult 对象中。然后该方法使用 Assert 语句对 TestCaseResult 对象的 HasValue 属性进行求值，以验证结果不为 null。然后该方法对 TestCaseResult 对象的 Value 属性进行求值，以确定结果是指示压力测试失败还是通过。如果压力测试失败，则使用 Assert 语句验证 ReasonForFailure 字符串包含一个值。如果压力测试通过，则使用 Assert 语句验证 ReasonForFailure 字符串为 null。该方法迭代 30 次。

- 运行解决方案中的所有测试，并验证所有测试均已成功执行：
  - 在“生成”菜单上，单击“生成解决方案”。
  - 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - 等待测试运行，并在“测试结果”窗口中，验证所有测试均已通过。
- 关闭 Visual Studio：
  - 在“文件”菜单上，单击“退出”。

## 模块 7

## 实验答案：封装数据和方法

### 内容：

- 练习 1：隐藏数据成员 2
- 练习 2：使用静态成员共享数据 7
- 练习 3：实现扩展方法 14




## Lab 7: 封装数据和方法

## 练习 1: 隐藏数据成员

### 任务 1: 打开 StressTesting 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
    - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 7\Ex1\Starter 文件夹中的 StressTesting 解决方案：
    - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
    - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex1\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2: 将 StressTestCase 类中的字段声明为私有

- 1. 查看任务列表：
    - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
    - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 修改 StressTestCase 类以使成员为私有”任务，然后双击此任务。此任务位于 StressTestCase 类中。
- 3. 在 StressTestCase 类中，删除“TODO - 修改 StressTestCase 类以使成员为私有”注释，然后修改每个字段定义以使所有字段都为私有。

你的代码应类似于以下代码示例。

```
...
```

```
/// <summary>
/// Girders material type (enumeration type)
/// </summary>
private Material girderMaterial;

/// <summary>
/// Girders cross-section (enumeration type)
/// </summary>
private CrossSection crossSection;

/// <summary>
/// Girders Length in millimeters
/// </summary>
private int lengthInMm;

/// <summary>
/// Girders height in millimeters
/// </summary>
private int heightInMm;

/// <summary>
/// Girders width in millimeters
/// </summary>
private int widthInMm;

/// <summary>
/// Details of test result (structure type)
/// Made nullable
/// </summary>
private TestCaseResult? testCaseResult;
...
```

### 任务 3: 生成项目并更正错误

- 1. 生成项目，然后查看错误列表。

项目应生成失败，因为测试 harness 项目中 `doTests_Click` 方法中的代码尝试访问现在为私有的 `StressTestCase` 类中的字段：

- a. 在“生成”菜单上，单击“生成解决方案”。
- b. 如果错误列表未自动显示，在“视图”菜单上，单击“错误列表”。
- c. 如果错误列表未显示错误，在错误列表窗格中，单击“错误”。

- 2. 注释掉导致错误列表中显示的错误的代码。这些错误是由 doTests_Click 方法中的六条语句引起的：

- a. 在错误列表中，双击第一个错误。此错误位于 StressTest 测试 harness 解决方案中，在 MainWindow.xaml.cs 文件中。

- b. 在 MainWindow 类中，在 doTests_Click 方法中，注释掉引发错误的六行代码。

你的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    //Material m = stc.girderMaterial;
    //CrossSection c = stc.crossSection;
    //int l = stc.lengthInMm;
    //int h = stc.heightInMm;
    //int w = stc.widthInMm;
    //tcr = stc.testCaseResult.Value;
    stc.PerformStressTest();
    ...
}
...
```

### 任务 4: 更新单元测试以解决错误

- 1. 在“生成”菜单上，单击“生成解决方案”。仍应有一些错误。剩余错误位于单元测试项目中。

- 2. 在任务列表中，找到“TODO - 更新单元测试以解决错误”任务，然后双击此任务。此任务位于 StressTestCaseTest 单元测试类中。

- 3. 在 StressTestCaseConstructorTest 方法中，注释掉引起错误的五个 Assert 语句。

你的代码应类似于以下代码示例。

```
...
public void StressTestCaseConstructorTest()
{
    ...
    //Assert.AreEqual(Material.Composite, target.girderMaterial);
    //Assert.AreEqual(CrossSection.CShaped, target.crossSection);
```

```
//Assert.AreEqual(5000, target.lengthInMm);
//Assert.AreEqual(32, target.heightInMm);
//Assert.AreEqual(18, target.widthInMm);
}
...
```

- 4. 通过执行以下任务更新方法，以验证构造的对象包含正确的成员值：

> 提示：你无法直接访问成员数据，因为你刚刚声明了私有成员。ToString 方法返回包含成员数据的对象的字符串表示形式。

- a. 在实例化目标对象之前，声明一个名为 expected 的新字符串，并用表示测试预期结果的以下数据填充该字符串。

```
Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed
```

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest()
{
...
string expected = "Material: Composite, CrossSection: CShaped,
Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed";
StressTestCase target = new StressTestCase(
crossSection,
lengthInMm,
heightInMm,
widthInMm);
...
}
```

- b. 在方法末尾，添加一个 Assert 语句，检查 expected 字符串是否与 target.ToString 方法的输出匹配。

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest()
{
    ...
    StressTestCase target = new StressTestCase(
        girderMaterial,
        crossSection,
        lengthInMm,
        heightInMm,
        widthInMm);
    ...
    Assert.AreEqual(expected, target.ToString());
}
```

- 5. 通过执行以下任务更新 `StressTestCaseConstructorTest1` 方法并解决错误：

- a. 注释掉五个现有的 `Assert` 语句。

- b. 在方法创建 `target` 对象之前，创建一个包含默认 `StressTestCase` 类预期结果的新字符串。此字符串与前一个测试期望的字符串相同。

- c. 在方法末尾，添加一个 `Assert` 语句，检查 expected 字符串是否与 `target.ToString` 方法的输出匹配。

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest1()
{
    string expected = "Material: StainlessSteel, CrossSection: IBeam, Length: 400mm, Height: 20mm, Width: 15mm, No Stress Test Performed";
    StressTestCase target = new StressTestCase();
    //Assert.AreEqual(Material.StainlessSteel, target.girderMaterial);
    //Assert.AreEqual(CrossSection.IBeam, target.crossSection);
    //Assert.AreEqual(4000, target.lengthInMm);
    //Assert.AreEqual(20, target.heightInMm);
    //Assert.AreEqual(15, target.widthInMm);
    Assert.AreEqual(expected, target.ToString());
}
```

- 6. 重新生成解决方案并更正任何错误：

- * 在 **“生成”** 菜单上，单击 **“生成解决方案”**。

- 7. 运行解决方案中的所有测试，然后验证所有测试都成功执行：

- a. 在 **“测试”** 菜单上，指向 **“运行”**，然后单击 **“解决方案中的所有测试”**。

- b. 等待测试运行，并在“测试结果”窗口中，验证所有测试都通过。

## 练习 2: 使用静态成员共享数据

### 任务 1: 打开 StressTesting 解决方案

- 打开 E:\Labfiles\Lab 7\Ex2\Starter 文件夹中的 StressTesting 解决方案。此解决方案包含 StressTestCase 类的副本，其中公共属性已设为私有：
    - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
    - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex2\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2: 创建结构体以保存成功和失败的次数

- 1. 查看任务列表：
    - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
    - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 创建 TestStatistics 结构体”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 3. 删除“TODO - 创建 TestStatistics 结构体”注释，然后定义一个名为 TestStatistics 的新公共结构体，该结构体具有以下私有成员：

    - a. 一个名为 numberOfTestsPerformed 的整数。
    - b. 一个名为 numberOfFailures 的整数。

你的代码应类似于以下代码示例。

```
... public struct TestStatistics
{
    private int numberOfTestsPerformed;
    private int numberOfFailures;
}
```




- 4. 向 `TestStatistics` 结构体添加名为 `IncrementTests` 的方法。该方法应接受名为 `success` 的布尔参数，但不返回值。向方法中添加代码以执行以下任务：

  - a. 递增 `numberOfTestsPerformed` 成员。

  - b. 如果 `success` 参数为 false，则递增 `numberOfFailures` 成员。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    private int numberOfFailures;

    public void IncrementTests(bool success)
    {
        numberOfTestsPerformed++;
        if (success)
            numberOfFailures++;
    }
}
```

- 5. 在 `IncrementTests` 方法下方，添加名为 `GetNumberOfTestsPerformed` 的方法。该方法不应接受任何参数，并应返回一个整数值。向方法中添加代码以返回 `numberOfTestsPerformed` 成员的值。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfTestsPerformed()
    {
        return numberOfTestsPerformed;
    }
}
```

- 6. 在 `GetNumberOfTestsPerformed` 方法下方，添加名为 `GetNumberOfFailures` 的方法。该方法不应接受任何参数，并应返回一个整数值。向方法中添加代码以返回 `numberOfFailures` 成员的值。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfFailures()
    {
        return numberOfFailures;
    }
}
```

- 7. 在 `GetNumberOfFailures` 方法下方，添加名为 `ResetCounters` 的内部方法。该方法不应接受任何参数且不返回值。向方法中添加代码以将 `numberOfFailures` 和 `numberOfTestsPerformed` 成员都设置为零。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    internal void ResetCounters()
    {
        numberOfFailures = 0;
        numberOfTestsPerformed = 0;
    }
}
```

- 8. 生成项目并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## Task 3: 修改 StressTestCase 类以包含 TestStatistics 对象

- 1. 在任务列表中，找到“向 StressTestCase 类添加 TestStatistics 字段和方法”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 2. 删除“向 StressTestCase 类添加 TestStatistics 字段和方法”注释，然后声明一个新的私有静态成员，类型为 TestStatistics，名为 statistics。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private TestCaseResult? testCaseResult;
    private static TestStatistics statistics;
    ...
}
```

- 3. 在 statistics 成员声明下方，添加名为 GetStatistics 的公共静态方法。该方法不应接受任何参数，但应返回一个 TestStatistics 对象。向方法中添加代码以返回 statistics 成员的值。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private static TestStatistics statistics;
    public static TestStatistics GetStatistics()
    {
        return statistics;
    }
    ...
}
```

- 4. 在 GetStatistics 方法下方，添加名为 ResetStatistics 的公共静态方法。该方法不应接受任何参数且不应返回值。向方法中添加代码以在 statistics 成员上调用 ResetCounters 方法。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    public static TestStatistics GetStatistics()
    {
        return statistics;
    }

    public static void ResetStatistics()
    {
        statistics.ResetCounters();
    }
    ...
}
```

- 5. 在任务列表中，找到“更新 PerformStressTest 方法以处理统计信息”任务，然后双击此任务。此方法位于 StressTestCase 类中。

- 6. 删除“更新 PerformStressTest 方法以处理统计信息”注释，并在 PerformStressTest 方法中添加代码，以在测试通过或失败时在 statistics 成员上调用 IncrementTests 方法。如果测试通过，请将 true 值指定为 IncrementTests 方法的参数。如果测试失败，请将 false 值指定为 IncrementTests 方法的参数。

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        ...
        tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
        statistics.IncrementTests(false);
    }
    else
    {
        tcr.result = TestResult.Pass;
        statistics.IncrementTests(true);
    }
    ...
}
```

## Task 4: 在用户界面中显示统计信息

- 1. 在任务列表中，找到“更新 UI 以显示统计信息”任务，然后双击此任务。此任务位于 MainWindow 类中，在 doTests_Click 方法的末尾。

- 2. 在 doTests_Click 方法的末尾，删除注释并添加代码以执行以下任务：

  - a. 创建一个名为 statistics 的新 TestStatistics 对象。使用调用 StressTestCase GetStatistics 方法所返回的值初始化该对象。

  - b. 在 statisticsLabel1 标签中，显示消息“测试数量: <tests>, 失败数量: <failures>”，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

**提示:** 设置 Label 控件的 Content 属性以在该控件中显示消息。

  - c. 在 statistics 对象上调用 IncrementTests 方法，并传递 true 作为参数。

  - d. 在 StressTestCase 对象上调用静态 GetStatistics 方法，并将结果存储在 statistics 变量中。

  - e. 在 statisticsLabel2 标签中，显示消息“测试数量: <tests>, 失败数量: <failures>”，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

**注意:** 这演示了按值传递或返回的原则。当代码首次调用 GetStatistics 方法时，会从 StressTestCase 对象返回一个值的副本。因此，当代码调用 IncrementTests 方法时，更新是在副本值上执行，而不是在原始值上执行。当第二次调用 GetStatistics 方法时，会检索原始值的另一个副本；因此，两个标签将显示相同的值。

你的代码应类似于以下代码示例。

```
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    TestStatistics statistics = StressTestCase.GetStatistics();
    statisticsLabel1.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
    statistics = StressTestCase.GetStatistics();
    statisticsLabel2.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
}
```

## Task 5: 测试解决方案

- 1. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：

  - • 在“调试”菜单上，单击“启动不调试”。

- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后检查统计标签，两个标签都应显示相同的值。

- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## Task 6: 检查并运行 TestStatistics 类的单元测试

- 1. 在任务列表中，找到“检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestClass_TestStatisticsTest 文件中。

- 2. 检查 GetNumberOfFailuresTest 方法。
   此方法创建一个名为 target 的新 TestStatistics 对象，然后两次调用 IncrementTests 方法，传递 false 作为参数。然后，该方法从 TestStatistics 对象中检索失败数量，并使用 Assert 语句验证该值是否正确。

- 3. 检查 GetNumberOfTestsPerformed 方法。
   此方法创建一个名为 target 的新 TestStatistics 对象，然后三次调用 IncrementTests 方法。然后，该方法从 TestStatistics 对象中检索已执行的测试数量，并使用 Assert 语句验证该值是否正确。

- 4. 检查 IncrementTestsTest 方法。
   此方法创建一个名为 target 的 TestStatistics 对象，然后在该对象上四次调用 IncrementTests 方法。然后，该方法从 target 对象中检索已执行的测试数量，并使用 Assert 语句验证该值是否正确。

- 5. 运行解决方案中的所有测试，然后验证所有测试都成功执行：

  - a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。

  - b. 等待测试运行，并在“测试结果”窗口中验证所有测试都通过。





## 练习 3：实现扩展方法

### 任务 1：打开 StressTesting 解决方案

- 在 E:\Labfiles\Lab 7\Ex3\Starter 文件夹中打开 StressTesting 解决方案。此解决方案包含上一练习的解决方案副本：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex3\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2：定义新扩展方法

- 1. 在 StressTest 项目中，添加一个名为 Extensions 的新公共静态类，在名为 Extensions.cs 的文件中：
- a. 在“解决方案资源管理器”中，右键单击 StressTest 项目，指向“添加”，然后单击“类”。
- b. 在“添加新项 - StressTest”对话框中，在“名称”框中，键入 Extensions，然后单击“添加”。
- c. 修改 Extensions 类定义。此类应为公共静态类。
- 2. 在 Extensions 类中，添加一个名为 ToBinaryString 的新公共静态扩展方法。该方法应接受一个名为 i 的 64 位整数参数，并返回一个字符串值。

提示：若要指示方法是扩展方法，请使用 this 关键字作为参数前缀。

提示：可以使用 long 作为 System.Int64 类型的别名。

你的代码应类似于以下代码示例。

```
public static class Extensions
{
    public static string ToBinaryString(this long i)
    {
    }
}
```

- 3. 在 ToBinaryString 方法中，添加代码以创建一个字符串，该字符串保存传递给 i 整数的 64 位整数值的二进制表示形式，并返回此字符串。

你的代码应类似于以下代码示例。

```
public static string ToBinaryString(this System.Int64 i)
{
    long remainder = 0;
    StringBuilder binary = new StringBuilder("");
    while (i > 0)
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    return binary.ToString();
}
```

### 任务 3：修改 TestCaseResult 结构体以包含 long 字段

- 1. 查看任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 修改 TestCaseResult 结构体”任务，然后双击此任务。此任务位于 TestCaseResult 结构体中。

- 3. 在 TestCaseResult 结构体中，删除注释，并添加一个名为 failureData 的 long 类型公共字段。

你的代码应类似于以下代码示例。

```
public struct TestCaseResult
{
    ...
    public string reasonForFailure;
    public long failureData;
}
```

### 任务 4：修改 PerformStressTest 方法

- 1. 在任务列表中，找到“TODO - 更新 PerformStressTest 方法”任务，然后双击此任务。此任务位于 StressTestCase 类的 PerformStressTest 方法中。

- 2. 在 PerformStressTest 方法中，删除“TODO - 更新 PerformStressTest 方法”注释，然后添加代码，使用随机数更新 TestCaseResult 对象的 failureData 成员，以模拟从压力测试设备检索的数据。

提示：使用 Utility 静态类的 Rand 成员生成随机数。此方法包含一个名为 Next 的方法，该方法返回指定范围内的随机数。将 int.MaxValue 作为参数传递给 Next 方法，以生成 0 到该值之间的随机数。int.MaxValue 字段指定整数类型支持的最大值。

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    ...
    tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
    tcr.failureData = Utility.Rand.Next(int.MaxValue);
    statistics.IncrementTests(false);
    ...
}
```

### 任务 5：显示失败数据

- 1. 在任务列表中，找到“TODO - 更新 UI 以显示二进制字符串”任务，然后双击此任务。此任务位于 MainWindow 类的 doTests_Click 方法中。

- 2. 修改 doTests_Click 方法，将 failureData 成员中包含的二进制数据追加到在用户界面中显示的失败信息；在添加到 resultList.Items 集合的字符串末尾追加一个空格字符，后跟 ToBinaryString 方法调用的结果。

你的代码应类似于以下代码示例。

```
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    {
    ...
    if (stc.GetStressTestResult().HasValue)
    {
    tcr = (TestCaseResult)stc.GetStressTestResult().Value;

    // Modified in Exercise 3 to use extension method.
    resultList.Items.Add(tcr.result.ToString()
    + " " + tcr.reasonForFailure
    + " " + tcr.failureData.ToBinaryString());
    }
    ...
    }
```

### 任务 6：测试解决方案

- 1. 生成解决方案并更正任何错误：
- • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
- • 在“调试”菜单上，单击“启动不调试”。

- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后验证当发生错误时，二进制数据会显示在失败原因之后。

- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

### 任务 7：检查并运行单元测试

- 1. 在任务列表中，找到“TODO - 审查并运行单元测试”任务，然后双击此任务。此任务位于 ExtensionsTest 类中。

- 2. 检查 ToBinaryStringTest 方法。此方法创建一个值为 8 的 long 变量 i，然后创建一个值为 "1000" 的字符串变量 expected。该方法随后在 long 变量 i 上调用 ToBinaryString 扩展方法，并将结果存储在名为 actual 的字符串中。该方法随后使用 Assert 语句验证 expected 和 actual 值是否相同。该方法随后将 long 变量 i 更新为值 10266，并将 expected 变量更新为二进制表示形式 "10100000011010"。接下来，它直接调用 ToBinaryString 方法，将 long 变量 i 作为参数传递，并将方法调用的结果存储在 actual 变量中。该方法使用第二个 Assert 语句验证 expected 和 actual 值是否相同。

- 3. 运行解决方案中的所有测试，然后验证所有测试是否均已成功执行：

- a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。

- b. 等待所有测试运行完毕，并在“测试结果”窗口中验证所有测试是否均已通过。

## 模块 8

## 实验室答案键：从类继承和实现接口

内容：

- 练习 1：定义接口 2

- 练习 2：实现接口 5

- 练习 3：创建抽象类 18

## 实验室 8：从类继承和实现接口

## 练习 1：定义接口

### 任务 1：打开启动项目

- 1. 以 Student 身份使用密码 Pa$5w0rd 登录到 10266A-GEN-DEV 计算机。

- 2. 打开 Microsoft Visual Studio 2010：
- • 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

- 3. 从 E:\Labfiles\Lab 8\Snippets 文件夹导入代码片段。
- a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
- b. 在“代码片段管理器”对话框中，在“语言”下拉列表中，单击“Visual C#”。
- c. 在“代码片段管理器”对话框中，单击“添加”。
- d. 在“代码片段目录”对话框中，浏览到 E:\Labfiles\Lab 8\Snippets 文件夹，然后单击“选择文件夹”。
- e. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 在 E:\Labfiles\Lab 8\Ex1\Starter 文件夹中打开 Module8 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 8\Ex1\Starter 文件夹，单击 Module8.sln，然后单击“打开”。

### 任务 2：创建 IMeasuringDevice 接口

- 1. 打开 IMeasuringDevice 代码文件：
- • 在“解决方案资源管理器”中，双击 IMeasuringDevice.cs。





- 2. 在 MeasuringDevice 命名空间中，声明 IMeasuringDevice 接口。IMeasuringDevice 接口必须可供其他程序集中的代码访问。你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
    }
}
```

- 3. 向接口添加名为 MetricValue 且返回 decimal 值的方法。该方法不应采用任何参数。添加描述方法用途的注释。你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
        /// <summary>
        /// Converts the raw data collected by the measuring device
        /// into a metric value.
        /// </summary>
        /// <returns>The latest measurement from the device converted
        /// to metric units.</returns>
        decimal MetricValue();
    }
}
```

- 4. 向接口添加名为 ImperialValue 且返回 decimal 值的方法。该方法不应采用任何参数。添加描述方法用途的注释：

- 将以下代码示例中的代码添加到接口。

```
/// <summary>
/// Converts the raw data collected by the measuring device into an
/// imperial value.
/// </summary>
/// <returns>The latest measurement from the device converted to
/// imperial units.</returns>
decimal ImperialValue();
```

- 5. 向接口添加名为 StartCollecting 且无返回类型的方法。该方法不应采用任何参数。添加描述方法用途的注释：

- 将以下代码示例中的代码添加到接口。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
void StartCollecting();
```

- 6. 向接口添加名为 StopCollecting 且无返回类型的方法。该方法不应采用任何参数。添加描述方法用途的注释：

- 将以下代码示例中的方法添加到接口。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
void StopCollecting();
```

- 7. 向接口添加名为 GetRawData 且返回整型数组返回类型的方法。该方法不应采用任何参数。添加描述方法用途的注释：

- 将以下代码示例中的方法添加到接口。

```
/// <summary>
/// Enables access to the raw data from the device in whatever units
/// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
int[] GetRawData();
```

- 8. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

本练习结束时，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
        /// <summary>
        /// Converts the raw data collected by the measuring device
        /// into a metric value.
        /// </summary>
        /// <returns>The latest measurement from the device converted
        /// to metric units.</returns>
        decimal MetricValue();

        /// <summary>
        /// Converts the raw data collected by the measuring device
        /// into an imperial value.
        /// </summary>
        /// <returns>The latest measurement from the device converted
        /// to imperial units.</returns>
        decimal ImperialValue();

        /// <summary>
        /// Starts the measuring device.
        /// </summary>
        void StartCollecting();

        /// <summary>
        /// Stops the measuring device.
        /// </summary>
        void StopCollecting();

        /// <summary>
        /// Enables access to the raw data from the device in whatever
        /// units are native to the device.
        /// </summary>
        /// <returns>The raw data from the device in native format.</returns>
        int[] GetRawData();
    }
}
```

## 练习 2：实现接口

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 8\Ex2\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 1 中的已完成接口和练习 2 的骨架代码：

- a. 在 Visual Studio 中，在 **文件** 菜单上，指向 **打开**，然后单击 **项目/解决方案**。

- b. 在 **打开项目** 对话框中，在 **文件名** 框中，移动到 **E:\Labfiles\Lab 8\Ex2\Starter** 文件夹，单击 **Module8.sln**，然后单击 **打开**。

### 任务 2：创建 Units 枚举

Units 枚举将包含两个值，**公制** 和 **英制**。公制测量用于国际单位制 (SI)，包括千克和米等测量。英制测量最初用于大英帝国，与美国常用单位制类似。

- 1. 审阅任务列表：

- a. 如果任务列表不可见，在 **视图** 菜单上，单击 **任务列表**。

- b. 如果任务列表显示 **用户任务**，在下拉列表框中单击 **注释**。

- 2. 在任务列表中，双击任务 **TODO: 实现 Units 枚举**。此任务位于 **UnitsEnumeration.cs** 文件中：

- 在任务列表中，双击 **TODO: 实现 Units 枚举**。

- 3. 删除 **UnitsEnumeration** 文件中的 TODO 注释，并声明名为 **Units** 的枚举。该枚举必须可供不同程序集中的代码访问。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public enum Units
    {
    }
}
```

- 4. 将值 **公制** 和 **英制** 添加到枚举中。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public enum Units
    {
        Metric, Imperial
    }
}
```

- 5. 对代码进行注释，以便使用枚举的开发人员更容易理解。

你的代码应类似于以下代码示例。

```
/// <summary>
/// Public enumeration used in measuring device classes to specify the
/// units used by the device.
/// </summary>
public enum Units
{
    Metric, Imperial
}
```

- 6. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

本任务结束时，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace MeasuringDevice
{
    /// <summary>
    /// Public enumeration used in measuring device classes to specify
    /// the units used by the device.
    /// </summary>
    public enum Units
    {
        Metric, Imperial
    }
}
```

### 任务 3：创建 MeasureLengthDevice 类

- 1. 在任务列表中，双击任务 **TODO: 实现 MeasureLengthDevice 类**。此任务位于 **MeasureLengthDevice.cs** 文件中：

- 在任务列表中，双击任务 **TODO: 实现 MeasureLengthDevice 类**。

- 2. 删除 TODO 注释并添加名为 MeasureLengthDevice 的公共类。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public class MeasureLengthDevice
    {
    }
}
```

- 3. 修改 MeasureLengthDevice 类声明以实现 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
public class MeasureLengthDevice : IMeasuringDevice
```

- 4. 使用实现接口向导为 IMeasuringDevice 接口中的每个方法生成方法存根：

- 右键单击 IMeasuringDevice，指向“实现接口”，然后单击“实现接口”。

- 5. 将 DeviceControl 命名空间引入范围。

MeasuringDevice 项目已包含对 DeviceController 项目的引用。你正在编写代码以控制设备。但是，由于此实验中没有物理设备，DeviceController 项目使你能够调用控制模拟设备的方法。DeviceController 项目不包含可视界面；要控制设备，必须使用项目公开的类和方法。DeviceController 项目已提供完整。如果需要，可以查看代码，但无需修改它：

- 在文件开头处，在现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

- 6. 在 MeasureLengthDevice 类中，实现接口向导添加的方法存根之后，添加以下表中所示的字段。



| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

DeviceType 是一个枚举，包含 LENGTH 和 MASS 值。它用于指定设备记录的测量类型。它在 DeviceController 项目中定义。

你的代码应类似于以下代码示例。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

- 7. 将 measurementType 字段修改为常量，并将其初始化为 DeviceType.LENGTH。

你修改后的代码应类似于以下代码示例。

```
private const DeviceType measurementType = DeviceType.LENGTH;
```

- 8. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 NotImplementedException 异常）。向 StartCollecting 方法添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段中的值作为参数传递给 StartCollecting 方法。

你的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}
```

- 9. 在 StartCollecting 方法中，调用 GetMeasurements 方法。该方法不接受参数且不返回值。你将在下一步中添加 GetMeasurements 方法。你的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 10. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

注意：有一个名为 Mod8GetMeasurementsMethod 的代码片段可供使用，你可以使用它来添加此方法。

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

- * 若要使用 Mod8GetMeasurementsMethod 代码片段，请在 StartCollecting 方法的右大括号后立即添加一个空行，键入 Mod8GetMeasurementsMethod，然后按 TAB 键。

GetMeasurements 方法从模拟设备中检索测量值。在本模块中，你将使用 GetMeasurements 方法中的代码来填充 **dataCaptured** 数组。此数组充当固定长度的循环缓冲区，每次采集新测量值时都会覆盖最旧的值。在后续模块中，你将修改此类以响应设备在检测到新测量值时引发的事件。

- 11. 找到 **StopCollecting** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 **NotImplementedException** 异常）。添加一个条件代码块，仅在 **controller** 对象不为 null 时运行。你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if(controller != null)
    {
    }
}
```

- 12. 在条件代码块中，添加代码以调用 **controller** 对象的 **StopDevice** 方法，然后将 **controller** 字段设置为 null。你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if(controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 13. 找到 **GetRawData** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 **NotImplementedException** 异常）。添加代码以返回 **dataCaptured** 数组。你的代码应类似于以下代码示例。

```
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 14. 找到 **MetricValue** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 **NotImplementedException** 异常）。添加代码以检查当前单位，如果是公制单位，则返回 mostRecentMeasure 字段的值。如果当前单位是英制单位，则返回将 mostRecentMeasure 字段乘以 25.4 的结果。你的代码应类似于以下代码示例。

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
        // Imperial measurements are in inches.
        // Multiply imperial measurement by 25.4 to convert from
        // inches to millimeters.
        // Convert from an integer value to a decimal.
        decimal decimalImperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 25.4M;
        metricMostRecentMeasure =
            decimalImperialValue * conversionFactor;
    }
    return metricMostRecentMeasure;
}
```

注意：此代码分步执行从英制到公制的转换过程。你可以如下所示在单个语句中执行此转换。但是，你应考虑代码应尽可能自文档化，以便更易于维护。

```
public decimal MetricValue()
{
    return (unitsToUse == Units.Metric) ?
        (decimal)mostRecentMeasure :
        (decimal)mostRecentMeasure * 25.4M;
}
```

- 15. 找到 ImperialValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 NotImplementedException 异常）。添加代码以检查当前单位，如果是英制单位，则返回 mostRecentMeasure 字段的值。如果当前单位是公制单位，则返回将 mostRecentMeasure 字段乘以 0.03937 的结果。你的代码应类似于以下代码示例。

```
public decimal ImperialValue()
{
    decimal imperialMostRecentMeasure;
    if (unitsToUse == Units.Imperial)
        imperialMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    else
    {
        // Metric measurements are in millimeters.
        // Multiply metric measurement by 0.03937 to convert from
        // millimeters to inches.
        // Convert from an integer value to a decimal.
        decimal decimalMetricValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 0.03937M;
        imperialMostRecentMeasure =
            decimalMetricValue * conversionFactor;
    }

    return imperialMostRecentMeasure;
}
```

- 16. 向类中添加一个构造函数，该构造函数接受一个 Units 参数，并将 unitsToUse 字段设置为此参数指定的值。你的代码应类似于以下代码示例。

```
public class MeasureLengthDevice : IMeasuringDevice
{
    public MeasureLengthDevice(Units deviceUnits)
    {
        unitsToUse = deviceUnits;
    }

    ...
}
```

- 17. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在本任务结束时，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
namespace MeasuringDevice
{
    public class MeasureLengthDevice : IMeasuringDevice
    {
        public MeasureLengthDevice(Units deviceUnits)
        {
            unitsToUse = deviceUnits;
        }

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
                // Imperial measurements are in inches.
                // Multiply imperial measurement by 25.4 to convert
                // from inches to millimeters.
                // Convert from an integer value to a decimal.
                decimal decimalImperialValue =
                    Convert.ToDecimal(mostRecentMeasure);
                decimal conversionFactor = 25.4M;
                metricMostRecentMeasure =
                    decimalImperialValue * conversionFactor;
            }

            return metricMostRecentMeasure;
        }

        public decimal ImperialValue()
        {
            decimal imperialMostRecentMeasure;

            if (unitsToUse == Units.Imperial)
            {
                imperialMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
        }
```





```csharp
} else
{
    // Metric measurements are in millimeters.
    // Multiply metric measurement by 0.03937 to convert
    // from millimeters to inches.
    // Convert from an integer value to a decimal.
    decimal MetricMeasurementValue =
    Convert.ToDecimal(mostRecentMeasurement);
    decimal conversionFactor = 0.03937M;
    imperialMostRecentMeasure =
    decimal MetricMeasurementValue * conversionFactor;
}

return imperialMostRecentMeasure;
}

public void StartCollecting()
{
    controller =
    DeviceController.StartDevice(measurementType);
    GetMeasurements();
}

private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
    int x = 0;
    Random timer = new Random();
    while (controller != null)
    {
    System.Threading.Thread.Sleep(
    timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
    controller.TakeMeasurement()
    : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    x++;
    if (x == 10)
    {
    x = 0;
    }
    });
}
}

public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}

public int[] GetRawData()
{
    return dataCaptured;
}

private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
}
```

## 任务 4：更新测试框架

本实验的测试框架应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚开发的 MeasureLengthDevice 类的功能。它不包含任何异常处理，以确保不会隐藏由你开发的类抛出的任何异常。

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 通过单击任务列表中的第一个 TODO: Add code to instantiate the device field 项，打开 MainWindow.xaml.cs 文件。该任务位于 WPF 窗口的 createInstance_Click 方法中，当用户单击“创建实例”按钮时运行：
  - 在任务列表中，双击第一个 TODO: Add code to instantiate the device field 项。

- 3. 在 createInstance_Click 方法中，将两个 TODO 注释替换为代码，以实例化名为 device 的字段并将其设置为 MeasureLengthDevice 类的实例。必须使用 Units 枚举的适当成员作为 MeasureLengthDevice 构造函数的参数。你的代码应类似于以下代码示例。

```
private void createInstance_Click(object sender, RoutedEventArgs e)
{
    if((bool)metricChoice.IsChecked)
    {
        device = new MeasureLengthDevice(Units.Metric);
    }
    else
    {
        device = new MeasureLengthDevice(Units.Imperial);
    }
}
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 5：使用测试框架测试 MeasureLengthDevice 类

- 1. 将 Exercise2TestHarness 项目设置为默认启动项目：
  - 在“解决方案资源管理器”中，右键单击 Exercise2TestHarness 项目，然后单击“设置为启动项目”。

- 2. 启动 Exercise2TestHarness 应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 3. 选择“英制”，然后单击“创建 MeasureLengthDevice 实例”。该按钮运行你添加的用于实例化使用英制测量的 device 字段的代码。

- 4. 单击“开始收集”。该按钮运行 IMeasuringDevice 接口定义的 device 对象的 StartCollecting 方法。

- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。

- 6. 单击“获取原始数据”。你应在窗口下半部分的列表框中看到最多 10 个值。这是设备模拟器生成的数据。它由 MeasureLengthDevice 类中的 GetMeasurements 方法存储在 dataCaptured 数组中。dataCaptured 数组充当固定长度循环缓冲区。最初，它包含零值，但随着设备模拟器报告测量值，这些值会被添加到此数组中。当数组已满时，它会环绕并开始覆盖数据，从最旧的测量值开始。

- 7. 单击“获取公制值”和“获取英制值”。你应看到最近生成的测量值的公制值和英制值。请注意，自你单击“获取原始数据”按钮以来，可能已进行了新的测量。

- 8. 单击“获取原始数据”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 9. 单击“停止收集”。

- 10. 选择“公制”，然后单击“创建 MeasureLengthDevice 实例”。此操作将创建使用公制测量的设备模拟器的新实例。

- 11. 单击“开始收集”。该按钮启动新的设备对象。

- 12. 等待 10 秒。

- 13. 单击“获取公制值”和“获取英制值”以显示设备进行的最新测量的公制值和英制值。

- 14. 单击“获取原始数据”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 15. 单击“停止收集”。

- 16. 关闭“练习 2 测试框架”窗口。

## 练习 3：创建抽象类

### 任务 1：打开启动项目

打开 E:\Labfiles\Lab 8\Ex3\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 2 中的已完成接口和练习 3 的骨架代码：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 8\Ex3\Starter 文件夹，单击 Module8.sln，然后单击“打开”。

### 任务 2：创建 MeasureMassDevice 类

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 打开 MeasureMassDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 MeasureMassDevice.cs。

- 3. 将 TODO 注释替换为名为 MeasureMassDevice 的公共类。你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public class MeasureMassDevice
    {
    }
}
```

- 4. 修改 MeasureMassDevice 类声明以实现 IMeasuringDevice 接口。你的代码应类似于以下代码示例。

```
public class MeasureMassDevice : IMeasuringDevice
{
}
```

- 5. 使用“实现接口”向导为 IMeasuringDevice 接口中的每个方法生成方法存根：
  - 右键单击 IMeasuringDevice，指向“实现接口”，然后单击“实现接口”。

- 6. 将 DeviceControl 命名空间引入作用域：
  - 在文件开头，在现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

MeasuringDevice 项目已包含对 DeviceController 项目的引用。该项目实现了 DeviceController 类型，该类型提供对测量设备模拟器的访问。

- 7. 在 Visual Studio 添加的方法存根之后，添加以下表中显示的字段。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

你的代码应类似于以下代码示例。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

- 8. 修改 measurementType 字段，使其成为常量并将其初始化为 DeviceType.MASS。

你修改后的代码应类似于以下代码示例。

```
private const DeviceType measurementType = DeviceType.MASS;
```

- 9. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体引发 NotImplementedException 异常）。添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段作为参数传递给 StartDevice 方法。

你的代码应类似于以下代码示例。





public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}

- 10. 添加代码以调用 GetMeasurements 方法。该方法不接受任何参数且不返回值。你将在下一步中添加 GetMeasurements 方法。

你的代码应类似于以下代码示例。

```csharp
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 11. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

**注意：** 可用名为 **Mod8GetMeasurementsMethod** 的代码片段，你可以使用它来添加此方法。

```csharp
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
        });
    });
}
```

- 若要使用 Mod8GetMeasurementsMethod 片段，请在 StartCollecting 方法的右大括号后立即添加一个空行，键入 Mod8GetMeasurementsMethod，然后按 TAB 键。

这是你为 MeasureLengthDevice 类定义的相同方法。

- 12. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加一个仅在 controller 对象不为 null 时运行的条件代码块。

你的代码应类似于以下代码示例。

```csharp
public void StopCollecting()
{
    if (controller != null)
    {
    }
}
```

- 13. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。

你的代码应类似于以下代码示例。

```csharp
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

你的代码应类似于以下代码示例。

```csharp
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 15. 找到 MetricValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是公制单位，则返回 mostRecentMeasure 字段的值。如果当前单位是英制单位，则返回将 mostRecentMeasure 字段乘以 0.4536 的结果。

你的代码应类似于以下代码示例。

```csharp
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
        decimal conversionFactor = 0.4536M;
        decimal decimalImperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        metricMostRecentMeasure =
            decimalImperialValue * conversionFactor;
    }

    return metricMostRecentMeasure;
}
```

- 16. 找到 ImperialValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是英制单位，则返回 mostRecentMeasure 字段的值。如果当前单位是公制单位，则返回将 mostRecentMeasure 字段乘以 2.2046 的结果。

你的代码应类似于以下代码示例。

```csharp
public decimal ImperialValue()
{
    decimal imperialMostRecentMeasure;

    if (unitsToUse == Units.Imperial)
    {
        imperialMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    }
    else
    {
        // Metric measurements are in kilograms.
        // Multiply metric measurement by 2.2046 to convert from
        // kilograms to pounds.
        // Convert from an integer value to a decimal.
        decimal decimalMetricValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 2.2046M;
        imperialMostRecentMeasure =
            decimalMetricValue * conversionFactor;
        return imperialMostRecentMeasure;
    }
}
```

- 17. 向类中添加一个接受 Units 参数的构造函数，并将 unitsToUse 字段设置为此参数指定的值。
- 你的代码应类似于以下代码示例。

```csharp
public class MeasureMassDevice : IMeasuringDevice
{
    public MeasureMassDevice(Units deviceUnits)
    {
        unitsToUse = deviceUnits;
    }
    ...
}
```

- 18. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

完成此任务后，你的代码应类似于以下代码示例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
```

```csharp
namespace MeasuringDevice
{
    public class MeasureMassDevice : IMeasuringDevice
    {
        public MeasureMassDevice(Units deviceUnits)
        {
            unitsToUse = deviceUnits;
        }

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
                // Multiply imperial measurement by 0.4536 to convert
                // from pounds to kilograms.
                // Convert from an integer value to a decimal.
                decimal conversionFactor = 0.4536M;
                decimal decimalImperialValue =
                    Convert.ToDecimal(mostRecentMeasure);
                metricMostRecentMeasure =
                    decimalImperialValue * conversionFactor;
            }

            return metricMostRecentMeasure;
        }

        public decimal ImperialValue()
        {
            decimal imperialMostRecentMeasure;

            if (unitsToUse == Units.Imperial)
            {
                imperialMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
            else
            {
                // Metric measurements are in kilograms.
                // Multiply metric measurement by 2.2046 to convert
                // from kilograms to pounds.
                // Convert from an integer value to a decimal.
                decimal decimalMetricValue =
                    Convert.ToDecimal(mostRecentMeasure);
                decimal conversionFactor = 2.2046m;
                imperialMostRecentMeasure =
                    decimalMetricValue * conversionFactor;

                return imperialMostRecentMeasure;
            }
        }

        public void StartCollecting()
        {
            controller = DeviceController.StartDevice(measurementType);
            GetMeasurements();
        }

        public void StopCollecting()
        {
            if (controller != null)
            {
                controller.StopDevice();
                controller = null;
            }
        }

        public int[] GetRawData()
        {
            return dataCaptured;
        }

        private void GetMeasurements()
        {
            dataCaptured = new int[10];
            System.Threading.ThreadPool.QueueUserWorkItem(dummy =>
            {
                int x = 0;
                Random timer = new Random();

                while (controller != null)
                {
                    System.Threading.Thread.Sleep(
                    timer.Next(1000, 5000));
                    dataCaptured[x] = controller != null ?
                    controller.TakeMeasurement() :
                    dataCaptured[x];
                    mostRecentMeasure = dataCaptured[x];
                    x++;
                    if (x == 10)
```



```
{
    x = 0;
    }
    });
}

private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.MASS;
}
```

本实验中的测试 harness 应用程序是你在练习 2 中使用的 WPF 应用程序的修改版本。它旨在测试 **MeasureLengthDevice** 和 **MeasureMassDevice** 类的功能。它不包含任何异常处理，以确保它不会隐藏你开发的类抛出的任何异常。

## 任务 3：更新测试 harness

- 1. 审查任务列表：
  - a. 如果任务列表不可见，在 **视图** 菜单上，单击 **任务列表**。
  - b. 如果任务列表显示 **用户任务**，在下拉列表框中单击 **注释**。
- 2. 使用任务列表中的第一个 TODO：使用新 **MeasureMassDevice** 类实例化设备字段，打开 MainWindow.xaml.cs 文件：
  - • 在任务列表中，双击第一个 TODO：使用新 MeasureMassDevice 类实例化设备字段。
- 3. 在 createInstance_Click 方法中，将两个 TODO 注释替换为代码，以将设备字段实例化为 **MeasureMassDevice** 类的实例。你必须使用 **Units** 枚举的适当成员作为 **MeasureMassDevice** 构造函数的参数。

你的代码应类似于以下代码示例。

```
case "Mass Device":
    if ((bool)metricChoice.IsChecked)
    {
    device = new MeasureMassDevice(Units.Metric);
    }
    else
    {
    device = new MeasureMassDevice(Units.Imperial);
    }
    break;
```

- 4. 生成解决方案并更正任何错误：
  - 在 **生成** 菜单上，单击 **生成解决方案**。更正任何错误。

## 任务 4：使用测试 harness 测试 MeasureMassDevice 类

- 1. 将 Exercise3TestHarness 项目设置为默认启动项目：
  - 在解决方案资源管理器中，右键单击 Exercise3TestHarness 项目，然后单击设为启动项目。
- 2. 启动 Exercise3TestHarness 应用程序：
  - 在 **调试** 菜单上，单击启动但不调试。
- 3. 选择 Imperial，选择 Mass Device，然后单击 Create Instance。此按钮运行你添加的代码，以实例化使用英制测量的设备字段。
- 4. 单击 Start Collecting。此按钮运行 MeasureMassDevice 对象的 StartCollecting 方法。
- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。
- 6. 单击 Get Metric Value 和 Get Imperial Value。你应看到最近生成的测量的公制值和英制值。
- 7. 单击 Get Raw Data，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 8. 单击 Stop Collecting。
- 9. 选择 Metric，然后单击 Create Instance。此操作创建使用公制测量的设备模拟器的新实例。
- 10. 单击 Start Collecting。此按钮启动新设备对象。
- 11. 等待 10 秒。
- 12. 单击 Get Metric Value 和 Get Imperial Value，以显示设备已获取的最新测量的公制值和英制值。
- 13. 单击 Get Raw Data，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 14. 单击 Stop Collecting。
- 15. 关闭练习 3 测试 harness 窗口。

## 任务 5：创建 MeasureDataDevice 抽象类

你已开发两个类，MeasureLengthDevice 和 MeasureMassDevice。这些类的许多功能是共通的。这种代码重复是不必要的，并且有引入错误的风险。为了减少所需代码和引入错误的风险，你将创建一个包含共通功能的抽象类。

- 1. 打开 MeasureDataDevice.cs 文件：
  - • 在解决方案资源管理器中，双击 MeasureDataDevice.cs。
- 2. 删除 TODO 注释并添加名为 MeasureDataDevice 的抽象类。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
    {
    }
}
```

- 3. 修改 MeasureDataDevice 类声明以实现 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
```

- 4. 将 DeviceControl 命名空间带入作用域：
  - • 在文件开头，在现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

- 5. 在 MeasureDataDevice 类中，添加名为 MetricValue 的公共抽象方法。该方法应返回 decimal 值，但不接受任何参数。

MetricValue 方法的实现特定于正在控制的设备类型，因此你必须在子类中实现此功能。将 MetricValue 方法声明为抽象可强制子类实现此方法。

> 提示：查看 MeasureLengthDevice 和 MeasureMassDevice 类中 MetricValue 方法的代码。你会发现它们非常相似，除了使用的转换因子不同，你可以将逻辑提取到抽象 MeasureDataDevice 类中的一个方法。但是，为了此练习的目的，假设这些方法完全不同。同样的说明也适用于你将在下一步中定义的 ImperialValue 方法。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
{
    public abstract decimal MetricValue();
}
```

- 6. 在 MeasureDataDevice 类中，添加一个返回类型为 decimal 的名为 ImperialValue 的公共抽象方法。

与 MetricValue 方法一样，ImperialValue 方法的实现特定于正在控制的设备类型，因此你必须在子类中实现此功能。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
{
    public abstract decimal MetricValue();
    public abstract decimal ImperialValue();
}
```

- 7. 在 MeasureLengthDevice.cs 文件中，查找并复制 StartCollecting 方法的代码，然后将此方法添加到 MeasureDataDevice 类：
  - a. 在解决方案资源管理器中，双击 **MeasureLengthDevice.cs**。
  - b. 在 MeasureLengthDevice.cs 文件中，查找并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。
  - d. 在 MeasureDataDevice 类中，在以下代码示例的声明后添加两个空行。

```
public abstract decimal ImperialValue();
```

  - e. 按 CTRL+V。

Visual Studio 将警告你 controller 变量、**measurementType** 枚举和 **GetMeasurements** 方法未定义。你将在本任务的后续步骤中将这些项添加到 **MeasureDataDevice** 类。

- 8. 将 **StopCollecting** 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：
  - a. 在解决方案资源管理器中，双击 **MeasureLengthDevice.cs**。
  - b. 在 MeasureLengthDevice.cs 文件中，查找并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。
  - d. 在 MeasureDataDevice 类中，在 StartCollecting 方法后添加两个空行。
  - e. 按 CTRL+V。

Visual Studio 将警告你 controller 变量未定义。

- 9. 将 GetRawData 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：
  - a. 在解决方案资源管理器中，双击 MeasureLengthDevice.cs。
  - b. 在 MeasureLengthDevice.cs 文件中，查找并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
/// Enables access to the raw data from the device in whatever units
/// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
public int[] GetRawData()
{
    return dataCaptured;
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。
  - d. 在 MeasureDataDevice 类中，在 StopCollecting 方法后添加两个空行。
  - e. 按 CTRL+V。

Visual Studio 将警告你 dataCaptured 变量未定义。

- 10. 将 GetMeasurements 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：
  - a. 在解决方案资源管理器中，双击 MeasureLengthDevice.cs。
  - b. 在 MeasureLengthDevice.cs 文件中，查找并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem(dummy) =>
    {
```





int x = 0;
Random timer = new Random();

while (controller != null)
{
    System.Threading.Thread.Sleep(
        timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
        controller.TakeMeasurement()
        : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];

    x++;

    if (x == 10)
    {
        x = 0;
    }
});
}
}

- c. 返回到 MeasureDataDevice.cs 文件。
- d. 在 MeasureDataDevice 类中，在 GetRawData 方法之后添加两个空行。
- e. 按 CTRL+V。

Visual Studio 将警告您，dataCaptured、controller 和 mostRecentMeasure 变量未定义。

11. 将以下表格中的五个字段从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类。

| 名称 | 类型 | 访问修饰符 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- a. 在解决方案资源管理器中，双击 MeasureLengthDevice.cs。
- b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
```

- c. 返回到 MeasureDataDevice.cs 文件。
- d. 在 MeasureDataDevice 类中，在 GetMeasurements 方法之后添加两个空行。
- e. 按 CTRL+V。

StartCollecting、StopCollecting、GetRawData 和 GetMeasurements 方法中的警告应消失。

- 12. 在 MeasureDataDevice 类中，修改您在上一步中添加的五个字段，使其对继承自抽象类的类可见：

- 将每个访问修饰符从 private 更改为 protected。您的代码应类似于以下代码示例。

```
protected Units unitsToUse;
protected int[] dataCaptured;
protected int mostRecentMeasure;
protected DeviceController controller;
protected const DeviceType measurementType = DeviceType.LENGTH;
```

- 13. 修改 measurementType 字段的声明，使其不再是常量，并且在声明时不进行实例化：

- 修改上一代码示例中的最后一行代码，使其类似于以下代码示例。

```
protected DeviceType measurementType;
```

- 14. 生成解决方案并更正任何错误：

- 在生成菜单上，单击生成解决方案。更正任何错误。

## 任务 6：修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自 MeasureDataDevice 抽象类

在此任务中，您将通过修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自您在上一任务中创建的 MeasureDataDevice 抽象类，从而删除这两个类中的重复代码。

- 1. 在 MeasureLengthDevice.cs 文件中，修改 MeasureLengthDevice 类的声明，使其除了实现 IMeasuringDevice 接口外，还继承自 MeasureDataDevice 类：

- 在 MeasureLengthDevice.cs 文件中，按以下代码示例更改类声明。

```
public class MeasureLengthDevice : MeasureDataDevice, IMeasuringDevice
```

- 2. 从 MeasureLengthDevice 类中删除 StartCollecting 方法：

- 删除以下代码示例中的代码。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 3. 从 MeasureLengthDevice 类中删除 StopCollecting 方法：

- 删除以下代码示例中的代码。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 4. 从 MeasureLengthDevice 类中删除 GetRawData 方法：

- 删除以下代码示例中的代码。

```
/// <summary>
/// Enables access to the raw data from the device in whatever units
/// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 5. 从 MeasureLengthDevice 类中删除 GetMeasurements 方法：

- 删除以下代码示例中的代码。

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
            System.Threading.Thread.Sleep(
                timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
                controller.TakeMeasurement() :
                dataCaptured[x];
            mostRecentMeasurement = dataCaptured[x];
            x++;

            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

- 6. 从 MeasureLengthDevice 类中删除以下表格中的字段。

| 名称 | 类型 | 访问修饰符 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 删除以下代码示例中的声明。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
```

- 7. 修改构造函数以将 measurementType 字段设置为 DeviceType.LENGTH：

- 修改代码以类似于以下代码示例。

```
public MeasureLengthDevice(Units deviceUnits)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.LENGTH;
}
```

- 8. 修改 MetricValue 方法签名以指示它重写基类中的抽象方法：

- 修改代码以类似于以下代码示例。

```
public override decimal MetricValue()
{
    ...
}
```

- 9. 修改 ImperialValue 方法签名以指示它重写基类中的抽象方法：

- 修改代码以类似于以下代码示例。

```
public override decimal ImperialValue()
{
 ...
}
```

- 10. 在 MeasureMassDevice.cs 文件中，修改 MeasureMassDevice 类的声明，使其继承自 MeasureDataDevice 类：

- 在 MeasureMassDevice.cs 选项卡上，按以下代码示例更改类声明。

```
public class MeasureMassDevice : MeasureDataDevice, IMeasuringDevice
```

- 11. 从 MeasureMassDevice 类中删除 StartCollecting 方法：

- 删除以下代码示例中的代码。

```
public void StartCollecting()
{
 controller = DeviceController.StartDevice(measurementType);
 GetMeasurements();
}
```

- 12. 从 MeasureMassDevice 类中删除 StopCollecting 方法：

- 删除以下代码示例中的代码。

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

- 13. 从 MeasureMassDevice 类中删除 GetRawData 方法：

- 删除以下代码示例中的代码。

```
public int[] GetRawData()
{
 return dataCaptured;
}
```

- 14. 从 MeasureMassDevice 类中删除 GetMeasurements 方法：

- 删除以下代码示例中的代码。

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
            System.Threading.Thread.Sleep(
                timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
                controller.TakeMeasurement()
                : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];
            x++;
            if (x == 10)
            {
                x = 0;
            }
        } });
    }
}
```

- 15. 从 MeasureMassDevice 类中删除以下表格中的字段。

| 名称 | 类型 | 访问修饰符 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 删除以下代码示例中的代码。





```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.MASS;
```

- 16. 修改构造函数，将 measurementType 字段设置为 DeviceType.MASS：
  - 修改代码，使其类似于以下代码示例。

```
public MeasureMassDevice(Units deviceUnits)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.MASS;
}
```

- 17. 修改 MetricValue 方法签名，以指示它重写基类中的抽象方法：
  - 修改代码，使其类似于以下代码示例。

```
public override decimal MetricValue()
{
    ...
}
```

- 18. 修改 ImperialValue 方法签名，以指示它重写基类中的抽象方法：
  - 修改代码，使其类似于以下代码示例。

```
public override decimal ImperialValue()
{
    ...
}
```

- 19. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 7：使用测试 harness 测试类

在此任务中，您将检查 MeasureLengthDevice 和 MeasureMassDevice 类是否仍然按预期工作。

- 1. 启动 Exercise3TestHarness 应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。
- 2. 选择 Imperial，选择 Mass Device，然后单击 Create Instance。
- 3. 单击 Start Collecting。
- 4. 等待 10 秒，以确保模拟设备在执行以下步骤之前已生成一些值。
- 5. 单击 Get Metric Value 和 Get Imperial Value，以显示设备最近一次测量的公制值和英制值。
- 6. 单击 Get Raw Data，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 7. 单击 Stop Collecting。
- 8. 选择 Metric，选择 Length Device，然后单击 Create Instance。
- 9. 单击 Start Collecting。此按钮启动新的设备对象。
- 10. 等待 10 秒。
- 11. 单击 Get Metric Value 和 Get Imperial Value，以显示设备最近一次测量的公制值和英制值。
- 12. 单击 Get Raw Data，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 13. 单击 Stop Collecting。
- 14. 关闭 Exercise 3 Test Harness 窗口。
- 15. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 模块 9

## 实验室答案：管理对象生存期和控制资源

内容：

- 练习 1：实现 IDisposable 接口
- 练习 2：管理对象使用的资源

## 实验室 9：管理对象生存期和控制资源

### 练习 1：实现 IDisposable 接口

### 任务 1：打开启动项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 9\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，单击“添加”。
  - c. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 9\Snippets 文件夹，然后单击“选择文件夹”。
  - d. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 9\Ex1\Starter 文件夹中的 Module9 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\Ex1\Starter 文件夹，单击 Module9.sln，然后单击“打开”。

### 任务 2：创建 ILoggingMeasuringDevice 接口

在此任务中，您将开发 ILoggingMeasuringDevice 接口。您将开发此新接口，它继承自现有的 IMeasuringDevice 接口，而不是编辑现有接口，以确保与现有代码的兼容性。

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。
- 2. 打开 ILoggingMeasuringDevice.cs 文件：
  - 在解决方案资源管理器中，双击 ILoggingMeasuringDevice.cs。
- 3. 删除 TODO 注释，并声明一个名为 ILoggingMeasuringDevice 的接口。该接口必须可从不同程序集中的代码访问。

您的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice
    {
    }
}
```

- 4. 修改接口以继承自 IMeasuringDevice 接口。

您的代码应类似于以下代码示例。

```
public interface ILoggingMeasuringDevice : IMeasuringDevice
```

- 5. 向接口添加一个名为 GetLoggingFile、返回字符串值的方法。该方法不应采用任何参数。此方法的用途是返回设备使用的日志文件的文件名。添加一个 XML 注释来概括方法的用途。

您的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice : IMeasuringDevice
    {
        /// <summary>
        /// Returns the file name of the logging file for the device.
        /// </summary>
        /// <returns>The file name for the logging file.</returns>
        string GetLoggingFile();
    }
}
```

- 6. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口

在此任务中，您将修改现有的 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口。您将添加代码以启用日志记录，并修改现有方法以使用日志记录功能。

- 1. 打开 MeasureDataDevice.cs 文件：
  - 在解决方案资源管理器中，双击 MeasureDataDevice.cs。
- 2. 删除 MeasureDataDevice 类上方的注释 TODO: Modify this class to implement the ILoggingMeasuringDevice interface instead of the IMeasuringDevice interface。修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口，而不是 IMeasuringDevice 接口。
  您的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    // TODO: Modify this class to implement the IDisposable interface.
    public abstract class MeasureDataDevice : ILoggingMeasuringDevice
    {
        ...
    }
}
```

- 3. 在任务列表中，找到注释 TODO: Add fields necessary to support logging。双击此项以转到 MeasureDataDevice.cs 文件中的相关行。
- 4. 删除 TODO 注释，并添加一个名为 loggingFileName 的字符串字段。该字段必须可从此类继承的类访问。此字段将存储日志文件的文件名和路径。
  您的代码应类似于以下代码示例。

```
...
protected DeviceType measurementType;
protected string loggingFileName;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface.
...
```

- 5. 添加一个名为 loggingFileWriter 的 TextWriter 字段。该字段应仅可从此类中的代码访问。您将使用此对象写入文件。
  您的代码应类似于以下代码示例。

```
...
protected string loggingFileName;
private TextWriter loggingFileWriter;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface
...
```

- 6. 在任务列表中，找到注释 TODO: Add methods to implement the ILoggingMeasuringDevice interface。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。
- 7. 删除 TODO 注释，并添加 ILoggingMeasuringDevice 接口中定义的 GetLoggingFile 方法。该方法不应采用任何参数，并应返回 loggingFileName 字段中的值。
  您的代码应类似于以下代码示例。

```
...
private TextWriter loggingFileWriter;
public string GetLoggingFile()
{
    return loggingFileName;
}
...
```

- 8. 在任务列表中，找到注释 TODO: Add code to open a logging file and write an initial entry。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。





- 9. 删除 TODO 注释，并添加以下代码以实例化 loggingFileWriter 字段。你可以手动键入此代码，也可以使用 Mod9InstantiateLoggingFileWriter 代码片段。

```
// New code to check the logging file is not already open.
// If it is already open then write a log message.
// If not, open the logging file.
if (loggingFileWriter == null)
{
    // Check if the logging file exists - if not create it.
    if (File.Exists(loggingFileName))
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

该代码检查 loggingFileWriter 对象是否已实例化。如果未实例化，则代码通过检查 loggingFileName 字段指定的文件是否已存在来实例化它。如果文件存在，则代码打开该文件；如果不存在，则代码创建一个新文件：

- 要使用代码片段，请删除 TODO 注释，键入 Mod9InstantiateLoggingFileWriter，然后按 TAB 键。

- 10. 在任务列表中，找到注释 TODO: Add code to write a message to the log file。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 11. 删除 TODO 注释，并添加代码以向日志文件写入消息。你的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }

    // New code to write to the log.
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine("Collecting Stopped.");
    }
}
```

- 12. 在任务列表中，找到注释 TODO: Add code to log each time a measurement is taken。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 13. 删除 TODO 注释，并添加代码以向日志文件写入消息。你的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

你的代码应类似于以下代码示例。

```
while (controller != null)
{
    System.Threading.Thread.Sleep(timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
    controller.TakeMeasurement() : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine
        ("Measurement Taken: {0}", mostRecentMeasure.ToString());
    }
    x++;
    if (x == 10)
    {
        x = 0;
    }
}
```

- 14. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：修改 MeasureDataDevice 类以实现 IDisposable 接口

在此任务中，你将修改现有 **MeasureDataDevice** 类以实现 **IDisposable** 接口。你将添加代码，以确保在释放 **MeasureDataDevice** 类的实例时，将消息写入日志文件的 **TextWriter** 对象被正确关闭。

- 1. 在 **MeasureDataDevice** 类的顶部，删除注释 TODO: Modify this class to implement the **IDisposable** interface，然后修改 **MeasureDataDevice** 类，使其在实现 **ILoggingMeasuringDevice** 接口的同时还实现 **IDisposable** 接口。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
        : ILoggingMeasuringDevice, IDisposable
    {
        ...
    }
}
```

- 2. 使用 Implement Interface 向导为 **IDisposable** 接口中的每个方法生成方法存根：

  - 右键单击 **IDisposable**，指向 **实现接口**，然后单击 **实现接口**。

- 3. 移动到 **MeasureDataDevice** 类的末尾。在“实现接口”向导添加的 **Dispose** 方法之后，添加一个实现释放模式的重载虚方法 void **Dispose**。此方法应接受一个名为 **disposing** 的布尔参数，并执行以下任务：

  - a. 检查 **disposing** 参数是否设置为 **true**。如果不是，则在不释放任何内容的情况下完成。
  - b. 如果 **loggingFileWriter** 对象不是 null，则向日志文件写入消息 "Object disposed"，刷新 **loggingFileWriter** 对象的内容，关闭它，并将 **loggingFileWriter** 变量设置为 **null**。

你的代码应类似于以下代码示例。

```
protected virtual void Dispose(bool disposing)
{
    if (disposing)
    {
        // Check that the log file is closed; if it is not closed, log
        // a message and close it.
        if (loggingFileWriter != null)
        {
            loggingFileWriter.WriteLine("Object Disposed");
            loggingFileWriter.Flush();
            loggingFileWriter.Close();
            loggingFileWriter = null;
        }
    }
}
```

- 4. 找到不带参数的 Dispose 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加语句以调用重载的 Dispose 方法并指定 true 作为参数，然后为当前对象禁止终结。你的代码应类似于以下代码示例。

```
public void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}
```

- 5. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在此任务结束时，MeasureDataDevice 类应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
using System.IO;
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
        : ILoggingMeasuringDevice, IDisposable
    {
        // <summary>
        // Converts the raw data collected by the measuring device
        // into a metric value.
        // </summary>
        // <returns>The latest measurement from the device converted
        // to metric units.</returns>
        public abstract decimal MetricValue();

        // <summary>
        // Converts the raw data collected by the measuring device
        // into an imperial value.
        // </summary>
        // <returns>The latest measurement from the device converted
        // to imperial units.</returns>
        public abstract decimal ImperialValue();

        // <summary>
        // Starts the measuring device.
        // </summary>
        public void StartCollecting()
        {
            Controller =
                DeviceController.StartDevice(measurementType);

            // New code to check the logging file is not already open.
            // If it is already open then write a log message.
            // If not, open the logging file.
            if (loggingFileWriter == null)
            {
                // Check whether the logging file exists -
                // if not create it.
                if (!File.Exists(loggingFileName))
                {
                    loggingFileWriter =
                        File.CreateText(loggingFileName);
                    loggingFileWriter.WriteLine(
                        "Log file status checked - Created");
                    loggingFileWriter.WriteLine("Collecting Started");
                }
                else
                {
                    loggingFileWriter =
                        new StreamWriter(loggingFileName);
                    loggingFileWriter.WriteLine(
                        "Log file status checked - Opened");
                    loggingFileWriter.WriteLine("Collecting Started");
                }
            }
        }
    }
}
```



```
}
else
{
    loggingFileWriter.WriteLine("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
    GetMeasurements();
}
```

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
    // New code to write to the log.
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine("Collecting Stopped");
    }
}
```

```
/// <summary>
/// Enables access to the raw data from the device in whatever
/// units are native to the device.
/// </summary>
/// <returns>The raw data from the device in native
/// format.</returns>
public int GetRawData()
{
    return dataCaptured;
}
```

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem(dummy =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(timer.Next(1000, 5000));
            dataCaptured[x] = controller != null
                ? controller.TakeMeasurement()
                : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];

            if (loggingFileWriter != null)
            {
                loggingFileWriter.WriteLine("Measurement Taken: {0}",
                    mostRecentMeasure.ToString());
            }

            x++;
            if (x == 10)
            {
                x = 0;
            }
        });
    }
}

protected Units unitsToUse;
protected int[] dataCaptured;
protected int mostRecentMeasure;
protected DeviceController controller;
protected DeviceType measurementType;

// New fields and method to implement the logging
// functionality.

protected string loggingFileName;
private TextWriter loggingFileWriter;

/// <summary>
/// Returns the file name of the logging file for the device.
/// </summary>
/// <returns>The file name of the logging file.</returns>
public string GetLoggingFileName()
{
    return loggingFileName;
}

// New methods to implement the IDisposable interface.

/// <summary>
/// Dispose method required for the IDisposable interface.
/// </summary>
public void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}

protected virtual void Dispose(bool disposing)
{
    if (disposing)
    {
        // Check that the log file is closed; if it is not
        // closed, log a message and close it.

        if (loggingFileWriter != null)
        {
            loggingFileWriter.WriteLine("Object Disposed");
            loggingFileWriter.Flush();
            loggingFileWriter.Close();
            loggingFileWriter = null;
        }
    }
}
```

## 任务 5：修改 MeasureMassDevice 类以使用日志

在本任务中，你将修改现有的 MeasureMassDevice 类，以便在实例化类时设置 loggingFileName 字段。

- 1. 打开 MeasureMassDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 MeasureMassDevice.cs。

- 2. 在 MeasureMassDevice 类中，删除注释 TODO: Modify the constructor to set the log filename based on a string parameter，然后修改构造函数以接受名为 logFileName 的字符串参数。在构造函数体中，将 loggingFileName 字段设置为 logFileName 参数。还应更新构造函数的 XML 注释以描述新参数。

你的代码应类似于以下代码示例。

```csharp
// <summary>
// Constructs a new instance of the MeasureMassDevice class.
// </summary>
// <param name="deviceUnits">Specifies the units used natively by the
// device.</param>
// <param name="logFileName">Specifies the required file name used
// for logging in the class.</param>
public MeasureMassDevice(Units deviceUnits, string logFileName)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.MASS;
    loggingFileName = logFileName;
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 2：管理对象使用的资源

### 任务 1：打开启动项目

- 从 E:\Labfiles\Lab 9\Ex2\Starter 文件夹打开 Module9 解决方案。此解决方案包含练习 1 的完整代码和练习 2 的骨架代码：

  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

  - b. 在“打开项目”对话框中，在“文件名”框中，移动到 E:\Labfiles\Lab 9\Ex2\Starter 文件夹，单击 Module9.sln，然后单击“打开”。

### 任务 2：使用测试程序测试日志功能

- 1. 运行 Exercise2 测试程序应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 2. 单击“获取测量值”。此操作会导致应用程序暂停 20 秒，同时生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。

请注意，测量数据默认记录到 E:\Labfiles\Lab 9\LogFile.txt 文件中。

- 3. 应用程序使用来自模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 使用记事本打开 E:\Labfiles\Lab 9 文件夹中的 LogFile.txt 文件：

  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。

  - b. 在记事本中，在“文件”菜单上，单击“打开”。

  - c. 在“打开”对话框中，在“文件名”框中，移动到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 5. 查看 LogFile.txt 文件的内容。

该文件为空。尽管应用程序已从模拟设备检索值并将其写入日志文件，但 TextWriter 对象会在内存中缓存数据，并在刷新或关闭时将其写入底层文件系统。当你关闭应用程序时，你处置了 TextWriter 对象，但未将其内存缓存刷新到日志文件，这就是文件为空的原因。

- 6. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 7. 再次运行 Exercise2 测试程序应用程序，单击“获取测量值”，然后等待数据出现：

  - a. 在 Visual Studio 中，在“调试”菜单上，单击“开始调试”。

  - b. 在 Exercise 2 窗口中，单击“获取测量值”。

- 8. 应用程序使用来自模拟设备的数据填充文本框后，再次单击“获取测量值”。

应用程序将引发未处理的 IOException 异常。引发异常的原因是，每次单击“获取测量值”时，你都会创建 MeasureMassDevice 类的新实例。MeasureMassDevice 类的每个实例都会创建自己的 TextWriter 类实例来记录测量值。测试程序目前不会在“获取测量值”按钮运行的代码完成后处置 MeasureMassDevice 对象。这意味着该对象未关闭，因此保留了对日志文件的锁定。当你尝试创建使用同一日志文件的 MeasureMassDevice 类的第二个实例时，该实例无法访问该文件，因为第一个实例仍在使用它。

- 9. 停止 Exercise 2 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

### 任务 3：修改测试程序以正确处置对象

- 1. 在 Visual Studio 中，打开 Exercise2 测试程序项目中的 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，展开 Exercise2 测试程序项目，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs

- 2. 在 createInstance_Click 方法中，删除 MainWindow.xaml.cs 文件中的 TODO: Modify this method 注释。修改 createInstance_Click 方法，以确保在方法完成时使用 using 块处置 device 字段。

你的代码应类似于以下代码示例。

```
private void createInstance_Click(object sender, RoutedEventArgs e)
{
    using (MeasureMassDevice device =
        new MeasureMassDevice(Units.Metric,
        @"E:\LabFiles\Lab 9\LogFile.txt"))
    {
        device.StartCollecting();
        LoggingFileNameBox.Text = device.GetLoggingFile();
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

### 任务 4：验证对象是否已正确处置

- 1. 运行 Exercise2 测试程序应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 2. 单击“获取测量值”，然后等待数据出现。





3. 应用程序使用模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

4. 打开记事本并查看日志文件：

   a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
   b. 在记事本中，在“文件”菜单上，单击“打开”。
   c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

5. 查看日志文件的内容。

   该文件现在包含窗体上显示的值以及打开和关闭文件时生成的状态消息。当“获取测量值”按钮的代码完成时，它现在会释放 MeasureMassDevice 实例，这会强制 TextWriter 对象将其内存缓存刷新到文件，然后关闭 TextWriter。

6. 关闭记事本：

   - 在“文件”菜单上，单击“退出”。

7. 再次运行 Exercise2 测试 harness 应用程序：

   - 在“调试”菜单上，单击“开始调试”。

8. 单击“获取测量值”，然后等待数据出现。

9. 在 Exercise2 窗口中，再次单击“获取测量值”。应用程序将再暂停 20 秒。

   这次，应用程序不会引发异常。这是因为每次单击“获取测量值”时，资源都会被正确释放。当关闭 TextWriter 对象时，你会释放对文件的锁定，TextWriter 类的新实例现在可以使用同一份日志文件而不会引发异常。

10. 打开记事本并查看日志文件：

    a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
    b. 在记事本中，在“文件”菜单上，单击“打开”。
    c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

11. 查看日志文件的内容。

    该文件包含窗体上显示的最新值。

12. 关闭记事本：

    - 在“文件”菜单上，单击“退出”。

13. 关闭 Exercise 2 窗口。

14. 关闭 Visual Studio：

    - 在“文件”菜单上，单击“退出”。

## Module 10

## 实验室参考答案：封装数据和定义重载运算符

## 目录：

- 实验室 A：创建和使用属性
- 练习 1：在接口中定义属性 2
- 练习 2：在类中实现属性 4
- 练习 3：使用类公开的属性 8
- 实验室 B：创建和使用索引器
- 练习 1：实现索引器以访问控制寄存器中的位 14
- 练习 2：使用类公开的索引器 16
- 实验室 C：重载运算符
- 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型 23
- 练习 2：为 Matrix 类型实现运算符 32
- 练习 3：测试 Matrix 类型的运算符 40

## 实验室 A：创建和使用属性

### 练习 1：在接口中定义属性

### 任务 1：打开启动项目

1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

2. 打开 Microsoft Visual Studio 2010：

   - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段：

   a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
   b. 在“代码片段管理器”对话框中，在“语言”列表中，选择 Visual C#。
   c. 单击“添加”。
   d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 10\Snippets 文件夹，然后单击“选择文件夹”。
   e. 在“代码片段管理器”对话框中，单击“确定”。

4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module10 解决方案：

   a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
   b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：将属性添加到 IMeasuringDeviceWithProperties 接口

1. 查看任务列表：

   a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

2. 打开 IMeasuringDeviceWithProperties.cs 文件：

   - 在解决方案资源管理器中，双击 IMeasuringDeviceWithProperties.cs。

3. 删除注释 TODO: Add properties to the interface.：

   - 删除以下代码行。

   ```
   // TODO: Add properties to the interface.
   ```

4. 向接口添加一个名为 UnitsToUse 的 Units 类型的只读属性。代码应类似于以下代码示例。

   ```
   interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
   {
       Units UnitsToUse { get; }
   }
   ```

5. 向接口添加一个名为 DataCaptured 的 int[] 类型的只读属性。代码应类似于以下代码示例。

   ```
   interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
   {
       Units UnitsToUse { get; }
       int[] DataCaptured { get; }
   }
   ```

6. 向接口添加一个名为 MostRecentMeasure 的 int 类型的只读属性。代码应类似于以下代码示例。

   ```
   interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
   {
       Units UnitsToUse { get; }
       int[] DataCaptured { get; }
       int MostRecentMeasure { get; }
   }
   ```

7. 向接口添加一个名为 LoggingFileName 的 string 类型的读/写属性。

   代码应类似于以下代码示例。

   ```
   interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
   {
       Units UnitsToUse { get; }

       int[] DataCaptured { get; }

       int MostRecentMeasure { get; }

       string LoggingFileName { get; set; }
   }
   ```

8. 生成解决方案并更正任何错误：

   - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 练习 2：在类中实现属性

### 任务 1：打开启动项目

> 注意：仅在无法完成练习 1 时才执行此任务。如果已成功定义 IMeasuringDeviceWithProperties 接口，请直接转到任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

- 打开 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹中的 Module10 解决方案。此解决方案包含 IMeasuringDeviceWithProperties 接口的已完成版本。

   a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
   b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口

1. 查看任务列表：

   a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

2. 打开 MeasureDataDevice.cs 文件：

   - 在解决方案资源管理器中，双击 MeasureDataDevice.cs。

3. 删除注释 TODO: Implement the IMeasuringDeviceWithProperties interface.：

   - 删除以下代码行。

   ```
   // TODO: Implement the IMeasuringDeviceWithProperties interface.
   ```

4. 修改类声明以实现 IMeasuringDeviceWithProperties 接口，而不是 ILoggingMeasuringDevice 接口。

   IMeasuringDeviceWithProperties 接口继承自 ILoggingMeasuringDevice 接口，因此修改声明不会破坏与现有应用程序的兼容性；该类仍可强制转换为 ILoggingMeasuringDevice 接口的实例。

   代码应类似于以下代码示例。

   ```
   public abstract class MeasureDataDevice :
       IMeasuringDeviceWithProperties, IDisposable
   {
       ...
   }
   ```

5. 删除注释 TODO: Add properties specified by the IMeasuringDeviceWithProperties interface.：

   - 删除以下代码行。

   你将在下一步中使用“实现接口”向导来添加属性。

   ```
   // TODO: Add properties specified by the
   IMeasuringDeviceWithProperties interface.
   ```





- 6. 使用“实现接口”向导为 IMeasuringDeviceWithProperties 接口中的每个方法生成方法存根：
  - 右键单击 IMeasuringDeviceWithProperties，指向“实现接口”，然后单击“实现接口”。

- 7. 找到 UnitsToUse 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 UnitsToUse 属性的 get 访问器添加代码以返回 unitsToUse 字段。

你的代码应类似于以下代码示例。

```
public int UnitsToUse
{
    get
    {
        return unitsToUse;
    }
}
```

- 8. 找到 DataCaptured 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认内容。向 DataCaptured 属性的 get 访问器添加代码以返回 dataCaptured 字段。

你的代码应类似于以下代码示例。

```
public int[] DataCaptured
{
    get
    {
        return dataCaptured;
    }
}
```

- 9. 找到 MostRecentMeasure 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 MostRecentMeasure 属性的 get 访问器添加代码以返回 mostRecentMeasure 字段。

你的代码应类似于以下代码示例。

```
public int MostRecentMeasure
{
    get
    {
        return mostRecentMeasure;
    }
}
```

- 10. 找到 LoggingFileName 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 LoggingFileName 属性的 get 访问器添加代码以返回 loggingFileName 字段。

你的代码应类似于以下代码示例。

```
public string LoggingFileName
{
    get
    {
        return loggingFileName;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

- 11. 按以下代码示例所示修改 LoggingFileName 属性的 set 访问器。

注意：有一个名为 Mod10.LoggingFileNamePropertySetAccessor 的代码片段可用，你可以使用它来添加此代码。

```
if (loggingFileWriter == null)
{
    // If the file has not been opened simply update the file name.
    loggingFileName = value;
}
else
{
    // If the file has been opened close the current file first,
    // then update the file name and open the new file.
    loggingFileWriter.WriteLine("Log File Changed:");
    loggingFileWriter.WriteLine("New Log File: {0}", value);
    loggingFileWriter.Close();
    // New update the logging file and open the new file.
    loggingFileName = value;
}
// Check if the logging file exists - if not create it.
if (File.Exists(loggingFileName))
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
loggingFileWriter.WriteLine("Log File Changed Successfully");
}
```

- 要使用 Mod10LoggingFileNamePropertySetAccessor 代码片段，请删除引发 NotImplementedException 异常的语句，并在 set 访问器的左大括号后键入 Mod10LoggingFileNamePropertySetAccessor，然后按 TAB 键。

LoggingFileName 属性的 set 访问器检查日志文件当前是否打开。如果日志文件尚未打开，set 访问器只需更新本地字段。但是，如果日志文件已打开，访问器会关闭当前日志文件，并在更新本地字段的同时使用新文件名打开新日志文件。

- 12. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3：使用类公开的属性

### 任务 1：将测试 harness 添加到解决方案

此实验的测试 harness 应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚修改的 MeasureDataDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类引发的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹中。

  - a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。

  - b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹，单击 Exercise3TestHarness 项目文件，然后单击“打开”。

- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目：

  - 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness，然后单击“设置为启动项目”。

### 任务 2：更新测试 harness

- 1. 查看任务列表：

  - a. 如果任务列表尚未可见，在“视图”菜单上，单击“任务列表”。

  - b. 如果“任务列表”正在显示“用户任务”，则在下拉列表框中单击“注释”。

- 2. 查看测试应用程序的用户界面：

  - 在“解决方案资源管理器”中，双击 MainWindow.xaml。

测试 harness 应用程序包含功能，可让你测试在上一练习中开发的属性。“开始收集”按钮创建 MeasureDataDevice 对象的新实例，并开始从模拟设备收集测量值。该应用程序包括显示应用程序输出的文本框。它还包括一个“更新”按钮，用于更新日志文件的文件名。最后，测试 harness 包含一个按钮，用于停止从模拟设备收集测量值并释放该对象。

- 3. 打开 MainWindow.xaml.cs 文件：

  - 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

注意：在以下步骤中，你将把值存储在 WPF 窗口中 TextBox 控件的 Text 属性中。这是一个字符串属性。在某些步骤中，你可能需要调用 ToString 方法将属性转换为字符串。

- 4. 删除注释 TODO: Add code to set the unitsBox to the current units。

  - 删除以下代码行。

```
// TODO: Add code to set the unitsBox to the current units.
```

- 5. 找到以下代码行。

```
unitsBox.Text = "";
```

- 6. 更新你在上一步中找到的代码，以将 unitsBox 对象的 Text 属性设置为 device 对象的 UnitsToUse 属性。

你的代码应类似于以下代码示例。

```
unitsBox.Text = device.UnitsToUse.ToString();
```

- 7. 删除注释 TODO: Add code to set the mostRecentMeasureBox to the value from the device。

  - 删除以下代码行。

```
// TODO: Add code to set the mostRecentMeasureBox to the value from the device.
```

- 8. 找到以下代码行。

```
mostRecentMeasureBox.Text = "";
```

- 9. 更新你在上一步中找到的代码，以将 mostRecentMeasureBox 对象的 Text 属性设置为 device 对象的 MostRecentMeasure 属性。

你的代码应类似于以下代码示例。

```
mostRecentMeasureBox.Text = device.MostRecentMeasure.ToString();
```

- 10. 删除注释 TODO: Update to use the LoggingFileName property。

  - 删除以下代码行。

```
// TODO: Update to use the LoggingFileName property.
```

- 11. 找到以下代码行。

```
loggingFileNameBox.Text =
device.GetLoggingFile().Replace(labFolder, "");
```

- 12. 更新你在上一步中找到的代码，以将 LoggingFileNameBox 对象的 Text 属性设置为 device 对象的 LoggingFileName 属性。你的代码应以与正在更新的代码相同的方式调用 string 类的 Replace 方法。

你的代码应类似于以下代码示例。

```
loggingFileNameBox.Text = device.LoggingFileName.Replace(labFolder,
"");
```

- 13. 删除注释 TODO: Update to use the DataCaptured property。

  - 删除以下代码行。

```
// TODO: Update to use the DataCaptured property.
```

- 14. 找到以下代码行。

```
rawDataValues.ItemsSource = device.GetRawData();
```

- 15. 更新你在上一步中找到的代码，以将 rawDataValues 对象的 ItemSource 属性设置为 device 对象的 DataCaptured 属性。

你的代码应类似于以下代码示例。

```
rawDataValues.ItemsSource = device.DataCaptured;
```

- 16. 在 updateButton_Click 方法中，删除注释 TODO: Add code to update the log file name property of the device，并添加代码，将 device 对象的 LoggingFileName 属性设置为 labFolder 字段与 loggingFileNameBox 框的 Text 属性的连接。

你的代码应类似于以下代码示例。

```
if (device != null)
{
    device.LoggingFileName = labFolder + loggingFileNameBox.Text;
}
```

- 17. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。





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



- 6. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：有一个名为 Mod10WriteRegisterData 的代码片段可供使用，你可以使用它来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用 Mod10WriteRegisterData 代码片段，在空白行上键入 Mod10WriteRegisterData，然后按 TAB 键。

- 7. 添加一条语句，将消息“Set Bit 1 to 1”写入控制台。
  你的代码应类似于以下代码示例。

```
ControlRegister register = new ControlRegister();
register.RegisterData = 8;

Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();

Console.WriteLine("Set Bit 1 to 1");
```

- 8. 添加一条语句，将 register 对象中索引为 1 的位设置为 1。
  你的代码应类似于以下代码示例。

...

```
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
```

- 9. 添加代码，向控制台写入一个空行。
  你的代码应类似于以下代码示例。

```
...
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
Console.WriteLine();
```

- 10. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

注意：你可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用 Mod10WriteRegisterData 代码片段，在空白行上键入 Mod10WriteRegisterData，然后按 TAB 键。

- 11. 添加一条语句，将消息“Set Bit 0 to 1”写入控制台。
  你的代码应类似于以下代码示例。

```
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
Console.WriteLine();
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
Console.WriteLine("Set Bit 0 to 1");
```

- 12. 添加代码，将 register 对象中索引为 0 的位设置为 1。

  你的代码应类似于以下代码示例。

- ...

```
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
```

- 13. 添加代码，向控制台写入一个空行。

  你的代码应类似于以下代码示例。

- ...

```
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
Console.WriteLine();
```

- 14. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：你可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用 Mod10WriteRegisterData 代码片段，在空白行上键入 Mod10WriteRegisterData，然后按 TAB 键。

- 15. 生成解决方案并更正任何错误：
  在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：使用测试 harness 测试 ControlRegister 类

- 1. 启动 Exercise2TestHarness 应用程序：
  在“调试”菜单上，单击“启动但不调试”。

- 2. 验证控制台输出是否正确。输出应类似于以下代码示例。

```
RegisterData : 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData : 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 7 to 1

RegisterData : 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. 关闭 Exercise2TestHarness 窗口。

- 4. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 实验 C：重载运算符

### 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型

#### 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

- 3. 打开 E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter 文件夹中的 Module10 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

#### 任务 2：创建 Matrix 类

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 打开 Matrix.cs 文件：
  - 在解决方案资源管理器中，双击 Matrix.cs。

- 3. 删除注释 TODO: Add the Matrix class，并向 MatrixOperators 命名空间添加一个公共 Matrix 类。
  你的代码应类似于以下代码示例。

```
namespace MatrixOperators
{
    public class Matrix
    {
       // TODO Add an addition operator to the Matrix class.
       // TODO Add a subtraction operator to the Matrix class.
       // TODO Add a multiplication operator to the Matrix class.
    } // TODO Add the MatrixNotCompatibleException exception class.
}
```

- 4. 向 Matrix 类添加一个名为 data 的二维整数数组。你的代码应类似于以下代码示例。

```
public class Matrix
{
   int[,] data;
   // TODO Add an addition operator to the Matrix class.
   // TODO Add a subtraction operator to the Matrix class.
   // TODO Add a multiplication operator to the Matrix class.
}
```

- 5. 向 Matrix 类添加一个公共构造函数。构造函数应接受一个名为 size 的单个整数参数，并使用构造函数传递的值作为数组每个维度的大小，将 data 数组初始化为方形数组。你的代码应类似于以下代码示例。

```
public class Matrix
{
   int[,] data;
   public Matrix(int size)
   {
      data = new int[size, size];
   }
   ...
}
```





6. 在构造函数之后，添加以下代码以向类添加索引器。您可以手动键入此代码，也可以使用 Mod10MatrixClassIndexer 代码片段。

```csharp
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            return data[RowIndex, ColumnIndex];
        }
    }
    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
```

索引器接受两个参数，一个指示行，另一个指示列。索引器检查这些值是否在当前矩阵的范围内（即它们不大于矩阵），然后从数据数组中返回索引项的值。

- 要使用代码片段，请键入 Mod10MatrixClassIndexer，然后按 TAB 键。

7. 在索引器之后，添加以下代码以重写 Matrix 类的 ToString 方法。您可以手动键入此代码，也可以使用 Mod10MatrixClassToStringMethod 代码片段。

```csharp
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }
    return builder.ToString();
}
```

- 要使用代码片段，请键入 Mod10MatrixClassToStringMethod，然后按 TAB 键。

- 8. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

#### 任务 3：创建 MatrixNotCompatibleException 异常类

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 如果尚未打开，请打开 Matrix.cs 文件：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 3. 删除注释 TODO: Add the MatrixNotCompatibleException exception class，并向 MatrixOperators 命名空间添加一个公共 MatrixNotCompatibleException 类。

您的代码应类似于以下代码示例。

```csharp
namespace MatrixOperators
{
    public class Matrix
    {
        ...
    }
}
public class MatrixNotCompatibleException
{
}
```

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
}
```

- 5. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 firstMatrix 字段，并将其实例化为 null。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
}
```

- 6. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 secondMatrix 字段，并将其实例化为 null。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
}
```

- 7. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 FirstMatrix 属性，然后添加一个返回 firstMatrix 字段的 get 访问器。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
}
```

- 8. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 SecondMatrix 属性，然后添加一个返回 secondMatrix 字段的 get 访问器。您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;

    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }

    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
}
```

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。您可以手动键入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

```csharp
public MatrixNotCompatibleExceptionClassConstructors()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}

public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- 要使用代码片段，请键入 Mod10MatrixNotCompatibleExceptionClassConstructors，然后按 TAB 键。

- 10. 向 MatrixNotCompatibleException 类添加一个构造函数。该构造函数应接受两个 Matrix 对象和一个字符串对象作为参数。构造函数应使用字符串对象调用基构造函数，并使用 Matrix 参数实例化 matrix1 和 matrix2 字段。您的代码应类似于以下代码示例。

```csharp
public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
```

- 11. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在练习结束时，您的代码应类似于以下代码示例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
    public class Matrix
    {
        int[,] data;
        public Matrix(int Size)
        {
            data = new int[Size, Size];
        }
        public int this[int RowIndex, int ColumnIndex]
        {
            get
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    return data[RowIndex, ColumnIndex];
                }
            }
            set
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    data[RowIndex, ColumnIndex] = value;
                }
            }
        }
        public override string ToString()
        {
            StringBuilder builder = new StringBuilder();
            // Iterate over every row in the matrix.
            for (int x = 0; x < data.GetLength(0); x++)
            {
                // Iterate over every column in the matrix.
                for (int y = 0; y < data.GetLength(1); y++)
                {
                    builder.AppendFormat("{0}\t", data[x, y]);
                }
                builder.Append(Environment.NewLine);
            }
            return builder.ToString();
        }
    }
}
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
    public MatrixNotCompatibleException()
        : base()
    {
    }
    public MatrixNotCompatibleException(string message)
        : base(message)
    {
    }
    public MatrixNotCompatibleException(string message,
        Exception innerException)
        : base(message, innerException)
    {
    }
    public MatrixNotCompatibleException(SerializationInfo info,
        StreamingContext context)
        : base(info, context)
    {
    }
    public MatrixNotCompatibleException(Matrix matrix1,
        Matrix matrix2, string message)
        : base(message)
    {
        firstMatrix = matrix1;
        secondMatrix = matrix2;
    }
}





## 练习 2：为矩阵类型实现运算符

### 任务 1：打开入门项目

注意：仅在您无法完成练习 1 时才执行此任务。如果您已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接继续执行任务 2：向 Matrix 类添加加法运算符。

- 在 E:\Labfiles\Lab 10\Lab C\Ex2\Starter 文件夹中打开 Module10 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 10\Lab C\Ex2\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：向 Matrix 类添加加法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 打开 Matrix.cs 文件：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释 TODO: Add an addition operator to the Matrix class 替换为 + 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
  您的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 + 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此您只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。

  您的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 如果两个矩阵的大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类的新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

  您的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 向 + 运算符添加代码，以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的和，并将结果存储在 newMatrix 矩阵的相应位置中。

  提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

  您的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。您的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：向 Matrix 类添加减法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 如果 Matrix.cs 文件尚未打开，请打开它：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释 TODO Add a subtraction operator to the Matrix class 替换为 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
  您的代码应类似于以下代码示例。

```
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此您只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
  您的代码应类似于以下代码示例。

```
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 如果两个矩阵的大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类的新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

  您的代码应类似于以下代码示例。

```
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 向 - 运算符添加代码，以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的差，并将结果存储在 newMatrix 矩阵的相应位置中。

  您的代码应类似于以下代码示例。

```
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                matrix1.data[x, y] - matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 - 运算符的结果返回。您的代码应类似于以下代码示例。

```
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                matrix1.data[x, y] - matrix2.data[x, y];
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 4：向 Matrix 类添加乘法运算符

- 查看任务列表：



- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 如果尚未打开，请打开 Matrix.cs 文件：

  - • 在“解决方案资源管理器”中，双击 Matrix.cs。

- 3. 将注释“TODO 向 Matrix 类添加乘法运算符”替换为 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。

你的代码应类似于以下代码示例。

```
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
}
```

- 4. 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。

你的代码应类似于以下代码示例。

```
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 5. 向条件块添加代码，以创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与源矩阵大小相同的矩阵。

你的代码应类似于以下代码示例。

```
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 6. 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x_a,b，必须计算第一个矩阵中第 a 行的每个值与第二个矩阵中第 b 列的每个值的乘积之和。

你的代码应类似于以下代码示例。

```
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
  if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
  {
    Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    // Iterate over every row in the matrix.
    for (int x = 0; x < matrix1.data.GetLength(0); x++)
    {
      // Iterate over every column in the matrix.
      for (int y = 0; y < matrix1.data.GetLength(1); y++)
      {
        int temp = 0;
        for (int z = 0; z < matrix1.data.GetLength(0); z++)
        {
          temp += matrix1.data[x, z] * matrix2.data[z, y];
        }
        newMatrix.data[x, y] = temp;
      }
    }
  }
  else
  {
    throw new MatrixNotCompatibleException
    (matrix1, matrix2, "Matrices not the same size");
  }
}
```

- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。

你的代码应类似于以下代码示例。

```
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));

        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                int temp = 0;
                for (int z = 0; z < matrix1.data.GetLength(0); z++)
                {
                    temp += matrix1.data[x, z] * matrix2.data[z, y];
                }
                newMatrix.data[x, y] = temp;
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 8. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## Exercise 3: 测试 Matrix 类型的运算符

### 任务 1: 将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹中。

  - a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。

  - b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹，单击 Exercise3TestHarness 项目文件，然后单击“打开”。

- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目：

  - • 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness，然后单击“设为启动项目”。

### 任务 2: 添加代码以测试 Matrix 类中的运算符

- 1. 审阅任务列表：

  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 Program.cs 文件：

  - • 在“解决方案资源管理器”中，双击 Program.cs。

- 3. 审阅 Main 方法。

此方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并使用示例数据填充它们。然后该方法使用 ToString 方法将它们的内容显示到控制台。

- 4. 删除 TODO 注释：

  - • 删除以下代码行。

```
// TODO: Add code to test the operators in the Matrix class.
```

- 5. 添加一条语句，将消息“Matrix 1 + Matrix 2”写入控制台。

你的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 + Matrix 2 :");
```

- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象的和填充它。

你的代码应类似于以下代码示例。

```
Matrix matrix3 = matrix1 + matrix2;
```

- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。你的代码应类似于以下代码示例。

```
Console.WriteLine(matrix3.ToString());
Console.WriteLine();
```

- 8. 添加一条语句，将消息“Matrix 1 - Matrix 2.”写入控制台。你的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 - Matrix 2:");
```

- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。你的代码应类似于以下代码示例。

```
Matrix matrix4 = matrix1 - matrix2;
```

- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。你的代码应类似于以下代码示例。

```
Console.WriteLine(matrix4.ToString());
Console.WriteLine();
```

- 11. 添加一条语句，将消息“Matrix 1 x Matrix 2.”写入控制台。你的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 x 2:");
```

- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象的乘积填充它。你的代码应类似于以下代码示例。

```
Matrix matrix5 = matrix1 * matrix2;
```

- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。

你的代码应类似于以下代码示例。

```
Console.WriteLine(matrix5.ToString());
Console.WriteLine();
```

- 14. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3: 使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 2. 验证控制台输出是否正确。输出应类似于以下内容。

```
Matrix 1:
1 2 3
4 5 6
7 8 9

Matrix 2:
9 8 7
6 5 4
3 2 1

Matrix 1 + 2:
10 10 10
10 10 10
10 10 10

Matrix 1 - 2:
-8 -6 -4
-2 0 2
4 6 8

Matrix 1 x 2:
30 24 18
84 69 54
138 114 90
```

- 3. 关闭控制台窗口。





4. 关闭 Visual Studio：
   - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 第 11 模块

## 实验答案：解耦方法和处理事件

内容：

- 练习 1：引发和处理事件 2
- 练习 2：使用 Lambda 表达式指定代码 17

## 实验 11：解耦方法和处理事件

### 练习 1：引发和处理事件

### 任务 1：打开 Events 解决方案

1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

2. 打开 Microsoft Visual Studio 2010：
   * 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。

3. 在 E:\Labfiles\Lab 11\Ex1\Starter 文件夹中打开 Events 解决方案：
   a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
   b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 11\Ex1\Starter 文件夹，单击 Events.sln，然后单击“打开”。

### 任务 2：创建扩展 IMeasuringDevice 接口的新接口

1. 在 MeasuringDevice 项目中，在名为 IEventEnabledMeasuringDevice.cs 的文件中添加名为 IEventEnabledMeasuringDevice 的新接口：
   a. 在“解决方案资源管理器”中，右键单击 MeasuringDevice 项目，指向“添加”，然后单击“新建项”。
   b. 在“添加新项 - MeasuringDevice”对话框中，在“已安装的模板”下，单击“代码”，在模板列表中，单击“接口”。
   c. 在“名称”框中，键入 IEventEnabledMeasuringDevice.cs，然后单击“添加”。

注意：创建扩展现有接口的新接口是良好的编程实践，因为它保留了原始接口的结构，以便与现有代码保持向后兼容。所有现有代码都可以引用原始接口，而新代码可以引用新接口并利用任何新功能。

2. 修改接口定义，使 IEventEnabledMeasuringDevice 接口扩展 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
}
...
```

3. 在 IEventEnabledMeasuringDevice 接口中，使用基础 EventHandler 委托添加名为 NewMeasurementTaken 的事件。

你的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
    event EventHandler NewMeasurementTaken;
}
...
```

4. 生成应用程序以使 Microsoft IntelliSense 反映你的更改：

* 在“生成”菜单上，单击“生成解决方案”，然后更正任何错误。

### 任务 3：将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类

1. 审查任务列表：

   a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

   b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

2. 找到“TODO - 修改类定义以实现扩展接口”任务，然后双击此任务。此任务位于 MeasureDataDevice 类文件中。

3. 删除“TODO - 修改类定义以实现扩展接口”注释，然后修改类定义以实现 IEventEnabledMeasuringDevice 接口，而非 IMeasuringDevice 接口：

   - 在代码文件顶部的类定义中，将 IMeasuringDevice 替换为 IEventEnabledMeasuringDevice。

你的代码应类似于以下代码示例。

```
...
public abstract class MeasureDataDevice :
IEventEnabledMeasuringDevice, IDisposable
{ ...
```

4. 在任务列表中，找到“TODO - 添加 NewMeasurementTaken 事件”任务，然后双击此任务。此任务位于 MeasureDataDevice 类的末尾。

5. 删除“TODO - 添加 NewMeasurementTaken 事件”注释，然后使用与接口相同的签名声明名为 NewMeasurementTaken 的事件。

你的代码应类似于以下代码示例。

```
/// <summary>
/// class implementation of the NewMeasurementTaken event.
/// </summary>
public event EventHandler NewMeasurementTaken;
...
// TODO - Add an OnMeasurementTaken method.
...
```

6. 在事件下方，删除“TODO - 添加 OnMeasurementTaken 方法”注释，然后添加名为 OnNewMeasurementTaken 的受保护虚拟方法。该方法不应接受任何参数，并且返回类型应为 void。MeasureDataDevice 类将使用此方法引发 NewMeasurementTaken 事件。

你的代码应类似于以下代码示例。

```
...
// Method to raise the NewMeasurementTaken event.
protected virtual void OnNewMeasurementTaken()
{
... }
...
```

7. 在 OnNewMeasurementTaken 方法中，添加代码以检查是否有 NewMeasurementTaken 事件的订阅者；如果有，则引发该事件。EventHandler 委托的签名定义了两个参数：一个 object 参数，指示引发事件的对象；以及一个 EventArgs 参数，提供传递给事件处理程序的任何其他数据。将 object 参数设置为 this，将 EventArgs 参数设置为 null。

> 注意：在引发事件之前检查是否有事件订阅者是良好的编程实践。如果事件没有订阅者，则相关委托为 null，如果引发事件，Microsoft .NET Framework 运行时将引发异常。

你的代码应类似于以下代码示例。

```
...
protected virtual void OnNewMeasurementTaken()
{
    if (NewMeasurementTaken != null)
        NewMeasurementTaken(this, null);
}
...
```

### 任务 4：将 BackgroundWorker 成员添加到 MeasureDataDevice 类

1. 在任务列表中，找到“TODO - 声明 BackgroundWorker 以生成数据”任务，然后双击此任务。此任务位于 MeasureDataDevice 类的顶部附近。

2. 删除“TODO - 声明 BackgroundWorker 以生成数据”注释，然后向类中添加名为 dataCollector 的私有 BackgroundWorker 成员。

你的代码应类似于以下代码示例。

```
//-
/// BackgroundWorker member to generate measurements.
private BackgroundWorker dataCollector;
//-
/// <summary>
...
```

### 任务 5：将 GetMeasurements 方法添加到 MeasureDataDevice 类

GetMeasurements 方法将初始化 dataCollector BackgroundWorker 成员以轮询新测量值，并在每次检测到新测量值时引发 NewMeasurementTaken 事件。

1. 在任务列表中，找到“TODO - 实现 GetMeasurements 方法”任务，然后双击此任务。

2. 删除“TODO - 实现 GetMeasurements 方法”注释，然后向类中添加名为 GetMeasurements 的新方法。该方法不应接受任何参数，并且不返回值。

你的代码应类似于以下代码示例。

```
// Add a GetMeasurements method to configure and start the
// BackgroundWorker.
private void GetMeasurements()
{
    ...
}
```

3. 在 GetMeasurements 方法中，添加代码以执行以下操作：

   a. 实例化 dataCollector BackgroundWorker 成员。

   b. 指定 dataCollector BackgroundWorker 成员支持取消。

   c. 指定 dataCollector BackgroundWorker 成员在运行时报告进度。

提示：设置 WorkerSupportsCancellation 和 WorkerReportsProgress 属性。

你的代码应类似于以下代码示例。

```
...
private void GetMeasurements()
{
    dataCollector = new BackgroundWorker();
    dataCollector.WorkerSupportsCancellation = true;
    dataCollector.WorkerReportsProgress = true;
} ...
```

4. 添加以下代码以实例化引用名为 dataCollector_DoWork 的方法的 DoWorkEventHandler 委托。将委托附加到 dataCollector 成员的 DoWork 事件属性。当引发 DoWork 事件时，dataCollector 对象将调用 dataCollector_DoWork 方法。

提示：使用 IntelliSense 为 dataCollector_DoWork 方法生成代码存根。为此，键入代码行的第一部分，直到 += 运算符，然后按两次 TAB 键。Visual Studio 使用内置代码段完成代码行，然后添加方法存根。每次使用 += 复合赋值运算符将事件处理程序挂钩到事件时，都可以执行此操作。

```
...
dataCollector.WorkerReportsProgress = true;
dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);
}
...
```

5. 使用与上一步相同的技术，实例化引用名为 dataCollector_ProgressChanged 的方法的 ProgressChangedEventHandler 委托。将此委托附加到 dataCollector 成员的 ProgressChanged 事件属性。当引发 ProgressChanged 事件时，dataCollector 对象将调用 dataCollector_ProgressChanged 方法。你的代码应类似于以下代码示例。

```
...
dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);
dataCollector_ProgressChanged += new
    ProgressChangedEventHandler(dataCollector_ProgressChanged);
}
...
```

6. 添加代码以异步启动 dataCollector BackgroundWorker 对象运行。你的代码应类似于以下代码示例。




...
dataCollector.ProgressChanged += new
ProgressChangedEventHandler(dataCollector_ProgressChanged);
dataCollector.RunWorkerAsync();
}
...

## Task 6: 实现 dataCollector_DoWork 方法

- 1. 在 GetMeasurements 方法下方，找到 dataCollector_DoWork 方法。

  该方法在前一任务中生成。它在后台线程上运行，目的是收集和存储测量数据。

- 2. 在 dataCollector_DoWork 方法中，删除引发 NotImplementedException 异常的语句，并添加代码以执行以下操作：

  - a. 使用包含 10 个项的新整数数组实例化 dataCaptured 数组。

  - b. 定义一个初始值为零的整数 i。您将使用此变量来跟踪 dataCaptured 数组中的当前位置。

  - c. 添加一个 while 循环，该循环运行直到 dataCollector.CancellationPending 属性为 false。

  您的代码应类似于以下代码示例。

  ```
  ...
  void dataCollector_DoWork(object sender, DoWorkEventArgs e)
  {
  dataCaptured = new int[10];
  int i = 0;
  while (!(dataCollector.CancellationPending))
  {
  }
  ...
  ```

- 3. 在 while 循环中，添加代码以执行以下操作：

  - a. 调用 controller.TakeMeasurement 方法，并将结果存储在 dataCaptured 数组中整数 i 指示的位置。controller 对象的 TakeMeasurement 方法会阻塞，直到有新的测量值可用。

  - b. 更新 mostRecentMeasure 属性，使其包含 dataCaptured 数组中整数 i 指示位置的值。

  - c. 如果 disposed 变量的值为 true，则终止 while 循环。此步骤可确保在销毁 MeasureDataDevice 对象时停止测量收集。

  您的代码应类似于以下代码示例。

  ```
  ...
  while (!dataCollector.CancellationPending)
  {
      dataCaptured[i] = controller.TakeMeasurement();
      mostRecentMeasure = dataCaptured[i];

      if (disposed)
      {
          break;
      }
  }
  ...
  ```

- 4. 在 while 循环中，在您在上一步中添加的语句之后添加代码，以执行以下操作：

  - a. 检查 loggingFileWriter 属性是否为 null。

  - b. 如果 loggingFileWriter 属性不为 null，则调用 loggingFileWriter.WriteLine 方法，传递格式为 "Measurement - mostRecentMeasure" 的字符串参数，其中 mostRecentMeasure 是 mostRecentMeasure 变量的值。

  > 注意：loggingFileWriter 属性是一个简单的 StreamWriter 对象，用于写入文本文件。此属性在 StartCollecting 方法中初始化。您可以使用 WriteLine 方法向 StreamWriter 对象写入。

  您的代码应类似于以下代码示例。

  ```
  ...
      break;
  }
  if (loggingFileWriter != null)
  {
      loggingFileWriter.WriteLine
      ("Measurement - {0}", mostRecentMeasure.ToString());
  }
  ...
  ```

- 5. 在 while 循环末尾添加一行代码以调用 dataCollector.ReportProgress 方法，并将零作为参数传递。

  ReportProgress 方法会引发 ReportProgress 事件，通常用于返回分配给 BackgroundWorker 对象的任务的百分比完成情况。您可以使用 ReportProgress 事件在用户界面 (UI) 中更新进度条或时间估计。在此示例中，由于任务将无限期运行直到被取消，您将使用 ReportProgress 事件作为机制，提示 UI 使用新测量值刷新显示。

  您的代码应类似于以下代码示例。

  ```
  ...
      loggingFileWriter.WriteLine
      ("Measurement - {0}", mostRecentMeasure.ToString());
  }
  dataCollector.ReportProgress(0);
  }
  ...
  ```

- 6. 在 while 循环末尾添加代码以执行以下操作：

  - a. 递增整数 i。

  - b. 如果整数的值大于 9，则将 i 重置为零。

  您正在使用整数 i 作为指向 dataCaptured 数组中下一个要写入位置的指针。此数组有空间存储 10 个测量值。当元素 9 填满后，设备将开始从元素 0 处覆盖数据。

  您的代码应类似于以下代码示例。

  ```
  ... dataCollector.ReportProgress(0);

  i++;
  if (i > 9)
  {
      i = 0;
  }
  ...
  ```

## Task 7: 实现 dataCollector_ProgressChanged 方法

- 1. 找到 dataCollector_ProgressChanged 方法。

  此方法在早期任务中生成。当引发 ProgressChanged 事件时，它会运行。在此练习中，当 dataCollector_DoWork 方法获取并存储新测量值时，会发生此事件。

- 2. 在事件处理程序中，删除异常代码，然后调用 OnNewMeasurementTaken 方法，不传递参数。

  OnNewMeasurementTaken 方法会引发您之前定义的 NewMeasurementTaken 事件。您将修改 UI 以订阅此事件，以便在引发该事件时，UI 可以更新显示的信息。

  您的代码应类似于以下代码示例。

  ```
  ... void dataCollector_ProgressChanged(object sender,
      ProgressChangedEventArgs e)
  {
      OnNewMeasurementTaken();
  }
  ...
  ```

## Task 8: 调用 GetMeasurements 方法以开始收集测量值

- 1. 在任务列表中，找到 TODO - 调用 GetMeasurements 方法任务，然后双击此任务。此任务位于 StartCollecting 方法中。

- 2. 删除 TODO - 调用 GetMeasurements 方法注释，并添加一行代码以调用 GetMeasurements 方法。

  您的代码应类似于以下代码示例。

  ```
  ...
  else
      loggingFileWriter.WriteLine("Log file status checked - Already open");
      loggingFileWriter.WriteLine("Collecting Started");
  }
  GetMeasurements();
  }
  ...
  ```

## Task 9: 调用 CancelAsync 方法以停止收集测量值

- 1. 在任务列表中，找到 TODO - 取消数据收集器任务，然后双击此任务。此任务位于 StopCollecting 方法中。

- 2. 删除 TODO - 取消数据收集器注释，并添加代码以执行以下操作：

  - a. 检查 dataCollector 成员不为 null。

  - b. 如果 dataCollector 成员不为 null，则调用 CancelAsync 方法以停止 dataCollector BackgroundWorker 对象执行的工作。

  您的代码应类似于以下代码示例。

  ```
  ... }
  // Stop the data collection BackgroundWorker.
  if (dataCollector != null)
  {
      dataCollector.CancelAsync();
  }
  ...
  ```

## Task 10: 销毁 MeasureDataDevice 对象时处置 BackgroundWorker 对象

- 1. 在任务列表中，找到 TODO - 处置数据收集器任务，然后双击此任务。此任务位于 MeasureDataDevice 类的 Dispose 方法中。

- 2. 删除 TODO - 处置数据收集器注释，并添加代码以执行以下操作：

  - a. 检查 dataCollector 成员不为 null。

  - b. 如果 dataCollector 成员不为 null，则调用 Dispose 方法以处置 dataCollector 实例。

  您的代码应类似于以下代码示例。

  ```
  ...
  }
  // Dispose of the dataCollector BackgroundWorker object.
  if (dataCollector != null)
  {
      dataCollector.Dispose();
  }
  }
  ...
  ```

## Task 11: 更新 UI 以处理测量事件

- 1. 在任务列表中，找到 TODO - 声明引用 NewMeasurementEvent 的委托任务，然后双击此任务。此任务位于 MainWindow.xaml 窗口的代码隐藏文件中。

- 2. 删除注释，并添加代码以定义名为 newMeasurementTaken 的 EventHandler 类型委托。

  您的代码应类似于以下代码示例。

  ```
  ...
  MeasureDataDevice device;

  EventHandler newMeasurementTaken;

  private void startCollecting_Click(object sender, RoutedEventArgs e)
  ...
  ```

- 3. 在 **startCollecting_Click** 方法中，删除注释 TODO - 使用委托引用事件处理程序，并添加代码以使用基于名为 **device_NewMeasurementTaken** 的方法的新 **EventHandler** 委托初始化 **newMeasurementTaken** 委托。您将在下一任务中创建 **device_NewMeasurementTaken** 方法。

  **注意：** 您无法使用 IntelliSense 自动生成 **device_NewMeasurementTaken** 方法的存根，如同您在早期任务中所做的那样。

  您的代码应类似于以下代码示例。

  ```
  ...
  // Hook up the delegate to an event handler method.
  newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
  // TODO - Hook up the event handler to the event.
  ...
  ```

- 4. 在 **startCollecting_Click** 方法中，删除注释 TODO - 将事件处理程序连接到事件，并添加代码以将 **newMeasurementTaken** 委托连接到 device 对象的 **NewMeasurementTaken** 事件。**device** 对象是 **MeasureDataDevice** 类的实例，该类继承自 **MeasureDataDevice** 抽象类。

  **提示：** 要将委托连接到事件，请在事件上使用 `+=` 复合赋值运算符。

  您的代码应类似于以下代码示例。

  ```
  ...
  newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
  device.NewMeasurementTaken += newMeasurementTaken;
  LoggingFileNameBox.Text = device.GetLoggingFile();
  ...
  ```




## Task 12: 实现 device_NewMeasurementTaken 事件处理方法

- 1. 在任务列表中，找到 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量更新 UI 的任务，然后双击此任务。

- 2. 删除 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量更新 UI 的注释，并添加一个名为 device_NewMeasurementTaken 的私有事件处理程序方法。该方法不应返回值，但应采用以下参数：

  - a. 一个名为 sender 的对象。

  - b. 一个名为 e 的 EventArgs 对象。

您的代码应类似于以下代码示例。

```
...
private void device_NewMeasurementTaken(object sender, EventArgs e)
{
}
private void updateButton_Click(object sender, RoutedEventArgs e)
...
```

- 3. 在 device_NewMeasurementTaken 方法中，添加代码以检查 device 成员不为 null。如果 device 成员不为 null，则执行以下任务：

  - a. 使用 device.MostRecentMeasure 属性的值更新 mostRecentMeasureBox 文本框的 Text 属性。

    提示：使用 ToString 方法将 device.MostRecentMeasure 属性返回的值从整数转换为字符串。

  - b. 使用 device.MetricValue 方法返回的值更新 metricValueBox 文本框的 Text 属性。

  - c. 使用 device.ImperialValue 方法返回的值更新 imperialValueBox 文本框的 Text 属性。

  - d. 将 rawDataValues.ItemsSource 属性重置为 null。

  - e. 将 rawDataValues.ItemsSource 属性设置为 device.GetRawData 方法返回的值。

注意：最后两个步骤都是必需的，以确保 Windows Presentation Foundation (WPF) 窗口上原始数据框使用的数据绑定机制正确更新显示。

您的代码应类似于以下代码示例。

```
...
private void device_NewMeasurementTaken(object sender, EventArgs e)
{
    if (device != null)
    {
        mostRecentMeasureBox.Text =
            device.MostRecentMeasure.ToString();
        metricValueBox.Text = device.MetricValue().ToString();
        imperialValueBox.Text = device.ImperialValue().ToString();
        rawDataValues.ItemsSource = null;
        rawDataValues.ItemsSource = device.GetRawData();
    }
}
...
```

## Task 13: 断开事件处理程序

- 1. 在任务列表中，找到 TODO - 断开事件处理程序任务，然后双击此任务。此任务位于 stopCollecting_Click 方法中，该方法在用户单击停止收集按钮时运行。

- 2. 删除 TODO - 断开事件处理程序注释，并添加代码以将 newMeasurementTaken 委托从 device.NewMeasurementTaken 事件断开。

  提示：要从事件断开委托，请在事件上使用 -= 复合赋值运算符。

您的代码应类似于以下代码示例。

```
...
    device.StopCollecting();
    device.NewMeasurementTaken -= newMeasurementTaken;
}
...
```

## Task 14: 测试解决方案

- 1. 生成项目并更正任何错误：

  在生成菜单上，单击生成解决方案。

- 2. 启动应用程序：

  在调试菜单上，单击开始调试。

- 3. 单击开始收集，并验证测量值开始出现在原始数据框中。

应用程序使用的 MeasureMassDevice 对象采集公制测量值并将其存储，然后引发 NewMeasurementTaken 事件。该事件调用代码以使用最新信息更新 UI。继续观察原始数据列表框，以查看缓冲区填充数据并开始覆盖较早值。

- 4. 单击停止收集，并验证 UI 不再更新。

- 5. 再次单击开始收集。验证原始数据列表框已清除，并且新测量数据已被捕获并显示。

- 6. 单击停止收集。

- 7. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2: 使用 Lambda 表达式指定代码

## Task 1: 打开 Events 解决方案

- 打开 E:\Labfiles\Lab 11\Ex2\Starter 文件夹中的 Events 解决方案：

  - a. 在 Visual Studio 中，在文件菜单上，指向打开，然后单击项目/解决方案。

  - b. 在打开项目对话框中，移动到 E:\Labfiles\Lab 11\Ex2\Starter 文件夹，单击 Events.sln，然后单击打开。

> 注意：Ex2 文件夹中的 Events 解决方案在功能上与您在练习 1 中完成的代码相同；但是，它包含一个更新的任务列表，以使您能够完成此练习。

## Task 2: 定义新的 EventArgs 类以支持心跳事件

- 1. 在 MeasuringDevice 项目中，添加一个名为 HeartBeatEvent.cs 的新代码文件：

  - a. 在解决方案资源管理器中，右键单击 MeasuringDevice 项目，指向添加，然后单击新建项。

  - b. 在添加新项 - MeasuringDevice 对话框中，在模板列表中单击代码文件。

  - c. 在名称框中，键入 HeartBeatEvent，然后单击添加。

- 2. 在代码文件中，添加 using 指令以将 System 命名空间引入作用域。

您的代码应类似于以下代码示例。

```
using System;
```

- 3. 在 MeasuringDevice 命名空间中定义一个名为 HeartBeatEventArgs 的新类。该类应继承 EventArgs 类。

> 注意：自定义事件参数类可以包含任意数量的属性；这些属性在引发事件时存储信息，使事件处理程序在处理事件时能够接收特定于事件的信息。

您的代码应类似于以下代码示例。

```
...
namespace MeasuringDevice
{
    public class HeartBeatEventArgs : EventArgs
    {
    }
}
```

- 4. 在 HeartBeatEventArgs 类中，添加一个名为 TimeStamp 的只读自动 DateTime 属性。

您的代码应类似于以下代码示例。

```
...
public class HeartBeatEventArgs : EventArgs
{
    public DateTime TimeStamp { get; private set; }
}
...
```

- 5. 向 HeartBeatEventArgs 类添加一个构造函数。构造函数不应接受参数，并将 TimeStamp 属性初始化为构造类时的日期和时间。构造函数还应调用基类构造函数。

您的代码应类似于以下代码示例。

```
public class HeartBeatEventArgs : EventArgs
{
    ...
    public HeartBeatEventArgs()
        : base()
    {
        this.TimeStamp = DateTime.Now;
    }
}
```

## Task 3: 声明新的委托类型

- 在 HeartBeatEventArgs 类下方，声明一个名为 HeartBeatEventHandler 的公共委托类型。该委托应引用一个不返回值但具有以下参数的方法：

  - a. 一个名为 sender 的对象参数。

  - b. 一个名为 args 的 HeartBeatEventArgs 参数。

您的代码应类似于以下代码示例。

```
// Delegate defining the HeartBeat event signature.
public delegate void HeartBeatEventHandler
    (object sender, HeartBeatEventArgs args);
...
```

## Task 4: 更新 IEventEnabledMeasuringDevice 接口

- 1. 在任务列表中，找到 TODO - 在接口中定义新事件任务，然后双击此任务。此任务位于 IEventEnabledMeasuringDevice 接口中：

  - a. 如果任务列表不可见，请在视图菜单上单击任务列表。

  - b. 如果任务列表显示用户任务，请在下拉列表框中单击注释。

  - c. 双击 TODO - 在接口中定义新事件任务。

- 2. 删除此注释并向接口添加名为 HeartBeat 的事件。该事件应指定订阅者使用 HeartBeatEventHandler 委托类型来指定引发事件时要运行的方法。您的代码应类似于以下代码示例。

```
...
// Event that fires every heartbeat.
event HeartBeatEventHandler HeartBeat;
...
// TODO - Define the HeartBeatInterval property in the interface.
...
```

- 3. 删除 TODO - 在接口中定义 HeartBeatInterval 属性注释，然后向接口添加一个名为 HeartBeatInterval 的只读整数属性。您的代码应类似于以下代码示例。

```
...
// Read-only heartbeat interval - set in constructor.
int HeartBeatInterval { get; }
}
...
```

## Task 5: 将 HeartBeat 事件和 HeartBeatInterval 属性添加到 MeasureDataDevice 类

- 1. 在任务列表中，找到 TODO - 添加 HeartBeatInterval 属性任务，然后双击此任务。此任务位于 MeasureDataDevice 类中。




- 2. 移除 TODO - 添加 HeartBeatInterval 属性注释，并添加名为 heartBeatIntervalTime 的受保护整数成员。

  你的代码应类似于以下代码示例。

  ```
  ... Heartbeat interval in milliseconds.
  protected int heartBeatIntervalTime;
  // TODO - Add the HeartBeat event.
  ...
  ```

- 3. 添加代码以实现 IEventEnabledMeasuringDevice 接口定义的公共整数属性 HeartBeatInterval。当调用 get 访问器方法时，该属性应返回 heartBeatIntervalTime 成员的值。该属性应具有私有 set 访问器方法，以使构造函数能够设置该属性。

  你的代码应类似于以下代码示例。

  ```
  ... protected int heartBeatIntervalTime;
  public int HeartBeatInterval
  {
      get
      {
          return heartBeatIntervalTime;
      }
  }
  // TODO - Add the HeartBeat event.
  ...
  ```

- 4. 移除 TODO - 添加 HeartBeat 事件注释，并添加 IEventEnabledMeasuringDevice 接口定义的 HeartBeat 事件。

  你的代码应类似于以下代码示例。

  ```
  ... Event that fires every heartbeat
  public event HeartBeatEventHandler HeartBeat;
  // TODO - Add the OnHeartBeat method to fire the event.
  ...
  ```

- 5. 移除 TODO - 添加 OnHeartBeat 方法以触发事件注释，并添加名为 OnHeartBeat 的受保护虚拟 void 方法，该方法不接受参数。你的代码应类似于以下代码示例。

  ```
  /// <summary>
  /// Overrideable method to fire the OnHeartBeat event.
  /// </summary>
  protected virtual void OnHeartBeat()
  {
  }

  // TODO - Declare the BackgroundWorker to generate the heartbeat.
  ...
  ```

- 6. 在 OnHeartBeat 方法中，添加代码以执行以下操作：
  - a. 检查 HeartBeat 事件是否有任何订阅者。
  - b. 如果事件有订阅者，则引发事件，将当前对象和 HeartBeatEventArgs 对象的新实例作为参数传递。
  你的代码应类似于以下代码示例。

  ```
  ...
  protected virtual void OnHeartBeat()
  {
      if (HeartBeat != null)
      {
          HeartBeat(this, new HeartBeatEventArgs());
      }
  }
  ...
  ```

## 任务 6：使用 BackgroundWorker 对象生成心跳

- 1. 移除 TODO - 声明用于生成心跳的 BackgroundWorker 注释，然后定义名为 heartBeatTimer 的私有 BackgroundWorker 对象。你的代码应类似于以下代码示例。

  ```
  ...
  // Background worker object to host the heartbeat thread.
  private BackgroundWorker heartBeatTimer;
  ```

  ```
  // TODO - Create a method to configure the background Worker by using
  // Lambda Expressions.
  ...
  ```

- 2. 移除 TODO - 使用 Lambda 表达式配置 BackgroundWorker 的方法注释，并声明名为 StartHeartBeat 的私有方法，该方法不接受参数且不返回值。你的代码应类似于以下代码示例。

  ```
  ...
  // Start the BackgroundWorker that fires the heartbeat.
  private void StartHeartBeat()
  {
  }
  ...
  ```

- 3. 在 StartHeartBeat 方法中，添加代码以执行以下操作：
  - a. 实例化 heartBeatTimer BackgroundWorker 对象。
  - b. 配置 heartBeatTimer 对象以支持取消。
  - c. 配置 heartBeatTimer 对象以支持进度通知。
  你的代码应类似于以下代码示例。

  ```
  ...
  private void StartHeartBeat()
  {
      heartBeatTimer = new BackgroundWorker();
      heartBeatTimer.WorkerSupportsCancellation = true;
      heartBeatTimer.WorkerReportsProgress = true;
  }
  ...
  ```

- 4. 使用 Lambda 表达式为 heartBeatTimer DoWork 事件添加处理程序，以定义要执行的操作。Lambda 表达式应接受两个参数（使用名称 o 和 arg）。在 Lambda 表达式体中，添加一个 while 循环，该循环不断迭代并包含代码以执行以下操作：
  - a. 使用静态 Thread.Sleep 方法将当前线程休眠 HeartBeatInterval 属性指示的时间长度。
  - b. 检查 **已处置** 属性的值。如果值为 **真**，则终止循环。
  - c. 调用 heartBeatTimer.ReportProgress 方法，将零作为参数传递。

  注意：使用 += 复合赋值运算符指定该方法将处理 DoWork 事件，定义 Lambda 表达式的签名，然后使用 => 运算符表示 Lambda 表达式体的开始。

  你的代码应类似于以下代码示例。

  ```
  ...
  heartBeatTimer.WorkerReportsProgress = true;
  heartBeatTimer.DoWork += (o, args) =>
  {
      while (true)
      {
          Thread.Sleep(HeartBeatInterval);
          if (disposed)
          {
              break;
          }
          heartBeatTimer.ReportProgress(0);
      }
  };
  ...
  ```

- 5. 使用另一个 Lambda 表达式为 heartBeatTimer ReportProgress 事件添加处理程序，以创建方法体。在 Lambda 表达式体中，添加代码以调用 OnHeartBeat 方法，该方法引发 HeartBeat 事件。

  你的代码应类似于以下代码示例。

  ```
  ...
  heartBeatTimer.ReportProgress(0);
  }
  heartBeatTimer.ProgressChanged += (o, args) =>
  {
      OnHeartBeat();
  };
  ...
  ```

- 6. 在 StartHeartBeat 方法末尾，添加一行代码以异步启动 heartBeatTimer BackgroundWorker 对象。你的代码应类似于以下代码示例。

  ```
  ...
  heartBeatTimer.ProgressChanged += (o, args) =>
  {
      OnHeartBeat();
  };
  heartBeatTimer.RunWorkerAsync();
  ...
  ```

## 任务 7：当 MeasureDataDevice 对象开始运行时调用 StartHeartBeat 方法

- 1. 在任务列表中，找到 TODO - 从 StartCollecting 方法调用 StartHeartBeat() 任务，然后双击此任务。此任务位于 StartCollecting 方法中。

- 2. 移除此注释，并添加一行代码以调用 StartHeartBeat 方法。你的代码应类似于以下代码示例。

  ```
  ...
  loggingFileWriter.WriteLine("Collecting Started");
  }
  StartHeartBeat();
  GetMeasurements();
  ...
  ```

## 任务 8：当 MeasureDataDevice 对象销毁时处置 heartBeatTimer BackgroundWorker 对象

- 1. 在任务列表中，找到 TODO - 处置 heartBeatTimer BackgroundWorker 任务，然后双击此任务。此任务位于 Dispose 方法中。

- 2. 移除注释并添加代码以检查 heartBeatTimer BackgroundWorker 对象是否不为 null。如果 heartBeatTimer 对象不为 null，则调用 BackgroundWorker 对象的 Dispose 方法。

  你的代码应类似于以下代码示例。

  ```
  ...
  if (dataCollector != null)
  {
      dataCollector.Dispose();
  }

  if (heartBeatTimer != null)
  {
      heartBeatTimer.Dispose();
  }
  ...
  ```

你现在已使用 Lambda 表达式更新了 MeasureDataDevice 抽象类以实现事件处理程序。为了使应用程序能够从这些更改中受益，你必须修改扩展 MeasureDataDevice 类的 MeasureMassDevice 类。

## 任务 9：更新 MeasureMassDevice 类的构造函数

- 1. 打开 MeasureMassDevice 类文件：
  - 在解决方案资源管理器中，在 MeasuringDevice 项目中，双击 MeasureMassDevice.cs。

- 2. 在类开头处，修改构造函数签名以接受名为 heartBeatInterval 的其他整数值。

  你的代码应类似于以下代码示例。

  ```
  ...
  public MeasureMassDevice(Units deviceUnits, string logFileName, int heartBeatInterval)
  {
      unitsToUse = DeviceUnits;
      measurementType = DeviceType.MASS;
      LoggingFileName = LogFileName;
  }
  ...
  ```

- 3. 修改构造函数体以将 HeartBeatInterval 成员的值存储在 heartBeatInterval 成员中。你的代码应类似于以下代码示例。

  ```
  ...
  loggingFileName = LogFileName;
  heartBeatIntervalTime = heartBeatInterval;
  }
  ...
  ```

- 4. 在现有构造函数下方，移除 TODO - 添加调用前一个构造函数的链式构造函数注释，并添加接受以下参数的第二个构造函数：
  - a. 名为 deviceUnits 的 Units 实例。
  - b. 名为 logFileName 的 string 实例。
  你的代码应类似于以下代码示例。

  ```
  ...
  public MeasureMassDevice(Units deviceUnits, string logFileName) {
  ...
  ```

- 5. 修改新构造函数以隐式调用现有构造函数。将 1000 作为 heartBeatInterval 参数值传递。你的代码应类似于以下代码示例。

  ```
  ...
  public MeasureMassDevice(Units deviceUnits, string logFileName)
  : this(deviceUnits, logFileName, 1000) { }
  ...
  ```

## 任务 10：在 UI 中处理 HeartBeat 事件

- 1. 在任务列表中，找到 TODO - 在 UI 中使用 Lambda 表达式处理 HeartBeat 事件 任务，然后双击该任务。此任务位于 Monitor 项目中 MainWindow 窗口代码隐藏文件的 startCollecting_Click 方法中。

- 2. 移除注释，并添加 Lambda 表达式以处理 device.HeartBeat 事件。Lambda 表达式应接受两个参数（将其命名为 o 和 args）。在 Lambda 表达式体中，添加代码以



将 heartBeatTimeStamp 标签的文本更新为 "HeartBeat 时间戳: timestamp"，其中 timestamp 是 args.TimeStamp 属性的值。

提示：设置标签的 Content 属性以修改标签显示的文本。

你的代码应类似于以下代码示例。

```
...
device.HeartBeat += (o, args) =>
{
    heartBeatTimeStamp.Content =
        string.Format("HeartBeat Timestamp: {0}", args.TimeStamp);
};
...
```

### 任务 11：测试解决方案

- 1. 生成项目并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

- 2. 启动应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 3. 单击“开始采集”，并验证数值开始像之前一样出现。另请注意，HeartBeat 时间戳值现在每秒更新一次。

- 4. 单击“停止采集”，并验证 RawData 列表框不再更新。请注意，时间戳仍在继续更新，因为当你停止采集时，你的代码不会终止时间戳心跳。

- 5. 单击“释放对象”，并验证时间戳不再更新。

- 6. 关闭应用程序，然后返回到 Visual Studio。

- 7. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 模块 12

### 实验室参考答案：使用集合和构建泛型类型

### 内容：

- Lab A: 使用集合
- Exercise 1: 通过缓存数据优化方法 2
- Lab B: 构建泛型类型
- Exercise 1: 定义泛型接口 8
- Exercise 2: 实现泛型接口 10
- Exercise 3: 为 BinaryTree 项目实现测试 harness 19
- Exercise 4: 实现泛型方法 22

### Lab A: 使用集合

### Exercise 1: 通过缓存数据优化方法

### 任务 1：打开 Collections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。

- 3. 打开 E:\Labfiles\Lab 12\Lab A\Ex1\Starter 文件夹中的 Collections 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab A\Ex1\Starter 文件夹，单击 Collections.sln，然后单击“打开”。

### 任务 2：修改 Gauss 类以实现记忆化模式

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
  - 在解决方案资源管理器中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

  MainWindow 窗口实现了一个简单的测试 harness，以便你测试用于执行高斯消元的方法。这是一个 Windows® Presentation Foundation (WPF) 应用程序，使用户能够输入由四个变量（w、x、y 和 z）组成的四个同时方程的系数。然后它使用高斯消元法来求解这些方程的解。结果在屏幕的下半部分显示。

- 2. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 3. 在任务列表中，找到“TODO - 添加静态 Hashtable”任务，然后双击此任务。

  此任务位于 GaussianElimination 项目的 Gauss 类中。

- 4. 在 Gauss.cs 文件顶部，在 using 语句列表的末尾，添加一条语句以将 System.Collections 命名空间引入作用域。

  你的代码应类似于以下代码示例。

  ```
  ...
  using System.Text;
  using System.Collections;
  namespace GaussianElimination
  ...
  ```

- 5. 删除注释，然后添加代码以定义名为 results 的静态 Hashtable 对象。

  你的代码应类似于以下代码示例。

  ```
  ...
  public static class Gauss
  {
      static Hashtable results;
      //// <summary>
  ...
  }
  ...
  ```

- 6. 在 SolveGaussian 方法的开头，在创建参数深拷贝的语句之前，添加代码以确保 results Hashtable 对象已初始化。如果该对象当前为 null，则创建该对象的新实例。

  你的代码应类似于以下代码示例。

  ```
  ...
  public static double[] SolveGaussian
      (double[] coefficients, double[] rhs)
  {
      if (results == null)
      {
          results = new Hashtable();
      }
  ...
  }
  ...
  ```

- 7. 添加代码以基于方法参数生成哈希键，执行以下任务：

  - a. 定义名为 hashString 的新 StringBuilder 对象。
  - b. 遍历 coefficients 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - c. 遍历 rhs 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - d. 定义名为 hashValue 的新字符串对象，并将其初始化为 hashString.ToString 方法返回的值。

  提示：此过程通过简单连接传递到方法中的值来生成哈希键。你可以使用更高级的哈希算法来生成更好的哈希。System.Security.Cryptography 命名空间包含许多可用于实现哈希的类。

  你的代码应类似于以下代码示例。

  ```
  ...
  public static double[] SolveGaussian
  (double[] coefficients, double[] rhs)
  {
  ...
  StringBuilder hashString = new StringBuilder();
  foreach (double coefficient in coefficients)
  {
  hashString.Append(coefficient);
  }
  foreach (double value in rhs)
  {
  hashString.Append(value);
  }
  string hashValue = hashString.ToString();
  ...
  }
  ...
  ```

- 8. 添加代码以检查 **results** 对象是否已包含具有 **hashValue** 字符串中值的键。如果是，则返回 **Hashtable** 集合类中与 **hashValue** 键对应的存储值。如果 **results** 对象不包含 **hashValue** 键，则该方法应使用方法中的现有逻辑执行计算。

  提示：**Hashtable** 对象作为对象存储和返回值。在使用之前，必须将从 **Hashtable** 对象返回的值强制转换为适当的类型。在此示例中，将返回的值强制转换为 **double** 值数组。

  你的代码应类似于以下代码示例。

  ```
  ...
  public static double[] SolveGaussian
      (double[,] coefficients, double[] rhs)
  {
      ...
      string hashValue = hashString.ToString();

      if (results.Contains(hashValue))
      {
          return (double[])results[hashValue];
      }
      else
      {
          // Make a deep copy of the parameters

          ... rhsCopy;
          return rhsCopy;
      }
  }
  ...
  ```

- 9. 在任务列表中，找到 **TODO - 将计算结果存储在 Hashtable 中** 任务，然后双击此任务。

  此任务位于 **SolveGaussian** 方法的末尾附近。

- 10. 删除注释，然后向方法添加代码以将 rhsCopy 数组存储在 Hashtable 对象中，并将 hashValue 对象指定为键。你的代码应类似于以下代码示例。

  ```
  ...
  public static double[] SolveGaussian
      (double[,] coefficients, double[] rhs)
  {
      ...
      else{
          System.Threading.Thread.Sleep(5000);
          results.Add(hashValue, rhsCopy);
          return rhsCopy;
      }
  }
  ...
  ```

### 任务 3：测试解决方案

- 1. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 3. 在 MainWindow 窗口中，输入以下方程，然后单击“求解”：

  注意：如果下列方程中未为 w、x、y 或 z 指定值，则在相应文本中输入零。

  - 2w + x - y + z = 8
  - -3w - x + 2y + z = -11
  - -2w + x - 2y = -3
  - 3w - x + 2y - 2z = -5

  观察该操作大约需要五秒钟才能完成。

- 4. 验证是否显示以下结果：



- - w = 4
- - x = -17
- - y = -11
- - z = 6

- 5. 将第三个方程修改为与以下方程匹配，然后再次单击“求解”：
  - -2w + x - 2y + 3z = -3

  观察此操作完成大约也需要五秒钟。

- 6. 验证是否显示以下结果：
  - w = -2
  - x = 25
  - y = 7
  - z = -6

- 7. 撤销对第三个方程的更改，使所有方程与步骤 3 中的方程一致，然后单击“求解”。观察此次操作完成所需时间要短得多，因为它使用了之前生成的解。

- 8. 关闭应用程序，然后关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## Lab B：构建泛型类型

### 练习 1：定义泛型接口

### 任务 1：打开 GenericTypes 解决方案

- 1. 以学生身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。
- 3. 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”下拉列表框中，选择“Visual C#”。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：定义泛型 IBinaryTree 接口

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示的是“用户任务”，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO – 定义 IBinaryTree 接口”任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。

- 3. 在 BinaryTree 命名空间中，定义一个名为 IBinaryTree 的新泛型公共接口。该接口应采用名为 TItem 的单一类型参数。指定该类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
```

- 4. 在 IBinaryTree 接口中，定义以下公共方法：
  - a. Add 方法，采用名为 newItem 的 TItem 对象作为参数，不返回值。
  - b. Remove 方法，采用名为 itemToRemove 的 TItem 对象作为参数，不返回值。
  - c. WalkTree 方法，不采用参数，不返回值。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
        void Add(TItem newItem);
        void Remove(TItem itemToRemove);
        void WalkTree();
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 练习 2：实现泛型接口

注意：仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接转到任务 2：创建 Tree 类。

### 任务 1：打开 GenericTypes 解决方案

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：创建 Tree 类

- 1. 在 BinaryTree 项目中，添加一个名为 Tree 的新类：
  - a. 在“解决方案资源管理器”中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
  - b. 在“添加新项 - BinaryTree”对话框中，在“名称”框中键入 Tree，然后单击“添加”。
- 2. 修改 Tree 类定义。此类应为公共泛型类，采用名为 TItem 的单一类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
...
```

- 3. 向 Tree 类添加以下自动属性：
  - a. 名为 NodeData 的 TItem 属性。
  - b. 名为 LeftTree 的泛型 Tree<TItem> 属性。
  - c. 名为 RightTree 的泛型 Tree<TItem> 属性。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem> LeftTree { get; set; }
    public Tree<TItem> RightTree { get; set; }
}
```

- 4. 向 Tree 类添加公共构造函数。构造函数应采用名为 nodeValue 的单一 TItem 参数。构造函数应使用 nodeValue 参数初始化 NodeData 成员，然后将 LeftTree 和 RightTree 成员设置为 null。

你的代码应类似于以下代码示例。

```
public Tree(TItem nodeValue)
{
    this.NodeData = nodeValue;
    this.LeftTree = null;
    this.RightTree = null;
}
```

- 5. 在构造函数之后，定义一个名为 Add 的方法。此方法应采用 TItem 对象作为参数，但不返回值。
  你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    public void Add(TItem newItem)
    {
    }

    ...
}
```

- 6. 在 Add 方法中，添加代码以将 newItem 对象插入到树的适当位置，执行以下任务：
  - a. 将 newItem 对象的值与 NodeData 属性的值进行比较。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - b. 如果 newItem 对象的值小于 NodeData 属性的值，执行以下操作将 newItem 对象插入到左子树中：
    - i. 如果 LeftTree 属性为 null，则对其进行初始化，并将 newItem 对象传递给构造函数。
    - ii. 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - c. 如果 newItem 对象的值大于或等于 NodeData 属性的值，执行以下操作将 newItem 对象插入到右子树中：
    - i. 如果 RightTree 属性为 null，则对其进行初始化，并将 newItem 对象的值传递给构造函数。
    - ii. 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。

你的代码应类似于以下代码示例。

```
public void Add(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;

    // Check if the item should be inserted in the left tree.
    // (currentNodeValue.CompareTo(newItem) > 0)
    {
        // Is the left tree null?
        if (this.LeftTree == null)
        {
            this.LeftTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.LeftTree.Add(newItem);
        }
    }
    else // Insert in the right tree.
    {
        // Is the right tree null?
        if (this.RightTree == null)
        {
            this.RightTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.RightTree.Add(newItem);
        }
    }
}
```

- 7. 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不采用任何参数且不返回值。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public void Add(TItem newItem)
```



{
    ...
}

public void WalkTree()
{
}
}
...

- 8. 在 WalkTree 方法中，添加代码，按顺序访问树中的每个节点并显示每个节点持有的值，方法是执行以下任务：
  - a. 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - b. 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - c. 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。

你的代码应类似于以下代码示例。

```csharp
public void WalkTree()
{
    // Recursive descent of the left tree.
    if (this.LeftTree != null)
    {
        this.LeftTree.WalkTree();
    }

    Console.WriteLine(this.NodeData.ToString());

    // Recursive descent of the right tree.
    if (this.RightTree != null)
    {
        this.RightTree.WalkTree();
    }
}
```

- 9. 在 WalkTree 方法之后，添加 Remove 方法以从树中删除值，如以下代码示例所示。您无需完全了解此方法的工作原理，因此可以手动键入此代码或使用 Mod12Remove 代码片段。

```csharp
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }

    // Check if the item could be in the left tree.
    if (this.NodeData.CompareTo(itemToRemove) > 0
        && this.LeftTree != null)
    {
        // Check the left tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.LeftTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The LeftTree property has no children - set the
            // LeftTree property to null.
            if ((this.LeftTree.LeftTree == null)
                && this.LeftTree.RightTree == null)
            {
                this.LeftTree = null;
            }
            else // Remove LeftTree.
            {
                RemoveNodeWithChildren(this.LeftTree);
            }
        }
        else
        // Keep looking - call the Remove method recursively.
        this.LeftTree.Remove(itemToRemove);
    }

    // Check if the item could be in the right tree?
    if (this.NodeData.CompareTo(itemToRemove) < 0
        && this.RightTree != null)
    {
        // Check the right tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.RightTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The RightTree property has no children - set the
            // RightTree property to null.
            if (this.RightTree.LeftTree == null
                && this.RightTree.RightTree == null)
            {
                this.RightTree = null;
            }
            else // Remove the RightTree.
            {
                RemoveNodeWithChildren(this.RightTree);
            }
        }
        else
        {
            // Keep looking - call the Remove method recursively.
            this.RightTree.Remove(itemToRemove);
        }
    }

    // This will only apply at the root node.
    if (this.NodeData.CompareTo(itemToRemove) == 0)
    {
        // No children - do nothing, a tree must have at least
        // one node.
        if ((this.LeftTree == null && this.RightTree == null))
        {
            return;
        }

        else // The root node has children.
        {
            RemoveNodeWithChildren(this);
        }
    }
}
```

- 若要使用代码片段，请键入 Mod12Remove，然后按两次 TAB 键。

- 10. 在 Remove 方法之后，添加 RemoveNodeWithChildren 方法以从树中删除包含子节点的节点，如以下代码示例所示。此方法由 Remove 方法调用。同样，您无需了解此代码的工作原理，因此可以手动键入此代码或使用 Mod12RemoveNodeWithChildren 代码片段。

```csharp
private void RemoveNodeWithChildren(Tree<TItem> node)
{
    // Check whether the node has children.
    if (node.LeftTree == null && node.RightTree == null)
    {
        throw new ArgumentException("Node has no children");
    }

    // The tree node has only one child - replace the
    // tree node with its child node.
    if (node.LeftTree == null ^ node.RightTree == null)
    {
        if (node.LeftTree == null)
        {
            node.CopyNodeToThis(node.RightTree);
        }
        else
        {
            node.CopyNodeToThis(node.LeftTree);
        }
    }
    else
    {
        // The tree node has two children - replace the tree node's value
        // with its "in order successor" node value and then remove the
        // in order successor node.
        {
            // Find the in order successor - the leftmost descendant of
            // its RightTree node.
            Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);
            // Copy the node value from the in order successor.
            node.NodeData = successor.NodeData;
            // Remove the in order successor node.
            if (node.RightTree.RightTree == null &&
                node.RightTree.LeftTree == null)
            {
                node.RightTree = null; // The successor node had no
                // children.
            }
            else
            {
                node.RightTree.Remove(successor.NodeData);
            }
        }
    }
}
```

- 若要使用代码片段，请键入 Mod12RemoveNodeWithChildren，然后按两次 TAB 键。

- 11. 在 RemoveNodeWithChildren 方法之后，添加 CopyNodeToThis 方法，如以下代码示例所示。RemoveNodeWithChildren 方法调用此方法以将另一个节点的属性值复制到当前节点。您可以手动键入此代码或使用 Mod12CopyNodeToThis 代码片段。

```csharp
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

- 若要使用代码片段，请键入 Mod12CopyNodeToThis，然后按两次 TAB 键。

- 12. 在 CopyNodeToThis 方法之后，添加 GetLeftMostDescendant 方法，如以下代码示例所示。RemoveNodeWithChildren 方法也调用此方法以检索树节点的最左侧后代节点。您可以手动键入此代码或使用 Mod12GetLeftMostDescendant 代码片段。

```csharp
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

- 若要使用代码片段，请键入 Mod12GetLeftMostDescendant，然后按两次 TAB 键。

- 13. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3: 为 BinaryTree 项目实现测试 harness

### 任务 1: 打开 GenericTypes 解决方案

注意：仅在您未能完成练习 2 时执行此任务。如果您已定义 IBinaryTree 接口并成功生成 Tree 类，请直接继续执行任务 3：完成测试 harness。

- 在 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹中打开 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2: 导入 TestHarness 项目

注意：仅在您成功完成练习 2 时执行此任务。

- 1. 将 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹中的 TestHarness 项目导入 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“解决方案资源管理器”中，右键单击“解决方案 'GenericTypes' (1 项目)”，指向“添加”，然后单击“现有项目”。
  - b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹，单击 TestHarness.csproj，然后单击“打开”。

- 2. 在 TestHarness 项目中，更新对 BinaryTree 项目的引用：
  - a. 在“解决方案资源管理器”中，在 TestHarness 项目中，展开“引用”，右键单击 BinaryTree，然后单击“删除”。
  - b. 右键单击“引用”，然后单击“添加引用”。
  - c. 在“添加引用”对话框中，在“项目”选项卡上，单击 BinaryTree，然后单击“确定”。





- 3. 将 TestHarness 项目设置为启动项目：
  - 在“解决方案资源管理器”中，右键单击 TestHarness，然后单击“设置为启动项目”

## Task 3: 完成测试 harness

- 1. 打开 Program.cs 文件：
  - 在“解决方案资源管理器”的 TestHarness 项目中，双击 Program.cs。

- 2. 在 Main 方法中，添加代码以实例化一个名为 tree 的新 IBinaryTree 对象，使用 int 作为类型参数。将值 5 传递给构造函数。此代码创建一个新的整数二叉树，并添加一个包含值 5 的初始节点。
  - 你的代码应类似于以下代码示例。

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
    tree.Add(1);
    tree.Add(4);
    tree.Add(7);
    tree.Add(3);
    tree.Add(4);
}
...
```

- 3. 向 Main 方法添加代码，以按以下顺序将以下值添加到树中：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - 你的代码应类似于以下代码示例。

- 4. 向 Main 方法添加代码，以执行以下操作：
  - a. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - b. 将消息 "Add 15" 打印到控制台，然后将值 15 添加到树中。
  - c. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - d. 将消息 "Remove 5" 打印到控制台，然后从树中移除值 5。
  - e. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - f. 在方法末尾暂停，直到按下 ENTER 键。

  你的代码应类似于以下代码示例。

```
static void Main(string[] args)
{
...
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.WriteLine("Add 15");
tree.Add(15);
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.WriteLine("Remove 5");
tree.Remove(5);
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.ReadLine();
}
...
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## Task 4: 测试 BinaryTree 项目

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”

- 2. 验证控制台窗口中的输出是否类似于以下代码示例。请注意，二叉树中的数据已排序，并以升序显示。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 3. 按 ENTER 键关闭控制台窗口，然后返回到 Visual Studio。

## Exercise 4: 实现泛型方法

### Task 1: 打开 GenericTypes 解决方案

- 在 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹中打开 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

注意：Ex4 文件夹中的 GenericTypes 解决方案在功能上与你在练习 3 中完成的代码相同。但是，它包含一个更新的任务列表和一个新的测试项目，以使你能够完成此练习。

### Task 2: 创建 BuildTree 方法

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 添加 BuildTree 泛型方法”任务，然后双击此任务。此任务位于 Tree 类的末尾。

- 3. 删除“TODO - 添加 BuildTree 泛型方法”注释，然后向 Tree 类添加一个名为 BuildTree 的公共静态泛型方法。该方法的类型参数应称为 TreeItem，并且该方法应返回一个泛型 Tree<TreeItem> 对象。TreeItem 类型参数必须表示实现泛型 IComparable<TreeItem> 接口的类型。该方法应采用两个参数：一个名为 nodeValue 的 TreeItem 对象和一个名为 values 的 TreeItem 对象的 params 数组。你的代码应类似于以下示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
}
```

- 4. 在 BuildTree 方法中，添加代码以使用作为参数传入的数据构造一个新 Tree 对象，方法是执行以下操作：
  - a. 使用 TreeItem 类型参数定义一个名为 tree 的新 Tree 对象，并使用 nodeValue 参数初始化新 Tree 对象。
  - b. 遍历 **values** 数组，并将数组中的每个值添加到 **tree** 对象。
  - c. 在方法末尾返回 **tree** 对象。

你的代码应类似于以下代码示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
    Tree<TreeItem> tree = new Tree<TreeItem>(nodeValue);
    foreach (TreeItem item in values)
    {
        tree.Add(item);
    }
    return tree;
}
```

### Task 3: 修改测试 harness 以使用 BuildTree 方法

- 1. 在任务列表中，找到“TODO - 修改测试 harness 以使用 BuildTree 方法”任务，然后双击此任务。

此任务位于 TestHarness 项目的 Program.cs 类文件的 **Main** 方法中。

- 2. 在 **Main** 方法中，删除实例化 **tree** 对象并向树中添加前五个值的现有代码。将此代码替换为调用 **BuildTree** 方法的语句，以基于整数类型创建一个名为 **tree** 的新 **Tree** 对象，并使用以下整数值：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5

你的代码应类似于以下代码示例。

```
static void Main(string[] args)
{
    IBinaryTree<int> tree =
    Tree<int>.BuildTree<int>(1, new int[]{4, 7, 3, 4, 5});
    Console.WriteLine("Current Tree: ");
    ...
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 5. 验证控制台窗口中的输出是否类似于以下代码示例。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. 按 ENTER 键关闭控制台窗口。

- 7. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## Module 13

## Lab Answer Key: Building and Enumerating Custom Collection Classes

目录：

- 练习 1: 实现 IList<TItem> 接口 2
- 练习 2: 通过编写代码实现枚举器 19
- 练习 3: 通过使用迭代器实现枚举器 32

## Lab 13: 生成和枚举自定义集合类

### Exercise 1: 实现 IList<TItem> 接口

#### Task 1: 打开 CustomCollections 解决方案

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 在 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中打开 CustomCollections 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 13\Ex1\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

#### Task 2: 修改 Tree 类以实现 IList<TItem> 接口

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 实现泛型 IList<TItem> 接口”任务，然后双击此任务。此任务位于 Tree 类中。

- 3. 删除“TODO - 实现泛型 IList<TItem> 接口”注释，然后修改类定义以实现泛型 IList 接口。将 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。你的代码应类似于以下代码示例。





```
public class Tree<TItem> : IList<TItem>,
    IBinaryTree<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

## 任务 3：为 Tree 类添加对索引项的支持

- 4. 添加实现 IList 接口的方法和属性存根：

- • 在类定义中，右键单击 IList，指向“实现接口”，然后单击“实现接口”。

Visual Studio 为接口中定义的每个方法生成方法存根，并将它们添加到类文件的末尾。您将在本练习的后面部分为其中一些方法添加代码以完成它们。

- 1. 在任务列表中，找到“TODO - 添加成员以定义节点位置”任务，然后双击此任务。

- 2. 删除“TODO - 添加成员以定义节点位置”注释，然后添加代码以定义名为 position 的私有整数成员。

您的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where TItem : IComparable<TItem>
{
    ...
    public Tree<TItem> RightTree { get; set; }

    // Add a private integer variable position to define
    // the node's position in the tree.
    private int position;

    ...
}
```

- 3. 在类构造函数中，添加代码以将 position 成员初始化为 -1。

**注意：** position 成员是树中项的索引。当您从树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 position 设置为 -1，您向树指示索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用您稍后将添加的 IndexTree 方法来重新生成索引。

您的代码应类似于以下代码示例。

```
public Tree(TItem nodeValue)
{
    ...
    this.position = -1;
}
```

- 4. 在 Add 方法开头，添加代码以将 position 成员设置为 -1。

您的代码应类似于以下代码示例。

```
public void Add(TItem newItem)
{
    // If we're adding something, the position field will become
    // invalid. Reset position to -1.
    this.position = -1;
    ...
}
```

- 5. 在任务列表中，找到“TODO - 将 position 成员设置为 -1”任务，然后双击此任务。

此任务位于 Remove 方法中。

- 6. 删除“TODO - 将 position 成员设置为 -1”注释，然后添加代码以将 position 成员设置为 -1。

您的代码应类似于以下代码示例。

```
public void Remove(TItem itemToRemove)
{
    ...
    // If we're deleting something, the position field will become
    // invalid. Reset position to -1
    this.position = -1;
    ...
}
```

- 7. 在任务列表中，找到“TODO - 添加方法以启用树索引”任务，然后双击此任务。

此任务位于 Tree 类的末尾，在实用工具方法代码区域中。

- 8. 删除“TODO - 添加方法以启用树索引”注释，然后添加一个名为 IndexTree 的方法。该方法应接受一个名为 index 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 IndexTree 方法，并将结果分配给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。

- b. 使用 index 参数的值更新本地 position 成员。

- c. 递增 index 参数。

- d. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 IndexTree 方法，并将结果分配给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。

- e. 在方法末尾，返回 index 参数的值。

您的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where TItem : IComparable<TItem>
{
...
#region Utility methods
private int IndexTree(int index)
{
    if (this.LeftTree != null)
    {
        index = this.LeftTree.IndexTree(index);
        this.position = index;
    }
    index++;
    if (this.RightTree != null)
    {
        index = this.RightTree.IndexTree(index);
    }
    return index;
}
#endregion
}
```

- 9. 在 IndexTree 方法之后，添加一个名为 GetItemAtIndex 的私有方法。该方法应接受一个名为 index 的整数参数，并返回一个 Tree<TItem> 对象。向该方法添加代码以执行以下操作：

- a. 如果 position 成员的值为 -1，则调用本地 IndexTree 方法。将 0 作为参数传递给 IndexTree 方法。

- b. 如果 position 成员的值大于 index 变量的值，则调用 LeftTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。

- c. 如果 position 成员的值小于 index 变量的值，则调用 RightTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。

- d. 在方法末尾，返回对当前对象的引用。

您的代码应类似于以下代码示例。

```
private Tree<TItem> GetItemAtIndex(int index)
{
    // Add the index values if they're not already there
    // (this.position == -1)
    if (this.position == -1)
    {
        this.IndexTree(0);
    }

    if (this.position > index)
    {
        return this.LeftTree.GetItemAtIndex(index);
    }

    if (this.position < index)
    {
        return this.RightTree.GetItemAtIndex(index);
    }
    return this;
}
```

- 10. 在 GetItemAtIndex 方法之后，添加一个名为 GetCount 的私有方法。该方法应接受一个名为 accumulator 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。

- b. 递增 accumulator 变量中的值。

- c. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。

- d. 在方法末尾，返回 accumulator 变量的值。

您的代码应类似于以下代码示例。

```
private int GetCount(int accumulator)
{
    if (this.LeftTree != null)
    {
        accumulator = LeftTree.GetCount(accumulator);
    }
    accumulator++;
    if (this.RightTree != null)
    {
        accumulator = RightTree.GetCount(accumulator);
    }
    return accumulator;
}
```

## 任务 4：实现 IList<T> 接口方法和属性

- 1. 找到 IndexOf 方法。该方法接受一个名为 item 的 TItem 对象，并返回一个整数值。

该方法应遍历树并返回一个指示 TItem 对象在树中索引的值。该方法当前引发 NotImplementedException 异常。

- 2. 使用执行以下操作的代码替换 IndexOf 方法中的代码：

- a. 如果 item 参数为 null，则返回值 -1。

- b. 如果 position 成员的值为 -1，则调用 IndexTree 方法，并将值 0 作为参数传递给 IndexTree 方法。

- c. 将 item 参数的值与本地 NodeData 属性值进行比较：

- i. 如果 item 参数的值小于 NodeData 属性中的值，并且 LeftTree 参数为 null，则返回 -1。否则，返回对 LeftTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

- ii. 如果 item 参数的值大于 NodeData 属性中的值，并且 RightTree 参数为 null，则返回 -1。否则，返回对 RightTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

提示：使用 CompareTo 方法比较 item 参数中的值和 NodeData 属性中的值。

- d. 在方法末尾，返回本地 position 成员的值。您的代码应类似于以下示例。

```
public int IndexOf(TItem item)
{
    if (item == null) return -1;

    // Add the index values if they're not already there
    // (this.position == -1)
    this.IndexTree(0);

    // Find the item - searching the tree for a matching Node.
    if (item.CompareTo(this.NodeData) < 0)
    {
        if (this.LeftTree == null)
        {
            return -1;
        }
        return this.LeftTree.IndexOf(item);
    }
    if (item.CompareTo(this.NodeData) > 0)
    {
        if (this.RightTree == null)
        {
            return -1;
        }
        return this.RightTree.IndexOf(item);
    }
    return this.position;
}
```

- 3. 找到 this 索引器。

this 索引器应返回 index 参数指定的索引处的 TItem 对象。当前，get 和 set 访问器均引发 NotImplementedException 异常。





- 4. 将 get 访问器中的代码替换为执行以下操作的代码：
  - a. 如果 index 参数的值小于零，或大于 Count 属性的值，则引发带有以下参数的 ArgumentOutOfRangeException 异常：
    - i. 字符串值 "index"。
    - ii. index 参数的值。
    - iii. 字符串值 "Indexer out of range"。
  - b. 在 get 访问器的末尾，调用 GetItemAtIndex 方法。将 index 变量的值传递给 GetItemAtIndex 方法。返回通过调用 GetItemAtIndex 方法检索到的项的 NodeData 属性的值。

你的代码应类似于以下代码示例。

```
public TItem this[int index]
{
    get
    {
        if (index < 0 || index >= Count)
        {
            throw new ArgumentOutOfRangeException
                ("index", index, "Indexer out of range");
        }

        return GetItemAtIndex(index).NodeData;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

- 5. 找到 Clear 方法。该方法不接受任何参数，也不返回值。

此方法应清除树的内容并将其返回到默认状态。当前，该方法引发 NotImplementedException 异常。

- 6. 将 Clear 方法中的代码替换为执行以下操作的代码：
  - a. 将 LeftTree 属性设置为 null。
  - b. 将 RightTree 属性设置为 null。
  - c. 将 NodeData 属性设置为 TItem 对象的默认值。

你的代码应类似于以下代码示例：

```
public void Clear()
{
    LeftTree = null;
    RightTree = null;
    NodeData = default(TItem);
}
```

- 7. 找到 Contains 方法。该方法接受 TItem 参数 item，并返回布尔值。

此方法应遍历树并返回一个布尔值，该值指示与 item 参数的值匹配的节点是否存在于树中。当前，该方法引发 NotImplementedException 异常。

- 8. 将 Contains 方法中的代码替换为执行以下操作的代码：
  - a. 如果 NodeData 属性的值与 item 参数的值相同，则返回 true。
  - b. 如果 NodeData 属性的值大于 item 参数的值，且 LeftTree 属性不为 null，则返回对 LeftTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。
  - c. 如果 NodeData 属性的值小于 item 参数的值，且 RightTree 属性不为 null，则返回对 RightTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。
  - d. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
public bool Contains(TItem item)
{
    if (NodeData.CompareTo(item) == 0)
    {
        return true;
    }

    if (NodeData.CompareTo(item) > 0)
    {
        if (this.LeftTree != null)
            return this.LeftTree.Contains(item);
    }
    else
    {
        if (this.RightTree != null)
            return this.RightTree.Contains(item);
    }
    return false;
}
```

- 9. 找到 Count 属性。

此属性是只读的，并应返回一个表示树中项总数的整数。当前，get 访问器引发 NotImplementedException 异常。

- 10. 将 get 访问器中的代码替换为调用 GetCount 方法的代码，向方法调用传递 0。返回 GetCount 方法计算的值。

你的代码应类似于以下代码示例。

```
public int Count
{
    get
    {
        return this.GetCount(0);
    }
}
```

- 11. 找到 IsReadOnly 属性。

此属性应返回一个布尔值，该值指示树是否为只读。

- 12. 将 get 访问器中的代码替换为返回布尔值 false 的语句。

你的代码应类似于以下代码示例。

```
public bool IsReadOnly
{
    get
    {
        return false;
    }
}
```

- 13. 找到 ICollection<TItem>.Remove 方法。该方法接受名为 item 的 TItem 参数，并返回布尔值。

此方法应检查与 item 参数的值匹配的节点是否存在于树中，如果存在，则从树中删除该项。如果移除了某项，则该方法应返回 true；否则，该方法应返回 false。

> **注意：** 此 Remove 方法的版本使用接口名称进行完全限定。这是为了将其与 Tree 类中其他位置定义的本地 Remove 方法区分开来。

- 14. 在 ICollection<TItem>.Remove 方法中，用执行以下操作的语句替换现有代码：
  - a. 如果树包含与 item 参数中的值匹配的节点，则调用本地 Remove 方法，然后返回 true。
  - b. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
bool ICollection<TItem>.Remove(TItem item)
{
    if (this.Contains(item) == true)
    {
        this.Remove(item);
        return true;
    }
    return false;
}
```

- 15. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。

## Task 5: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件并检查 Main 方法。
  - • 在解决方案资源管理器中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

BinaryTreeTestHarness 项目包含你将用于测试已完成 BinaryTree 类的代码。你将在后续练习中继续扩展 BinaryTree 类，因此 BinaryTree 类当前尚未完成。出于此原因，此练习不使用测试工具中的一些方法。

Main 方法包含对你即将检查的每个测试方法的方法调用：

- 2. 检查 TestIntegerTree 方法。

TestIntegerTree 方法测试 BinaryTree 类的 Remove 和 Contains 方法以及索引器功能。首先，该方法调用 CreateATreeOfIntegers 方法来生成包含 10 个值的示例树。然后，该方法调用 WalkTree 方法，该方法按数值顺序将每个节点值打印到控制台。

> **注意：** CreateATreeOfIntegers 方法创建一个包含值 10、5、11、5、–12、15、0、14、–8 和 10 的 Tree 对象，这些值按方法添加它们的顺序排列。

然后，该方法调用 Count 方法并将结果打印到控制台。该方法将树转换为 ICollection 对象，然后调用 Remove 方法从树中移除值 11。该方法再次将 Count 方法的结果打印到控制台，以证明已移除某项。

> **注意：** BinaryTree 类包含两个 Remove 方法，在这种情况下，测试方法应调用接口定义的 ICollection.Remove 方法。为了使测试方法能够执行此操作，它必须将 Tree 对象转换为 ICollection 对象。

然后，该方法通过使用值 11（刚刚移除）和 –12（已知存在于列表中）调用 Contains 方法来测试 Contains 方法。

最后，该方法通过先检索树中值 5 的索引并将索引打印到控制台，然后使用相同的索引从树中的该位置检索值 5 来测试树索引器。

- 3. 检查 TestDeleteRootNodeInteger 方法。

TestDeleteRootNodeInteger 方法测试 Remove 方法在尝试移除树根节点时的功能。当从树中移除根节点值时，下一个可用节点应被复制到其位置，以使树能够继续正常工作。

在此测试中，根节点的值为 10。存在第二个值为 10 的节点，因此必须调用 Remove 方法两次来移除这两个值。

该方法首先调用 CreateTreeOfIntegers 方法来生成示例树，然后通过调用 WalkTree 方法将树打印到控制台。然后，该方法将 Tree 对象转换为 ICollection 对象，并调用 Remove 方法两次来移除两个值为 10 的节点。最后，该方法再次调用 WalkTree 方法以验证树仍能正确运行。

- 4. 检查 TestStringTree 方法。

此方法使用与 TestIntegerTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能。此方法使用包含字符串值“k203”、“p624”、“p936”、“h624”、“a279”、“z837”、“e762”、“r483”、“d776”和“k203”的 BinaryTree 对象。在此测试中，Remove 方法使用“p936”字符串值进行测试，索引器使用“h624”字符串值进行测试。

- 5. 检查 TestDeleteRootNodeString 方法。

此方法使用与 TestDeleteRootNodeInteger 方法类似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，“k203”字符串值被移除两次以测试根节点移除。

- 6. 检查 TestResultTree 方法。

此方法使用与 TestIntegerTree 和 TestStringTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 对象。

> **注意：** TestResult 类实现 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值进行索引。

在此示例中，Remove 方法使用具有 Deflection 值 226 的 TestResult 对象进行测试。索引器使用具有 Deflection 值 114 的 TestResult 对象进行测试。





- 7. 检查 TestDeleteRootNodeTestResult 方法。
  该方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法类似的逻辑来测试 Remove 方法功能，使用与 TestTestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被删除两次以测试根节点删除。

- 8. 运行 BinaryTreeTestHarness 应用程序：
  - 在“调试”菜单上，单击“不启动调试”。

- 9. 验证控制台窗口中的输出与以下代码示例类似。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

- 请注意：
  - a. 控制台显示 TestIntegerTree 方法的输出。
  - b. 树由 WalkTree 方法按数值顺序显示。
  - c. 最初，列表包含 10 个项目，然后在调用 Remove 方法后，树包含九个项目。
  - d. Remove 方法删除值 11，因此 Contains 方法的结果为 false。还请注意，Contains 方法验证值 -12 的存在。
  - e. IndexOf 方法报告值 5 在列表中的位置为 3。通过检索位置 3 的值来确认，该值显示为 5。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例类似。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
11
14
15

Remove 10 twice

After
-12
-8
0
5
5
11
14
15
```

请注意，树在第一个列表中显示两个值为 10 的实例。然后，在删除这些值后，列表不再包含它们。还请注意，在删除根节点值后，树保留剩余值并继续按预期工作。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove: ("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此测试与您在步骤 9 中执行的测试相同，但使用字符串数据执行。列表中的项目按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 200, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项目按 Deflection 属性的值以数值顺序显示。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

删除 def190 两次

```
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试 harness，以使您能够完成此练习。

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 13\Ex2\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

### 任务 2：创建 TreeEnumerator 类

在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应采用类型参数 TItem，其中 TItem 类型实现 IComparable 接口。

- a. 在解决方案资源管理器中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
- b. 在“添加新项 - BinaryTree”对话框中，在名称框中键入 TreeEnumerator，然后单击“添加”。
- c. 在 TreeEnumerator.cs 文件中，修改 TreeEnumerator 类定义以使类为泛型，基于名为 TItem 的类型参数。指定该类实现 IEnumerator<TItem> 泛型接口，且 TItem 类型参数实现 IComparable<TItem> 泛型接口。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    where TItem : IComparable<TItem>
}
```

### 任务 3：添加类级变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：

  - a. 名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。
  - b. 名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。
  - c. 名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

此成员持有枚举器将要迭代的项目的内部队列。您将使用 Tree 对象中的项目填充此队列。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
    where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumData = null;
}
```

- 2. 添加一个构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。
  您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
    where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

### 任务 4：添加用于填充队列的方法

- 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向该方法添加代码以执行以下操作：

  - a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.LeftTree 属性作为参数传递给该方法。
  - b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列。
  - c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

此代码遍历树，并按顺序将找到的每个项目填充到队列中。





您的代码应类似于以下代码示例。

```
private void Populate(Queue<TItem> enumQueue, Tree<TItem> tree)
{
    if (tree.LeftTree != null)
    {
        Populate(enumQueue, tree.LeftTree);
    }

    enumQueue.Enqueue(tree.NodeData);

    if (tree.RightTree != null)
    {
        Populate(enumQueue, tree.RightTree);
    }
}
```

## Task 5: 实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 IEnumerator，指向“实现接口”，然后单击“显式实现接口”。

Visual Studio 将为 IEnumerator<T>、IEnumerator 和 IDisposable 接口公开的方法和属性生成存根。

- 2. 找到 Current 属性。

此属性应返回从队列中移除的最后一个 TItem 对象。

- 3. 在 Current 属性的 get 访问器中，使用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 成员为 null，则引发消息为 "Use MoveNext before calling Current" 的新 InvalidOperationException 异常。

  - b. 返回 currentItem 成员的值。

您的代码应类似于以下代码示例。

```
TItem IEnumerator<TItem>.Current
{
    get
    {
        if (this.enumData == null)
        {
            throw new InvalidOperationException("Use MoveNext before calling Current");
        }
        return this.currentItem;
    }
}
```

- 4. 找到 MoveNext 方法。该方法不接受参数，并返回布尔值。

MoveNext 方法应确保初始化内部队列，从内部队列中检索下一项，然后将其存储在 currentItem 属性中。如果操作成功，则该方法返回 true，否则返回 false。

- 5. 在 MoveNext 方法中，使用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 对象为 null，则创建一个新的队列对象，然后调用 Populate 方法，将新的队列对象和 currentData 成员作为参数传递给方法调用。

  - b. 如果 enumData 对象包含任何值，则检索队列中的第一项，将其存储在 currentItem 成员中，然后返回布尔值 true。

  - c. 在方法末尾，返回布尔值 false。

您的代码应类似于以下代码示例。

```
bool System.Collections.IEnumerator.MoveNext()
{
    if (this.enumData == null)
    {
        this.enumData = new Queue<T>();
        Populate(this.enumData, this.currentData);
    }

    if (this.enumData.Count > 0)
    {
        this.currentItem = this.enumData.Dequeue();
        return true;
    }
    return false;
}
```

- 6. 找到 Reset 方法。该方法不接受参数，且不返回值。

此方法应将枚举器重置为其初始状态。为此，请使用 Tree 对象中的数据重新填充内部队列。

- 7. 在 Reset 方法中，使用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

您的代码应类似于以下代码示例。

```
void System.Collections.IEnumerator.Reset()
{
    Populate(this.enumData, this.currentData);
}
```

- 8. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 6: 实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数且不返回值。

该方法应释放类，放弃任何如果不显式释放可能无法被回收的资源，例如文件流和数据库连接。

> **注意：** Queue 对象不实现 IDisposable 接口，因此您将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，使用清除 enumQueue 队列对象的代码替换现有代码。

> **提示：** 使用 Queue 类的 Clear 方法来清空 Queue 对象。

您的代码应类似于以下代码示例。

```
void IDisposable.Dispose()
{
    this.enumData.Clear();
}
```

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 7: 修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

此任务位于 Tree 类中。

  - a. 如果任务列表尚未可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，则在下拉列表框中单击“注释”。
  - c. 双击“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务。

- 2. 删除注释。在 GetEnumerator 方法中，使用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 TItem 类型指定为类型参数，并将 current 作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

您的代码应类似于以下代码示例。

```
public IEnumerator<TItem> GetEnumerator()
{
    return new TreeEnumerator<TItem>(this);
}
```

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 8: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

BinaryTreeTestHarness 项目的此版本包含与练习 1 中相同的代码并执行相同的测试。但是，它已更新以测试您刚刚添加的枚举器功能：

  - 在“解决方案资源管理器”中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

- 2. 检查 TestIteratorsIntegers 方法。

此方法使用与练习 1 中相同的迭代器树来测试您刚刚实现的迭代器功能。该方法通过调用 CreateTreeOfIntegers 方法构建树，然后使用 foreach 语句遍历列表并将每个值打印到控制台。然后，该方法尝试按逆序遍历树，并将每个项打印到控制台。

**注意：** 您将在下一个练习中添加启用树逆向迭代的功能。预计尝试逆转树时会引发 NotImplementedException 异常。TestIteratorsIntegers 方法将在发生此情况时捕获该异常，并向控制台打印一条消息。

- 3. 检查 TestIteratorsStrings 方法。

此方法使用与 TestIteratorsIntegers 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能，但它使用与您在练习 1 中使用的相同的基于字符串的树。该方法使用 CreateTreeOfStrings 方法构建树，遍历树，然后将所有项打印到控制台。此方法还尝试按逆序显示树中的数据，并将遇到 NotImplementedException 异常（您将在下一个练习中实现此功能）。

- 4. 检查 TestIteratorsTestResults 方法。

此方法使用与 TestIteratorsIntegers 和 TestIteratorsStrings 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能。它通过调用 CreateTreeOfTestResults 方法（如练习 1 中所示）使用基于 TestResult 的树。

- 5. 运行 BinaryTreeTestHarness 应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 6. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
8
0
5
5
10
10
11
14
14
15

Count: 10
Remove(11)

Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3

tree[3]: 5
```

- 7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()

Before
-12
-8
0
5
5
10
10
10
11
14
15

Remove 10 twice

After
-12
-8
0
5
5
```





```
11
14
15
```

此输出与练习 1 中 **TestDeleteRootNodeInteger** 方法的输出匹配，并再次确认现有功能按预期工作。

- 8. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，列表中的项目按数值顺序显示，并且请注意 **Reverse** 方法显示一条消息，指示 **Reverse** 功能尚未实现。

- 9. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
```

```
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 中 **TestStringTree** 方法的输出匹配。

- 10. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

此输出与练习 1 中 **TestDeleteRootNodeString** 方法的输出匹配。

- 11. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z057

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步中执行的测试相同。它使用字符串数据来验证迭代器功能，并且所有项目均按字母顺序显示。

- 12. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Count: 10

Remove(def266)

Count: 9

Contains(def266): False
```

```
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中 **TestResultTree** 方法的输出匹配。

- 13. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 119, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中 **TestDeleteRootNodeTestResults** 方法的输出匹配。

- 14. 按 Enter，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

```
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步和第 11 步中执行的测试相同。它使用 TestResult 对象数据来验证迭代器功能，并且所有项目均根据 Deflection 属性的值按数值顺序显示。

- 15. 按两次 Enter 以返回到 Visual Studio。

## 练习 3：使用迭代器实现枚举器

## 任务 1：打开 CustomCollections 解决方案

- • 在 E:\Labfiles\Lab 13\Ex3\Starter 文件夹中打开 CustomCollections 解决方案：

注意：Ex3 文件夹中的 CustomCollections 解决方案在功能上与您在练习 2 中完成的代码相同。但是，它包含一个更新的任务列表和一个更新的测试 harness，以使您能够完成此练习。

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 13\Ex3\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

## 任务 2：添加按逆序迭代数据的枚举器

- 1. 查看任务列表：

- a. 如果任务列表尚未显示，在“视图”菜单上，单击“任务列表”。

- b. 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 添加按逆序返回列表的方法”任务，然后双击此任务。
此任务位于 Tree 类的末尾。

- 3. 删除任务注释，然后添加一个名为 Reverse 的新公共方法。该方法不应接受任何参数，并应返回基于 TItem 类型参数的 IEnumerable 集合。
您的代码应类似于以下代码示例。

```csharp
public IEnumerable<TItem> Reverse()
{
}
```

- 4. 向方法中添加代码以执行以下操作：

- a. 如果 RightTree 属性不为 null，则通过调用 RightTree 属性的 Reverse 方法来迭代返回的项目，然后 yield 找到的每个项目。

> 提示：yield 语句用于在迭代器块中向枚举器对象返回值，或指示迭代结束。

- b. Yield 当前项目的 NodeData 属性中的值。

- c. 如果 LeftTree 属性不为 null，则通过调用 LeftTree 属性的 Reverse 方法来迭代返回的项目，然后 yield 找到的每个项目。

您的代码应类似于以下代码示例。

```csharp
public IEnumerable<TItem> Reverse()
{
    if (this.RightTree != null)
    {
        foreach (TItem item in this.RightTree.Reverse())
        {
            yield return item;
        }
    }
    yield return this.NodeData;
}
```



```
if (this.LeftTree != null)
{
    foreach (TItem item in this.LeftTree.Reverse())
    {
        yield return item;
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

## 任务 3：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

此版本的 BinaryTreeTestHarness 项目包含与练习 2 中相同的代码，并执行相同的测试。现在您已在二叉树对象中实现了 Reverse 方法，测试应用程序不应在 TestIteratorsIntegers、TestIteratorsStrings 和 TestIteratorsTestResults 方法中遇到 NotImplementedException 异常。

- 2. 运行 BinaryTreeTestHarness 应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 3. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
```

```
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 和 2 中 TestIntegerTree 方法的输出匹配，并确认通过添加反向迭代器功能，您并未影响现有功能。

- 4. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 和 2 中 TestDeleteRootNodeInteger 方法的输出匹配，并再次确认现有功能按预期工作。

- 5. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
5
0
-8
-12
```

此输出与练习 2 中的 TestIteratorsIntegers 方法类似，但现在已实现 Reverse 方法，因此树也按降序数值显示。

- 6. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
```

```
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 和 2 中 TestStringTree 方法的输出匹配。

- 7. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
```

```
h624
p936
r483
z837
```

此输出与练习 1 和 2 中 TestDeleteRootNodeString 方法的输出匹配。

- 8. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
h624
k203
k203
k203
p936
r483
z837

In descending order
z837
r483
p936
k203
k203
k203
h624
h624
e762
d776
a279
```

此测试用于验证迭代器功能的字符串数据，所有项目均按字母顺序显示，然后按逆字母顺序显示。

- 9. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
```

```
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 126, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 366, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中 TestTestResultTree 方法的输出匹配。

- 10. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 126, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 366, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
```

```
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中 TestDeleteRootNodeTestResults 方法的输出匹配。

- 11. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

此测试使用 TestResult 对象数据来验证迭代器功能。因此，所有项目均按 Deflection 属性的值以数值顺序显示，然后列表被反转以按 Deflection 属性的值以降序数值顺序显示数据。

- 12. 按两次 Enter 键以返回到 Visual Studio。





## 模块 14

## 实验答案：使用 LINQ 查询数据

内容：

- 练习 1：使用 LINQ 查询运算符
- 练习 2：构建动态 LINQ 查询

## 实验 14：使用 LINQ 查询数据

### 练习 1：使用 LINQ 查询运算符

#### 任务 1：打开启动解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - * 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。
- 3. 从 E:\Labfiles\Lab 14\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”列表中，单击“Visual C#”。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移动到 E:\Labfiles\Lab 14\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 14\Ex1\Starter 文件夹中的 StressDataAnalyzer 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 14\Ex1\Starter 文件夹，单击 StressDataAnalyzer.sln，然后单击“打开”。
- 5. 检查 StressDataAnalyzer 应用程序的用户界面 (UI)。请注意应用程序的以下功能：
  - * 压力测试数据由压力测试设备生成。数据存储在二进制数据文件中，此应用程序在启动运行时从该文件读取数据。应用程序使用 Tree 对象将数据保存在内存中。
  - * UI 包含两个主要区域。上部区域使用户能够指定匹配压力数据的条件。下部区域显示数据。
  - * 压力测试数据条件如下：
    - i. 执行测试的日期。
    - ii. 执行测试时的温度。
    - iii. 测试期间施加的应力。
    - iv. 施加应力后产生的挠度。

  每个条件都使用滑块控件指定为一个范围。

  - * 在选择要匹配的条件后，用户单击 **“显示”** 以生成语言集成查询 (LINQ) 查询，该查询从内存中的 Tree 对象获取匹配数据并显示结果。
  - a. 在“解决方案资源管理器”中，展开 StressDataAnalyzer 项目。
  - b. 双击 DataAnalyzer.xml 文件。

#### 任务 2：声明变量以指定压力数据文件名和 Tree 对象

- 1. 查看任务列表：
  - a. 如果任务列表不可见，请在“视图”菜单上单击 **“任务列表”**。
  - b. 如果任务列表显示 **“用户任务”**，请在下拉列表框中单击 **“注释”**。

- 2. 在任务列表中，找到 **“TODO - 声明文件名和树变量”** 任务，然后双击此任务。此任务位于 DataAnalyzer.xaml.cs 类中。

- 3. 删除 **“TODO - 声明文件名和树变量”** 注释，然后添加代码以声明以下变量：
  - a. 一个名为 **stressDataFilename** 的私有常量 **string** 对象。使用字符串 "E:\\LabFiles\\Lab 14\\StressData.dat" 初始化该对象。这是保存压力数据的数据文件的名称。
  - b. 一个基于 **TestResult** 类型的名为 **stressData** 的私有 **Tree** 对象。此 **Tree** 对象将保存从压力数据文件读取的数据。将此对象初始化为 null。

**TestResult** 类型是一个结构体，包含以下四个字段，对应每个压力测试记录的数据：

- **TestDate**。这是一个 **DateTime** 字段，包含执行压力测试的日期。
- Temperature。这是一个 short 字段，包含执行测试时的温度（以开尔文为单位）。
- AppliedStress。这是另一个 short 字段，指定测试期间施加的应力（以千牛顿 kN 为单位）。
- Deflection。这是另一个 short 字段，指定施加应力时梁的挠度（以毫米 mm 为单位）。

TestResult 类型实现了 IComparable 接口。测试数据的比较基于 Deflection 字段的值。

您的代码应类似于以下代码示例。

```
public partial class DataAnalyzer : Window
{
    // Declare a string variable to hold the name of the file
    // that contains the stress test data.
    private const string stressDataFilename =
        @"E:\LabFiles\Lab 14\StressData.dat";

    // Declare a Tree variable to hold the loaded data.
    private Tree<TestResult> stressData = null;

    public DataAnalyzer()
    {
        ...
    }
}
```

#### 任务 3：添加方法以读取测试数据

- 1. 在任务列表中，找到 TODO - 添加方法以读取 StressData 文件的内容 任务，然后双击此任务。
- 2. 删除 TODO - 添加方法以读取 StressData 文件的内容 注释，然后添加以下代码示例中的方法，该方法名为 ReadTestData。此方法从文件读取压力数据并填充 Tree 对象。您无需完全了解此方法的工作原理，因此可以手动键入此代码，也可以使用 Mod14ReadTestData 代码片段。

```
private void ReadTestData()
{
    // Open a stream over the file that holds the test data.
    using (FileStream readStream =
        File.Open(stressDataFilename, FileMode.Open))
    {
        // The data is serialized as TestResult instances.
        // Use a BinaryFormatter object to read the stream and
        // deserialize the data.
        BinaryFormatter Formatter = new BinaryFormatter();
        TestResult initialNode =
        (TestResult)Formatter.Deserialize(readStream);
        // Create the binary tree and use the first item retrieved
        // as the root node. (Note: The tree will likely be
        // unbalanced, because it is probable that most nodes will
        // have a value that is greater than or equal to the value in
        // this root node - this is because of the way in which the
        // test results are generated and the fact that the TestResult
        // class uses the deflection as the discriminator when it
        // compares instances.)
        stressData = new Tree<TestResult>(initialNode);
        // Read the TestResult instances from the rest of the file
        // and add them into the binary tree.
        while (readStream.Position < readStream.Length)
        {
            TestResult data =
            (TestResult)Formatter.Deserialize(readStream);
            stressData.Insert(data);
        }
    }
}
```

- * 若要使用代码片段，请键入 Mod14ReadTestData，然后按两次 TAB 键。

#### 任务 4：使用 BackgroundWorker 对象读取测试数据

- 1. 在 Window_Loaded 方法中，添加代码以执行以下任务：
  - a. 创建名为 workerThread 的 BackgroundWorker 对象。
  - b. 配置 workerThread 对象；该对象不应报告进度或支持取消。

您的代码应类似于以下代码示例。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Read the test data and populate the binary tree.
    // Use a BackgroundWorker object to avoid tying up the UI.
    BackgroundWorker workerThread = new BackgroundWorker();
    workerThread.WorkerReportsProgress = false;
    workerThread.WorkerSupportsCancellation = false;
}
```

- 2. 在 Window_Loaded 方法中，为 workerThread.DoWork 事件添加事件处理程序。引发事件时，事件处理程序应调用 ReadTestData 方法。您的代码应类似于以下代码示例。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.DoWork += (o, args) =>
    {
        this.ReadTestData();
    };
}
```

- 3. 为 workerThread.RunWorkerComplete 事件添加事件处理程序。引发事件时，事件处理程序应执行以下任务：
  - a. 启用 displayResults 按钮。
  - b. 在 Windows Presentation Foundation (WPF) 窗口底部的状态栏中的 statusMessage StatusBarItem 中显示消息“Ready”。

提示：设置状态栏项的 Content 属性以在该项中显示消息。

您的代码应类似于以下代码示例。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.RunWorkerCompleted += (o, args) =>
    {
```



this.displayResults.IsEnabled = true;
this.statusMessage.Content = "Ready";
} };

- 4. 在 Window_Loaded 方法末尾，添加代码以执行以下任务：
- a. 启动 workerThread BackgroundWorker 对象以异步方式运行。
- b. 在 WPF 窗口底部状态栏的 statusMessage 项中显示消息“Reading Test Data...”。

您的代码应类似于以下代码示例。

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.RunWorkerAsync();
    this.statusMessage.Content = "Reading test data ...";
}
```

## 任务 5：定义 LINQ 查询

- 1. 在任务列表中，找到“TODO - 定义 LINQ 查询”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

- 2. 使用定义名为 query 的 `IEnumerable<TestResult>` 对象的代码替换方法中的现有代码。使用 LINQ 查询初始化 query 变量，该查询检索 stressData 树中满足以下条件的所有 `TestResult` 对象。查询应返回由 TestDate 属性返回的对象。查询应使用以下条件评估每个对象：
  - a. TestDate 属性的值大于或等于 dateStart 参数值。
  - b. TestDate 属性的值小于或等于 dateEnd 参数值。
  - c. Temperature 属性的值大于或等于 temperatureStart 参数值。
  - d. Temperature 属性的值小于或等于 temperatureEnd 参数值。
  - e. **应用应力** 属性的值大于或等于 *应用应力起始值* 参数值。
  - f. **应用应力** 属性的值小于或等于 *应用应力结束值* 参数值。
  - g. **挠度** 属性的值大于或等于 *挠度起始值* 参数值。
  - h. **挠度** 属性的值小于或等于 *挠度结束值* 参数值。

您的代码应类似于以下代码示例。

```csharp
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
    IEnumerable<TestResult> query =
    from result in stressData
    where result.TestDate >= dateStart &&
    result.TestDate <= dateEnd &&
    result.Temperature >= temperatureStart &&
    result.Temperature <= temperatureEnd &&
    result.AppliedStress >= appliedStressStart &&
    result.AppliedStress <= appliedStressEnd &&
    result.Deflection >= deflectionStart &&
    result.Deflection <= deflectionEnd
    orderby result.TestDate
    select result;
}
```

- 3. 在方法末尾，返回 query 对象。

您的代码应类似于以下代码示例。

```csharp
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
    ...
    select result;
    return query;
}
```

- 4. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 6：执行查询

- 1. 在任务列表中，找到“TODO - 执行 LINQ 查询”任务，然后双击该任务。此任务位于 FormatResults 方法中。该方法将 TestResult 对象的可枚举集合作为参数，并生成包含格式化的 TestResult 对象列表的字符串。该参数是 CreateQuery 方法返回的项。遍历此列表将运行 LINQ 查询。

- 2. 删除“TODO - 执行 LINQ 查询”注释，然后向 FormatResults 方法添加代码以执行以下任务：

  - • 对于查询返回的每个项，将每个项的详细信息格式化并追加到 builder StringBuilder 对象。每个项应采用双制表符分隔格式显示以下属性：
    - i. TestDate
    - ii. Temperature
    - iii. AppliedStress
    - iv. Deflection

您的代码应类似于以下代码示例。

```csharp
private string FormatResults(IEnumerable<TestResult> query)
{
    ...
    builder.Append(
        "TestDate\tTemperature\tApplied Stress\tDeflection\n");
    // Iterate through the results and format each item found.
    foreach (var item in query)
    {
        builder.Append(String.Format("{0:d}\t{1:f1}\t{2:f2}\t{3:f3}\n",
            item.TestDate,
            item.Temperature,
            item.AppliedStress,
            item.Deflection));
    }
    // Return the string that is constructed by using the
    // StringBuilder object.
    return builder.ToString();
}
```

- 3. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 7：使用 BackgroundWorker 对象运行查询

- 1. 在任务列表中，找到“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”任务，然后双击该任务。此任务位于 DisplayResults_Click 方法中。该方法调用 CreateQuery 方法来生成与用户指定的条件匹配的 LINQ 查询，然后使用名为 workerThread 的 BackgroundWorker 对象运行查询以生成和格式化结果。

- 2. 删除“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”注释，然后为 workerThread.DoWork 事件定义事件处理程序。向事件处理程序添加代码以调用 FormatResults 方法，将 query 对象作为参数传递给该方法。将该方法返回的值存储在 DoWork 事件处理程序的 Result 参数中。

您的代码应类似于以下代码示例。

```csharp
private void DisplayResults_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ...
        workerThread.WorkerSupportsCancellation = false;
        ...
        // Return the formatted string as the result of the background
        // operation.
        workerThread.DoWork += (o, args) =>
        {
            args.Result = FormatResults(query);
        };
        ...
    }
}
```

- 3. 生成解决方案并更正任何错误：
  - • 在 **生成** 菜单上，单击 **生成解决方案**。更正任何错误。

## 任务 8：显示结果

- 1. 在 DoWork 事件的事件处理程序下方，为 workerThread.RunWorkerCompleted 事件添加事件处理程序。向事件处理程序添加代码以执行以下任务：

  - a. 使用 RunWorkerCompleted 事件处理程序的 Result 参数的值更新 results.Text 属性。
  - b. 启用 displayResults 按钮。
  - c. 将状态栏项 statusMessage 更新为“就绪”。

您的代码应类似于以下代码示例。

```csharp
private void DisplayResults_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ...

        workerThread.DoWork += (o, args) =>
        {
            args.Result = FormatResults(query);
        };

        // When the BackgroundWorker object has completed reading
        // the test data, display the results, set the status bar
        // to "Ready", and enable the displayResults button.
        workerThread.RunWorkerCompleted += (o, args) =>
        {
            this.results.Text = args.Result as string;
            this.displayResults.IsEnabled = true;
            this.statusMessage.Content = "Ready";
        };
        ...
    }
    ...
}
```

- 2. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 9：测试解决方案

- 1. 运行应用程序：
  - * 在“调试”菜单上，单击“启动不调试”。

- 2. 单击“显示”，并记下显示按钮旁边显示的 Time (ms) 值。

- 3. 再单击两次“显示”。这些操作的时间可能会低于初始查询所花费的时间，因为各种内部数据结构已初始化。记下这些时间。

注意：显示的时间是使用 LINQ 查询获取数据所需的时间，而不是格式化和显示此数据所花费的时间。这就是为什么在检索数据后几秒钟内会出现“正在获取结果”消息的原因。

- 4. 查询完成后，检查窗口下方框中的内容。搜索应返回 40,641 个值。

- 5. 使用 DatePicker 和滑块控件将搜索条件修改为以下表中的值，然后再次单击“显示”。

| 条件 | 值 |
| :--- | :--- |
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 6. 查询完成后，检查窗口下方框中的内容。搜索应返回 1,676 个值。记下完成搜索所花费的时间——该时间应少于您在第 3 步中记录的时间。保留这些值以供在练习 2 中进行比较。

- 7. 关闭“应力数据分析器”窗口，然后返回到 Visual Studio。





目前，对数据的任何搜索都会使用所有四个条件——日期、温度、施加应力和挠度——无论 UI 中指定的值如何。如果用户未更改任何条件的默认值，应用程序生成的 LINQ 查询仍然包含每个字段的条件。这效率较低。但是，你可以构建动态 LINQ 查询，以便仅根据运行时指定的条件生成自定义查询。你将在下一个练习中实现此功能。

## 练习 2：构建动态 LINQ 查询

### 任务 1：打开 StressDataAnalyzer 解决方案

- 在 E:\Labfiles\Lab 14\Ex2\Starter 文件夹中打开 StressDataAnalyzer 解决方案。
  - 在 Visual Studio 中，单击“文件”菜单，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，转到 E:\Labfiles\Lab 14\Ex2\Starter 文件夹，单击 StressDataAnalyzer.sln，然后单击“打开”。

- 查看任务列表：
  - 如果任务列表不可见，请单击“视图”菜单上的“任务列表”。
  - 如果“任务列表”正在显示“用户任务”，请在下拉列表框中单击“注释”。

- 检查 StressDataAnalyzer 应用程序的修改后的 UI。请注意应用程序的以下功能：
  - UI 是练习 1 中使用的 UI 的扩展版本。用户可以通过使用复选框指定要应用的条件。任何未选中的条件都不会包含在 LINQ 查询中。
  - 用户可以通过选择窗口“按...排序”部分中的相应选项按钮来更改数据显示的顺序。
  - 用户可以通过选择“限制”复选框并使用滑块控件指定项目数来限制查询返回的项目数。
  - 在“解决方案资源管理器”中，展开 StressDataAnalyzer 项目。
  - 双击 DataAnalyzer.xaml 文件。

### 任务 2：为查询条件动态构建 lambda 表达式

在任务列表中，找到“TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法”任务，然后双击该任务。该任务位于 BuildLambdaExpressionForQueryCriteria 方法中。

BuildLambdaExpressionForQueryCriteria 方法会根据作为参数传入的值动态构建 lambda 表达式。共有 12 个参数，分为四组。dateRangeSpecified 参数是一个布尔值，指示用户是否在窗口中选择了日期条件，startDate 和 endDate 参数包含用户指定的开始日期和结束日期值。如果 dateRangeSpecified 参数为 false，则日期不会包含在匹配应力数据的条件中。其余参数适用相同的逻辑。

BuildLambdaExpressionForQueryCriteria 方法返回的值是一个 Expression 对象。Expression 类型将强类型 lambda 表达式表示为表达式树形式的数据结构。类型参数是一个委托，指示 lambda 表达式的形式。在 BuildLambdaExpressionForQueryCriteria 方法中，lambda 表达式构建一个 TestResult 对象，并返回一个布尔值，指示是否应将此对象包含在运行 lambda 表达式生成的结果中。

此方法中的现有代码创建了一个名为 lambda 的 Expression 对象引用。你将添加代码，使用表示与 12 个参数指定的查询条件匹配的 lambda 表达式的表达式树来填充此对象。如果用户未指定任何查询条件，则此方法返回 null 值。

> 注意：Expression 类型位于 System.Linq.Expressions 命名空间中。该应用程序为该命名空间创建了一个名为 Expressions 的别名。在 WPF 应用程序中，如果不加限定命名空间，则无法引用 Expression 类型，因为 WPF 程序集中也包含一个名为 Expression 的类型。

- 删除“TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法”注释，然后添加代码以执行以下任务：

- 为 TestResult 类型创建名为 testResultType 的 Type 引用。

提示：以这种方式创建类型引用可使你反复引用对象类型，而无需反复调用 **typeof** 方法。与检索对象引用相比，**typeof** 方法的开销相对较大。

- 使用 Expressions.Expression.Parameter 静态方法创建名为 itemBeingQueried 的 Expressions.ParameterExpression 对象。将 testResultType 类型引用指定为参数的类型，并使用字符串 "item" 作为参数的名称。

提示：作为方法调用第二个参数传递的字符串定义了 lambda 表达式如何引用正在查询的对象。在此示例中，生成的表达式的一部分将类似于 "item.TestDate >= startDate"。

你的代码应类似于以下代码示例。

```
private Expressions.Expression<Func<TestResult, bool>> BuildLambdaExpressionForQueryCriteria()
{
    (...)
    if ((dateRangeSpecified || temperatureRangeSpecified ||
        appliedStressRangeSpecified || deflectionRangeSpecified)
    {
        // Create the expression that defines the parameter for the
        // lambda expression.
        // The type is TestResult, and the lambda expression refers to
        // it with the name "item".
        testResultType = typeof(TestResult);
        Expressions.ParameterExpression itemBeingQueried =
        Expressions.Expression.Parameter(testResultType, "item");
        ...
    }
    ...
}
```

- 向方法添加代码以创建以下 Expressions.BinaryExpression 对象；每个对象的初始值均应为 null：

- dateCondition
- temperatureCondition
- appliedStressCondition
- deflectionCondition

你将使用与传递到方法的参数匹配的查询条件填充这些表达式对象。然后，你将把这些表达式对象组合在一起，形成完整的 lambda 表达式树。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...
    // Create expressions for each of the possible conditions.
    Expressions.BinaryExpression dateCondition = null;
    Expressions.BinaryExpression temperatureCondition = null;
    Expressions.BinaryExpression appliedStressCondition = null;
    Expressions.BinaryExpression deflectionCondition = null;
    ...
}
...
```

- 向方法添加代码以调用 BuildDateExpressionBody 方法，并将结果存储在 dateCondition 对象中。将以下值作为参数传递给方法调用：

- dateRangeSpecified
- startDate
- endDate
- testResultType
- itemBeingQueried

> 注意：BuildDateExpressionBody 方法返回一个 BinaryExpression 对象，该对象根据 startDate 和 endDate 值检查应力测试数据。你将在下一个任务中更新 BuildDateExpressionBody 方法。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...
```

```
// Build Boolean expressions for each of the possible criteria
// that the user specifies.
// These methods calls may return null if the user did not
// specify criteria for a property.
dateCondition = BuildDateExpressionBody(
    dateRangeSpecified, startDate, endDate,
    testResultType, itemBeingQueried);
... }
```

- 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 temperatureCondition 对象中。将以下值作为参数传递给方法调用：

- temperatureRangeSpecified
- fromTemperature
- toTemperature
- testResultType
- 包含值 "Temperature" 的字符串
- itemBeingQueried

> 注意：BuildNumericExpressionBody 方法也将返回一个 BinaryExpression 对象，该对象将构成动态 LINQ 查询的一部分。在此情况下，查询此部分检查的数据将包含数值数据，而不是 DateTime 值，并且正在检查的字段名为 Temperature。你将在本实验的后面部分更新 BuildNumericExpressionBody 方法。

你的代码应类似于以下代码示例。

```
dateCondition = BuildDateExpressionBody(
    dateRangeSpecified, startDate, endDate,
    testResultType, itemBeingQueried);
temperatureCondition = BuildNumericExpressionBody(
    temperatureRangeSpecified, fromTemperature, toTemperature,
    testResultType, "Temperature", itemBeingQueried);
```

- 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 appliedStressCondition 对象中。将以下值作为参数传递给方法调用：



- a. appliedStressRangeSpecified
- b. fromStressRange
- c. toStressRange
- d. testResultType
- e. 包含值 "AppliedStress" 的字符串
- f. itemBeingQueried

您的代码应类似于以下代码示例。

```
temperatureCondition = BuildNumericExpressionBody(
    temperatureRangeSpecified, fromTemperature, toTemperature,
    testResultType, "Temperature", itemBeingQueried);
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
```

- 7. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 deflectionCondition 对象中。将以下值作为参数传递给方法调用：

- a. deflectionRangeSpecified
- b. fromDeflection
- c. toDeflection
- d. testResultType
- e. 包含值 "Deflection" 的字符串
- f. itemBeingQueried

您的代码应类似于以下代码示例。

```
appliedStressCondition = BuildNumericExpressionBody(
    appliedStressRangeSpecified, fromStressRange, toStressRange,
    testResultType, "AppliedStress", itemBeingQueried);
deflectionCondition = BuildNumericExpressionBody(
    deflectionRangeSpecified, fromDeflection, toDeflection,
    testResultType, "Deflection", itemBeingQueried);
```

- 8. 向方法中添加代码以调用 BuildLambdaExpressionBody 方法，并将结果存储在名为 body 的新 Expressions.Expression 对象中。将 dateCondition、temperatureCondition、appliedStressCondition 和 deflectionCondition 对象作为参数传递给该方法。

**注意：** BuildLambdaExpressionBody 方法接受四个表达式对象，每个对象都对 TestResult 对象中的单个属性进行求值，并将它们组合成一个完整的 lambda 表达式，用于求值用户指定条件的所有属性。您将在实验的后面部分完成 BuildLambdaExpressionBody 方法。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Combine the Boolean expressions together into a single body.
    Expressions.Expression body = BuildLambdaExpressionBody(
        dateCondition, temperatureCondition,
        appliedStressCondition, deflectionCondition);

    ...
}
```

- 9. 向方法中添加代码以调用 Expression.Lambda 泛型方法，并将响应存储在 lambda 对象中。Expression.Lambda 方法应从 body Expression 对象中的 lambda 表达式主体和 itemBeingQueried ParameterExpression 对象构造 lambda 表达式。将委托类型 Func<TestResult, bool> 指定为方法的类型参数。

**提示：** 静态 Expression.Lambda 方法构建一个表示已完成 lambda 表达式的表达式树，包括表达式正在查询的数据。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
    appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Build the lambda expression by using the parameter and the
    // body expressions.
}
```

lambda = Expressions.Expression.Lambda<Func<TestResult, bool>>(body, itemBeingQueried); }

- 10. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：动态生成日期表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildDateExpressionBody 方法”任务，然后双击该任务。该任务位于 BuildDateExpressionBody 方法中。

此方法中的现有代码定义了一个名为 dateCondition 的 BinaryExpression 对象。该对象将用于返回求值日期值的表达式树。然后，该方法检查 dateRangeSpecified 参数是否为 true。您将向此条件语句添加代码，以生成与以下代码示例中的条件等效的表达式树。

```
item.TestDate >= startDate && item.TestDate <= endDate
```

如果用户未指定任何日期条件，此方法将返回一个空表达式树。

- 2. 删除“TODO - 完成 BuildDateExpressionBody 方法”注释，然后添加代码以创建名为 testDateProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成从 testResultType 类型参数中检索 TestDate 属性的代码。将字符串 "TestDate" 作为参数传递给 GetProperty 方法。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified) {
// Generate the expression:
// item.TestDate >= startDate
MemberInfo testDateProperty =
testResultType.GetProperty("TestDate");
...
}
```

- 3. 向方法中添加代码以创建名为 testDateMember 的 MemberExpression 对象。使用通过调用 Expression.MakeMemberAccess 方法返回的值填充该对象，将 itemBeingQueried 参数和 testDateProperty 值作为参数传递给该方法。

**注意：** MemberExpression 对象是表示对正在查询的对象的属性进行访问的表达式。在此示例中，该对象表示 item.TestDate 属性。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    MemberInfo testDateProperty =
        testResultType.GetProperty("TestDate");

    Expressions.MemberExpression testDateMember =
        Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testDateProperty);
}
```

- 4. 添加代码以创建名为 lowerDate 的 Expressions.ConstantExpression 对象，并使用调用 Expressions.Expression.Constant 方法的结果填充该对象。将 startDate 参数作为参数传递给方法调用。

**注意：** ConstantExpression 对象是表示求值常量值的结果的表达式。在此示例中，该对象表示 startDate 变量中的值。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    ...
    Expressions.MemberExpression testDateMember =
        Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testDateProperty);

    Expressions.ConstantExpression lowerDate =
    Expressions.Expression.Constant(startDate);
}
```

- 5. 添加代码以创建名为 lowerDateCondition 的 Expressions.BinaryExpression 对象，并使用调用 Expressions.Expression.GreaterThanOrEqual 方法的结果填充该对象。将 testDateMember 和 lowerDate 对象作为参数传递给方法调用。

注意：GreaterThanOrEqual 方法生成一个二元表达式，该表达式组合 testDateMember 对象（表示表达式的“this.startDate”部分）和 lowerDate 对象（表示表达式的“startDate”部分），以生成表达式“this.startDate >= startDate”的树。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    ...
    Expressions.ConstantExpression lowerDate =
    Expressions.Expression.Constant(startDate);
    Expressions.BinaryExpression lowerDateCondition =
    Expressions.Expression.GreaterThanOrEqual(
    testDateMember, lowerDate);
}
```

- 6. 使用在步骤 4 和 5 中看到的相同原则，添加代码以执行以下任务：

- a. 通过将 endDate 参数作为参数传递给方法调用，创建名为 upperDate 的 ConstantExpression 对象。

- b. 通过调用 Expression.LessThanOrEqual 方法，创建名为 upperDateCondition 的 BinaryExpression 对象。将 testDateMember 和 upperDate 对象作为参数传递给方法调用。

注意：此代码应生成日期求值表达式的第二部分，该部分表示“endDate <= testDateMember”。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
```





```
{
    ...
    Expressions.BinaryExpression lowerDateCondition =
    Expressions.Expression.GreaterThanOrEqual(
    testDateMember, lowerDate);
    //
    // Generate the expression:
    // item.TestDate <= endDate
    //
    Expressions.ConstantExpression upperDate =
    Expressions.Expression.Constant(endDate);
    Expressions.BinaryExpression upperDateCondition =
    Expressions.Expression.LessThanOrEqual(
    testDateMember, upperDate);
}
```

- 7. 添加代码，将 lowerDate 和 upperDate ExpressionTree 对象中的表达式合并为单个布尔表达式树，如果两个条件都为真则返回 true，否则返回 false；调用 Expressions.Expression.AndAlso 静态方法将表达式合并在一起，并将结果存储在 dateCondition 对象中。

> 注意：Expressions.Expression.AndAlso 方法将您刚刚创建的两个离散表达式 "item.TestDate >= startDate" 和 "item.TestDate <= endDate" 合并为一个 BinaryExpression 对象，该对象表示表达式 "item.TestDate >= startDate && item.TestDate <= endDate"。

您的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    // Combine the expressions with the && operator.
    dateCondition = Expressions.Expression.AndAlso(
    lowerDateCondition, upperDateCondition);
}
```

- 8. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：动态生成数值表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildNumericExpressionBody 方法”任务，然后双击该任务。此任务位于 BuildNumericExpressionBody 方法中。

此方法中的现有代码定义了一个名为 booleanCondition 的 BinaryExpression 对象。该对象将用于返回基于 short 整数值计算条件的表达式树。您将向此条件语句添加代码，以构建与以下代码示例中的表达式等效的表达式树，其中 propertyName 表示 propertyName 参数中的值。

```
item.PropertyName >= lowerRange && item.PropertyName <= upperRange
```

- 2. 删除“TODO - 完成 BuildNumericExpressionBody 方法”注释，然后通过执行以下任务来生成表达式的前半部分：

  - a. 创建一个名为 testProperty 的新 MemberInfo 对象。调用 GetProperty 方法，生成从 testResultType 类型参数中检索 propertyName 参数指定的属性的代码。

  - b. 创建一个名为 testMember 的 MemberExpression 对象，表示对 testProperty 对象指定的属性的访问；调用静态 Expression.MakeMemberAccess 方法，将 itemBeingQueried 参数和 testProperty 对象作为参数传递。

  - c. 通过调用 Expression.Constant 方法创建一个名为 lowerValue 的 ConstantExpression 对象。将 lowerRange 参数作为参数传递给方法调用。

  - d. 创建一个名为 lowerValueCondition 的 BinaryExpression 对象，将 testMember 和 lowerValue 表达式对象组合为 GreaterThanOrEqual 二元表达式。

> 提示：您的代码应构建目标表达式的前半部分，该部分表示“item.PropertyName >= lowerRange”，其中 PropertyName 表示 propertyName 参数的值。您的代码应使用与生成任务 3 中表达式时类似的语法。

您的代码应类似于以下代码示例。

```
private Expressions.BinaryExpression BuildNumericExpressionBody(bool
rangeSpecified, short lowerRange, short upperRange, Type
testResultType, string propertyName, Expressions.ParameterExpression
itemBeingQueried)
{
    ...
    if (rangeSpecified)
    {
        // Generate the expression:
        // item.<Property> >= lowerRange
        MemberInfo testProperty =
            testResultType.GetProperty(propertyName);
        Expressions.MemberExpression testMember =
            Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testProperty);
        Expressions.ConstantExpression lowerValue =
            Expressions.Expression.Constant(lowerRange);
        Expressions.BinaryExpression lowerValueCondition =
            Expressions.Expression.GreaterThanOrEqual(
            testMember, lowerValue);
        ...
    }
}
```

- 3. 通过执行以下任务来添加代码以生成目标表达式的后半部分：

  - a. 通过调用静态 Expression.Constant 方法创建一个名为 upperValue 的 ConstantExpression 对象。将 upperRange 参数作为参数传递给方法调用。

  - b. 创建一个名为 upperValueCondition 的 BinaryExpression 对象，将 testMember 和 upperValue 表达式对象组合为 LessThanOrEqual 二元表达式。

> **提示：** 您的代码应构建目标表达式的后半部分，该部分表示 "item.PropertyName <= upperRange"，其中 PropertyName 表示 propertyName 参数的值。您的代码应再次使用与生成任务 3 中表达式时类似的语法。

您的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Generate the expression:
    // item.<Property> <= upperRange
    // Expressions.ConstantExpression upperValue =
    //     Expressions.Expression.Constant(upperRange);

    Expressions.BinaryExpression upperValueCondition =
        Expressions.Expression.LessThanOrEqual(
            testMember, upperValue);
}
```

- 4. 在方法末尾，添加代码，将 booleanCondition 对象设置为使用静态 Expressions.Expression.AndAlso 方法合并 lowerValueCondition 和 upperValueCondition 表达式的表达式。

您的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Combine the expressions with &&
    booleanCondition =
        Expressions.Expression.AndAlso(
            lowerValueCondition, upperValueCondition);
}
```

- 5. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

# 任务 5：合并表达式树

- 1. 在任务列表中，找到“TODO - 完成 BuildLambdaExpressionBody 方法”任务，然后双击该任务。此任务位于 BuildLambdaExpressionBody 方法中。

此方法采用四个参数，用于定义用户可输入的每个可能条件的表达式树。如果缺少任何条件，则相应的表达式树为 null。此方法的目的是将这些表达式树合并在一起，形成一个包含用户输入的所有条件的总体表达式树。

此方法中的现有代码创建一个名为 body 的 Expression 对象。该对象将包含构成 LINQ 查询主体的合并二元表达式。如果用户未指定任何条件，则 body 对象将分配给包含布尔常量 true 的表达式树。此表达式树会导致检索所有项目。

- 2. 删除“TODO - 完成 BuildLambdaExpressionBody 方法”注释，然后添加代码以检查 dateCondition 参数是否为 null。如果不是，请将 body 对象设置为 dateCondition 表达式树。您的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    Expressions.Expression body = null;
    if (dateCondition != null)
    {
        body = dateCondition;
    }
    ...
}
```

- 3. 添加代码以检查 temperatureCondition 参数是否为 null，如果不是，请执行以下任务：

  - a. 如果 body 对象为 null，请将 body 对象设置为 temperatureCondition 表达式树。

  - b. 如果 body 对象不为 null，请使用静态 Expressions.Expression.AndAlso 方法将 body 对象中的表达式树与 temperatureCondition 参数中的表达式树合并。将结果分配给 body 对象。

您的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Add the temperatureCondition expression.
    if (temperatureCondition != null)
    {
        if (body == null)
        {
            body = temperatureCondition;
        }
    }
```





```csharp
}
else
{
    body = Expressions.Expression.AndAlso(
        body, temperatureCondition);
}
...
}
```

- 4. 重复步骤 3 中的逻辑，并将 appliedStressCondition 参数定义的表达式树添加到 body 表达式树中。
- 你的代码应类似于以下代码示例。

```csharp
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    if (appliedStressCondition != null)
    {
        if (body == null)
        {
            body = appliedStressCondition;
        }
        else
        {
            body = Expressions.Expression.AndAlso(
                body, appliedStressCondition);
        }
    }
    ...
}
```

- 5. 重复步骤 3 中的逻辑，并将 deflectionCondition 参数定义的表达式树添加到 body 表达式树中。
- 你的代码应类似于以下代码示例。

```csharp
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    ...
    if (deflectionCondition != null)
```

```csharp
{
    if (body == null)
    {
        body = deflectionCondition;
    }
    else
    {
        body = Expressions.Expression.AndAlso(
            body, deflectionCondition);
    }
}
...
```

- 6. 生成项目并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 6：为 OrderBy 语句生成 lambda 表达式

- 1. 在任务列表中，找到 BuildLambdaExpressionForOrderBy 方法中的 TODO - 创建类型引用和 ParameterExpression 任务，然后双击此任务。此任务位于 BuildLambdaExpressionForOrderBy 方法中。

此方法的目的是构建一个表达式，用于指定检索数据的顺序。此方法的参数是 OrderByKey 枚举中的一个值。该枚举作为应用程序的一部分定义，包含以下值：ByDate、ByTemperature、ByAppliedStress、ByDeflection 和 None。以下代码示例显示了此方法生成的 lambda 表达式的形式。

```
item => item.Property
```

在此示例中，Property 引用 TestResult 类型中与传入方法的参数对应的属性。如果用户未指定排序键，此方法将返回 null 值。

- 2. 删除 BuildLambdaExpressionForOrderBy 方法中的 TODO - 创建类型引用和 ParameterExpression 注释，然后通过执行以下任务向该方法添加代码，以创建定义 lambda 表达式参数的 ParameterExpression 对象：

注意：你需要创建对 TestResult 对象的 Type 引用，并且 lambda 表达式应引用名为 item 的对象。

- a. 使用 typeof 运算符并将 TestResult 对象作为参数传递，创建名为 testResultType 的 Type 引用。
- b. 使用静态 Expressions.Expression.Parameter 方法创建名为 itemBeingQueried 的 ParameterExpression 对象。将 testResultType 对象和包含文本 "item" 的字符串作为参数传递给该方法。

你的代码应类似于以下代码示例。

```csharp
private Expressions.Expression<Func<TestResult, ValueType>>
BuildLambdaExpressionForOrderBy(OrderByKey orderByKey)
{
    ...

    if (orderByKey != OrderByKey.None)
    {
        // Create the expression that defines the parameter for the
        // lambda expression.
        // The type is TestResult, and the lambda expression refers to
        // it with the name "item".

        Type testResultType = typeof(TestResult);
        Expressions.ParameterExpression itemBeingQueried =
            Expressions.Expression.Parameter(testResultType, "item");
        ...
    }
    ...
}
```

- 3. 在 BuildLambdaExpressionForOrderBy 方法中，将 TODO - 创建 MemberExpression 和 MemberInfo 对象 注释替换为执行以下任务的代码：

- a. 创建名为 sortKey 的 MemberExpression 对象，并将此对象初始化为 null。
- b. 创建名为 property 的 MemberInfo 对象，并将此对象初始化为 null。

你的代码应类似于以下代码示例。

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    // Create the expression that will define the sort key that
    // the lambda expression returns.
    //
    // This expression will reference one of the properties in the
    // TestResult structure depending on the key that the user
    // specifies.

    Expressions.MemberExpression sortKey = null;
    MemberInfo property = null;

    ...
}
```

- 4. 将 TODO - 计算 orderByKey 参数以确定要排序的属性 注释替换为计算 orderByKey 参数的代码。使用 testResultType 变量的 GetProperty 方法生成代码，以从作为 lambda 表达式参数指定的项中检索相应的属性值。将结果存储在 property 变量中。以下表格列出了根据 orderByKey 参数的值要使用的每个属性的名称。

| orderByKey 值 | 要使用的 testResultType 属性 |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

注意：在 BuildLambdaExpressionForOrderBy 方法开头附近，一个条件语句会阻止方法在 orderByKey 参数的值为 OrderByKey.None 时执行此代码；因此，你不需要检查此值。

你的代码应类似于以下代码示例。

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    MemberInfo property = null;

    switch(orderByKey)
    {
        case OrderByKey.ByDate:
            // If the user selected the date column, set the property
            // object to TestDate.
            property = testResultType.GetProperty("TestDate");
            break;

        case OrderByKey.ByTemperature:
            // If the user selected the temperature column, set the
            // property object to Temperature.
            property = testResultType.GetProperty("Temperature");
            break;

        case OrderByKey.ByAppliedStress:
            // If the user selected the applied stress column, set the
            // property object to AppliedStress.
            property = testResultType.GetProperty("AppliedStress");
            break;

        case OrderByKey.ByDeflection:
            // If the user selected the deflection column, set the
            // property object to Deflection.
            property = testResultType.GetProperty("Deflection");
            break;
    }

    ...
}
```

- 5. 将 TODO - 构建指定 OrderBy 字段的表达式 注释替换为代码，该代码从 itemBeingQueried 变量指定的项中检索 property 变量指定的值。为此，请调用静态 Expressions.Expression.MakeMemberAccess 方法，并将 itemBeingQueried 表达式树和 property 对象作为参数传递给此方法。

你的代码应类似于以下代码示例。

```csharp
if (orderByKey != OrderByKey.None)
{
    ...

    // Construct an expression that specifies the value in the field
    // that the property object references in the TestResult object.

    sortKey = Expressions.Expression.MakeMemberAccess(
        itemBeingQueried, property);
    ...
}
```

- 6. 将 TODO - 创建 UnaryExpression 对象以将 sortKey 对象转换为 ValueType 注释替换为代码，该代码通过调用静态 Expressions.Expression.Convert 方法创建名为 convert 的新 UnaryExpression 对象。将 sortKey 对象和 ValueType 对象的类型作为参数传递给方法调用。此步骤是必要的，因为可能的排序键全都是值类型，并且必须将其转换为 ValueType 对象才能使排序正确运行。

你的代码应类似于以下代码示例。

```csharp
if (orderByKey != OrderByKey.None)
{
    ...
    // Cast the sortKey object to a ValueType object (ValueType is the
    // ancestor of all value types, including DateTime and short).
    Expressions.UnaryExpression convert =
        Expressions.Expression.Convert(sortKey, typeof(ValueType));
    ...
}
```

- 7. 将 TODO - 创建 OrderBy lambda 表达式 注释替换为代码，该代码使用静态 Expression.Lambda 泛型方法将包含排序键的转换后的一元表达式与 itemBeingQueried 变量组合为 lambda 表达式。将类型 Func<TestResult, ValueType> 指定为 Lambda 方法的类型参数；生成的 lambda 表达式将 TestResult 对象作为参数并返回 ValueType 对象。

你的代码应类似于以下代码示例。

```csharp
if (orderByKey != OrderByKey.None)
{
    ...
    // Build the lambda expression by using the parameter and the
    // expression that contains the sort key.
    Lambda = Expressions.Expression.Lambda<
        Func<TestResult, ValueType>>(convert, itemBeingQueried);
}
```

- 8. 生成项目并更正任何错误：



- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 7：检查 CreateQuery 方法

- 在任务列表中，找到“TODO - 检查 CreateQuery 方法”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

此方法是 lambda 表达式生成的起点。该方法接受参数，指示 lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构建包含查询条件的 lambda 表达式。然后，它调用 BuildLambdaExpressionForOrderBy 方法来构建定义检索数据排序顺序的 lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，则这些表达式中的任何一个仍可能为 null。

该方法创建表达式对象后，将创建一个名为 query 的 IEnumerable 泛型集合，该集合基于 TestResult 类型，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 lambda 表达式不为 null，则该方法通过在集合上调用 Where LINQ 扩展方法来筛选 IEnumerable 集合中的数据。Where 方法的参数是包含查询条件的 lambda 表达式。请注意，Expression<TDelegate> 对象的 Compile 方法将表达式树转换为公共语言运行时 (CLR) 可执行的已编译 lambda 表达式。

如果定义排序顺序的 lambda 表达式不为 null，则此方法将使用 OrderBy LINQ 扩展方法将此 lambda 表达式应用到 IEnumerable 集合。结果，Compile 方法将定义排序键的表达式树转换为可使用 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则将使用用户指定的限制将 Take LINQ 扩展方法应用到 IEnumerable 集合。

最后，将 IEnumerable 集合返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 DisplayResults_Click 方法中，当代码调用 IEnumerable 集合的 Count 方法时。

### 任务 8：测试解决方案

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 2. 在“压力数据分析器”窗口中，单击“显示”以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

> **注意：** 此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用了包含所有属性条件的 lambda 表达式，而此测试不使用任何条件。因此，操作速度应该更快。

- 3. 选择“测试日期”和“温度”复选框，将搜索条件修改为下表中的值，然后再次单击“显示”。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下部框中的内容。搜索应返回 1,676 个值，如练习 1 中的测试所示。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。

- 5. 清除“测试日期”和“温度”复选框，然后选择“限制？”复选框。将限制值设置为 2,000，然后单击“显示”。
  - 请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“按...排序”部分中，选择“温度”，然后再次单击“显示”。
  - 请注意，当表达式中包含排序键时，表达式执行时间会大幅延长。

- 7. 关闭“压力数据分析器”窗口，然后返回到 Visual Studio。

- 8. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 第 15 模块

## 实验室参考答案：将 Visual C# 代码与动态语言和 COM 组件集成

## 内容：

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中 2
- 练习 2：从 Visual C# 应用程序使用 COM 组件 16

## 实验室 15：将 Visual C# 代码与动态语言和 COM 组件集成

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

### 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份使用密码 Pa$$word 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件：
  - a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15\Python 文件夹。
  - b. 右键单击 Shuffler.py，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“用打开”对话框中，单击“记事本”，然后单击“确定”。

在记事本中，检查 Python 代码。

Shuffler.py 文件包含一个名为 Shuffler 的 Python 类，该类提供一个名为 Shuffle 的方法。Shuffle 方法接受一个名为 data 的参数，该参数包含项的集合。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱数据集合中的项。

Python 类还公开一个名为 CreateShuffler 的函数，用于创建 Shuffler 类的新实例。您将从 Microsoft Visual C# 使用此方法来创建 Shuffler 对象。

- 4. 关闭记事本。

- 5. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件：
  - a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15\Ruby 文件夹。
  - b. 右键单击 Trapezoid.rb，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“用打开”对话框中，单击“记事本”，然后单击“确定”。

- 6. 在记事本中，检查 Ruby 代码。

Trapezoid.rb 文件包含一个名为 Trapezoid 的 Ruby 类，用于建模简单的梯形。构造函数期望左下顶点的角度、底边长度、顶边长度和梯形的高度。其余边长和角度将被计算。

> **注意：** Trapezoid 类建模可能梯形的一个子集。底边长度必须大于顶边长度，并且指定的顶点必须是锐角。

边长、每个顶点的角度和高度作为属性公开。

to_s 方法返回梯形的字符串表示形式。

> **注意：** to_s 方法是 Microsoft .NET Framework 中 ToString 方法的 Ruby 等效项。动态语言运行时 (DLR) 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用。

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 7. 关闭记事本。

### 任务 2：打开入门项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案：
  - a. 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹。
  - c. 单击 DynamicLanguageInterop.sln，然后单击“打开”。

### 任务 3：创建 Python 对象并调用 Python 方法

- 1. 检查 InteropTestWindow.xaml 文件：
  - 在解决方案资源管理器中，展开 DynamicLanguageInterop 项目，然后双击 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为“Python 测试”和“Ruby 测试”。

“Python 测试”选项卡使您可以在“数据”框中键入值并指定这是文本数据还是数值数据。当您单击“混洗”时，数据将被打包成数组并传递给 Python Shuffler 对象的 Shuffle 方法。混洗后的数据将显示在“混洗后的数据”框中。

创建 Python 对象并调用 Shuffle 方法的功能尚未实现；您将在此任务中完成此操作。

- 2. 添加对下表中列出的程序集的引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
| :--- | :--- |
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |

- a. 在解决方案资源管理器中，右键单击“引用”，然后单击“添加引用”。
- b. 在“添加引用”对话框中，单击“浏览”。
- c. 移动到 C:\Program Files\IronPython 2.6 for .NET 4.0 文件夹。





- 选择 IronPython.dll、IronPython.Modules.dll、Microsoft.Dynamic.dll 和 Microsoft.Scripting.dll，然后单击“确定”。

- 查看任务列表：

  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。

- 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。此任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 在注释之后，添加 using 语句，将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间引入作用域。你的代码应类似于以下代码示例。

```
// TODO: Add Namespaces containing IronPython and IronRuby runtime
support and interop types
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
...
```

- 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。

pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。

pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 在任务列表中，找到“TODO: 创建 Python 运行时实例，并添加对包含“random”模块的文件夹的引用”任务，然后双击该任务。此任务位于 ShuffleData 方法中。

当用户单击“Shuffle Data”按钮时，shuffle_Click 方法会调用 ShuffleData 方法。Shuffle_Click 方法从窗体收集用户输入并将其解析为对象数组。然后，它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler 对象，然后使用数组作为参数调用 Shuffle 方法。当 ShuffleData 方法完成时，shuffle_Click 方法会在 Windows Presentation Foundation (WPF) 窗口中显示混乱后的数据。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 使用 Python 类的静态 CreateEngine 方法创建名为 pythonEngine 的 ScriptEngine 对象。

  - 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。

  - 将 pythonLibPath 字符串中指定的路径添加到 paths 集合。

  - 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

你的代码应类似于以下代码示例。

```
private void ShuffleData(object[] data)
{
    // TODO: Create an instance of the Python runtime, and add a
    // reference to the folder holding the "random" module
    // The Python script references this module
    ScriptEngine pythonEngine = Python.CreateEngine();
    ICollection<string> paths = pythonEngine.GetSearchPaths();
    paths.Add(pythonLibPath);
    pythonEngine.SetSearchPaths(paths);
    ...
}
```

- 在注释“TODO: 使用脚本中的 CreateShuffler 方法运行脚本并创建 Shuffler 类的实例”之后，添加执行以下任务的代码：

  - 创建名为 pythonScript 的 dynamic 对象。使用调用 pythonEngine 对象的 ExecuteFile 方法返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。

此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，你可以使用该引用调用在该脚本中定义的函数和访问类。

  - 创建另一个名为 pythonShuffler 的 dynamic 对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。

此语句调用 Python 脚本中的 **CreateShuffler** 函数。此函数创建 **Shuffler** 类的实例并将其返回。**pythonShuffler** 对象随后持有对此对象的引用。

**注意：** **pythonScript** 变量是 **dynamic** 对象，因此 Microsoft IntelliSense® 不会显示 **CreateShuffler** 方法（或任何其他方法或属性）。

你的代码应类似于以下代码示例。

```
```csharp
private void ShuffleData(object[] data)
{
    ...
    // TODO: Run the script and create an instance of the Shuffler
    // class by using the CreateShuffler method in the script
    dynamic pythonScript = pythonEngine.ExecuteFile(pythonCode);
    dynamic pythonShuffler = pythonScript.CreateShuffler();
    ...
}
```
```

- 在注释 **TODO: 混乱数据** 之后，添加调用 **pythonShuffler** 对象的 **Shuffle** 方法的代码。将 **data** 数组作为参数传递给 **Shuffle** 方法。

此语句在 Python 对象中运行 **Shuffle** 方法。DLR 将 **data** 数组封送处理为 Python 集合，然后调用 **Shuffle** 方法。当方法完成时，DLR 将混乱后的集合封送处理回 **data** 数组。

你的代码应类似于以下代码示例。

```
```csharp
private void ShuffleData(object[] data)
{
    ...
    // TODO: Shuffle the data.
    pythonShuffler.Shuffle(data);
}
```
```

- 生成应用程序并更正任何错误：

  - 在 **“生成”** 菜单上，单击 **“生成解决方案”**。

## 任务 4：测试 Python 代码

- 运行应用程序：

  - 在“调试”菜单上，单击“启动但不调试”

- 在“动态语言互操作测试”窗口中，在“Python 测试”选项卡上，在“数据”框中，键入一些由空格分隔的随机单词。

- 单击“文本”选项按钮，然后单击“混乱”。验证混乱后的数据是否出现在“混乱后的数据”框中。

- 再次单击“混乱”。数据应再次被混乱，并以不同的顺序出现。

- 将“数据”框中的文本替换为整数值，单击“整数”，然后单击“混乱”。验证数值数据是否被混乱。

- 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 任务 5：创建 Ruby 对象并调用 Ruby 方法

- 检查 InteropTestWindow.xaml 文件中的“Ruby 测试”选项卡。

“Ruby 测试”选项卡允许你使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长度、顶边长度和高度）。当你单击“可视化”按钮时，应用程序将创建 Ruby Trapezoid 类的实例，并在窗口下半部分的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；你将在此任务中完成此操作。

  - 在“解决方案资源管理器”中，双击 InteropTestWindow.xaml 文件。

  - 单击“Ruby 测试”选项卡。

- 添加以下表中列出的程序集的引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
|---|---|
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

  - 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。

  - 在“添加引用”对话框中，单击“浏览”。

  - 移动到 C:\Program Files\IronRuby 1.0v4\bin\ 文件夹。

  - 选择 IronRuby.dll 和 IronRuby.Libraries.dll，然后单击“确定”。

- 查看任务列表：

  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。

- 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。

- 添加 using 语句，将 IronRuby 命名空间引入作用域。
你的代码应类似于以下代码示例。

```
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
using IronRuby;
...
```

- 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。

rubyCode 常量指定包含 Trapezoid 类的 Ruby 脚本的名称和位置。

- 在任务列表中，找到“TODO: 检索用户指定的值。这些值用于创建梯形”任务，然后双击该任务。此任务位于 visualize_Click 方法中。当用户单击“可视化”按钮后（在用户指定了梯形的数据之后），将调用此方法。

- 在 TODO 注释之后，添加执行以下任务的代码：

  - 创建名为 vertexAInDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。

提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此使用强制转换将其转换为整数。此强制转换是安全的，因为



滑块控件被配置为返回小范围的整数值，因此不会丢失任何数据。

- b. 创建一个名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。

- c. 创建一个名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。

- d. 创建一个名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。

你的代码应类似于以下代码示例。

```
private void visualize_Click(object sender, RoutedEventArgs e)
{
    try
    {
        // TODO: Retrieve the values specified by the user. These
        // values are used to create the trapezoid.
        int vertexAngleDegrees = (int)vertexA.Value;
        int lengthSideAB = (int)sideAB.Value;
        int lengthSideCD = (int)sideCD.Value;
        int heightOfTrapezoid = (int)height.Value;
        ...
    }
    ...
}
```

- 9. 在注释 TODO: 调用 CreateTrapezoid 方法并构建梯形对象 之后，添加一条语句来创建一个名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

你将在后续步骤中实现 CreateTrapezoid 方法。此方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

你的代码应类似于以下代码示例。

```
private void visualize_Click(object sender, RoutedEventArgs e)
{
    try
    {
        // TODO: Call the CreateTrapezoid method and build a trapezoid
        object.
        dynamic trapezoid = CreateTrapezoid(vertexAngleDegrees,
            lengthSideAB, lengthSideCD, heightOfTrapezoid);
    }
    ...
}
```

- 10. 在注释 TODO: 显示每条边的长度、内角和梯形的面积 之后，添加一条调用 DisplayStatistics 方法的语句。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

你将在后续步骤中实现 DisplayStatistics 方法。此方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

你的代码应类似于以下代码示例。

```
private void visualize_Click(object sender, RoutedEventArgs e)
{
    try
    {
        // TODO: Display the lengths of each side, the internal
        angles, and the area of the trapezoid.
        DisplayStatistics(trapezoid, this.trapezoidStatistics);
        ...
    }
    ...
}
```

- 11. 在注释 TODO: 显示梯形的图形表示 之后，添加一条调用 RenderTrapezoid 方法的语句。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

RenderTrapezoid 方法已完成。此方法将查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下方的画布上绘制梯形的表示。

你的代码应类似于以下代码示例。

```
private void visualize_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ...
        // TODO: Display a graphical representation of the trapezoid.
        // RenderTrapezoid(trapezoid, this.trapezoidCanvas);
    }
    ...
}
```

- 12. 在任务列表中，找到 TODO: 创建 Ruby 运行时实例 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除引发 NotImplementedException 异常的语句。在注释之后，添加一条语句来创建一个名为 rubyRuntime 的 ScriptRuntime 对象。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

你的代码应类似于以下代码示例。

```
private dynamic CreateTrapezoid(int vertexAngleDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    // TODO: Create an instance of the Ruby runtime.
    ScriptRuntime rubyRuntime = Ruby.CreateRuntime();
    ...
}
```

- 14. 在注释 TODO: 运行定义 Trapezoid 类的 Ruby 脚本 之后，添加一条语句来创建一个名为 rubyScript 的动态对象。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

此语句会导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用它来调用在此脚本中定义的函数和访问类。

你的代码应类似于以下代码示例。

```
private dynamic CreateTrapezoid(int vertexAngleDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    // TODO: Run the Ruby script that defines the Trapezoid class.
    dynamic rubyScript = rubyRuntime.UseFile(rubyCode);
    ...
}
```

- 15. 在注释 TODO: 调用 Ruby 脚本中的 CreateTrapezoid 方法以创建梯形对象 之后，添加一条语句来创建一个名为 rubyTrapezoid 的动态对象。使用 RubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

此语句调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将封送指定的参数并将其作为参数传递给 CreateTrapezoid 函数。此函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后持有对此对象的引用。

**注意：** rubyScript 变量是一个动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

你的代码应类似于以下代码示例。

```
private dynamic CreateTrapezoid(int vertexAngleDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    // TODO: Call the CreateTrapezoid method in the Ruby script to
    create a trapezoid object.
    dynamic rubyTrapezoid = rubyScript.CreateTrapezoid(
        vertexAngleDegrees, lengthSideAB, lengthSideCD,
        heightOfTrapezoid);
    ...
}
```

- 16. 在注释 TODO: 返回梯形对象 之后，添加一条返回 rubyTrapezoid 变量中值的语句。

你的代码应类似于以下代码示例。

```
private dynamic CreateTrapezoid(int vertexAngleDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    ...
    // TODO: Return the trapezoid object.
    return rubyTrapezoid;
}
```

- 17. 在任务列表中，找到 TODO: 使用 StringBuilder 对象构建持有梯形详细信息的字符串 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条语句来创建一个名为 builder 的新 StringBuilder 对象。

你的代码应类似于以下代码示例。

```
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    // TODO: Use a StringBuilder object to construct a string holding
    the details of the trapezoid.

    StringBuilder builder = new StringBuilder();
    ...
}
```

- 19. 在注释 TODO: 调用 trapezoid 对象的 to_s 方法以将梯形详细信息作为字符串返回 之后，添加一条语句来调用 trapezoid 变量的 ToString 方法，并将结果追加到 builder 对象的末尾。

DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串将被非封送为 .NET Framework 字符串。

你的代码应类似于以下代码示例。

```
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    ...
    // TODO: Call the to_s method of the trapezoid object to return
    the details of the trapezoid as a string.
    // Note: The ToString method invokes to_s.
    builder.Append(trapezoid.ToString());
    ...
}





20. 在注释 TODO: 使用梯形类的 area 方法计算梯形对象的面积之后，添加代码来调用梯形变量的 area，将结果转换为字符串，并将此字符串追加到生成器对象的末尾。你的代码应类似于以下代码示例。

```
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    // TODO: Calculate the area of the trapezoid object by using the
    // area method of the trapezoid class
    // and append it to the string holding the details of the
    // trapezoid
    builder.Append(String.Format("\nArea:\t{0}",
        trapezoid.area().ToString()));
    ...
}
```

21. 在注释 TODO: 在 TextBlock 控件中显示梯形的详细信息之后，添加一条语句，将 trapezoidStatistics 控件的 Text 属性设置为生成器对象构建的字符串。你的代码应类似于以下代码示例。

```
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    // TODO: Display the details of the trapezoid in the TextBlock
    control
    trapezoidStatistics.Text = builder.ToString();
}
```

22. 生成应用程序并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。

## 任务 6: 测试 Ruby 代码

1. 运行应用程序：

- 在“调试”菜单上，单击“启动但不调试”。

2. 在“动态语言互操作测试”窗口中，单击“Ruby 测试”选项卡。

3. 将 **顶点 A** 滑块设置为 75，将 **底边长度** 滑块设置为 200，将 **顶边长度** 滑块设置为 100，将 **高度** 滑块设置为 150，然后单击 **可视化**。

验证梯形的表示是否显示在窗口下半部分的画布中，并且梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

4. 尝试滑块控件的不同值，然后单击 **可视化**。如果你指定的值超出了 **Trapezoid** 类可以建模的梯形集合的范围，则应显示一个消息框以指示问题。此错误消息由 **Trapezoid** 类中的构造函数引发。DLR 捕获错误并将其转换为 .NET Framework **Exception** 对象。**Visualize_Click** 方法缓存此异常并在消息框中显示错误。

5. 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 练习 2: 从 Visual C# 应用程序使用 COM 组件

### 任务 1: 检查数据文件

1. 使用 Windows 资源管理器，移动到 E:\\Labfiles\\Lab 15 文件夹，然后验证该文件夹是否包含以下三个文本文件：

- 298K.txt
- 318K.txt
- 338K.txt

2. 使用记事本打开 298K.txt 文件：

- 在 Windows 资源管理器中，右键单击 298K.txt 文件，然后单击 **打开**。

此文件包含钢梁在 298 开尔文温度下受到各种压力的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力，以千牛（kN）为单位，以及梁的挠度，以毫米为单位。

3. 关闭记事本。

4. 使用记事本打开 318K.txt 文件。

此文件与 298K.txt 文件的格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力时停止。

5. 关闭记事本。

6. 使用记事本打开 338K.txt 文件。

此文件与其他两个文件类似。它包含在 338 开尔文温度下执行的挠度测试结果。测试在 800 kN 的力时停止。

7. 关闭记事本。

### 任务 2: 打开启动项目并检查 StressData 类型

1. 使用 Visual Studio，打开 E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph 文件夹中的 GenerateGraph 解决方案。

   a. 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
   b. 在“打开项目”对话框中，移动到 E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph 文件夹。
   c. 单击 GenerateGraph.sln，然后单击“打开”。

2. 打开 StressData.cs 文件。

- 在“解决方案资源管理器”中，双击 StressData.cs。

StressData 类型充当给定温度的应力数据的容器。它包含以下公共属性：

- Temperature。这是一个 short 值，用于记录测试的温度。
- Data。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化的字符串，列出对象中存储的应力测试数据。

### 任务 3: 检查 GraphWindow 测试工具

1. 打开 GraphWindow.xaml 文件：

- 在“解决方案资源管理器”中，双击 GraphWindow.xaml。

此窗口提供了一个简单的测试工具，用于从数据文件读取数据并调用 Microsoft Office Excel® 使用此数据生成图表。

当用户单击“获取数据”时，系统会提示其加载数据文件。文件被读入新的 StressData 对象，文件的内容显示在占据窗口主部分的 TreeView 控件中。用户可以多次单击“获取数据”并加载多个文件；它们都将被读取并显示。StressData 对象存储在 GraphWindow 类中的私有字段所持有的 List 集合中，该字段名为 graphData。此代码已为你编写。

当用户单击“图表”时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将被传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

2. 打开 GraphWindow.xaml.cs 代码文件：

- 在“解决方案资源管理器”中，展开 GraphWindow.xaml，然后双击 GraphWindow.xaml.cs。

3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取和解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项目显示在窗口的 TreeView 控件中。

此方法也已完成。

5. 找到 getData_Click 方法。

当用户单击“获取数据”按钮时，此方法运行。它使用 OpenFileDialog 对象提示用户输入数据文件的名称，然后将文件名连同一个新的 StressData 对象一起传递给 populateFromFile 方法。然后它将已填充的 StressData 对象添加到 graphData 集合中，然后调用 displayData 方法将数据添加到窗口的 TreeView 控件中。

6. 找到 generateGraph_Click 方法。

当用户单击“生成”按钮时，此方法运行。它提示用户输入要创建的 Office Excel 工作簿的名称。然后它将创建这个新工作簿，并将 generateData 集合中的数据复制到该工作簿中的工作表，然后生成图表。

此方法未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

### 任务 4: 将数据复制到 Office Excel 工作表

1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。这是实现 Office Excel 对象模型的 COM 对象库：

- 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。
- 在“添加引用”对话框中，单击 COM 选项卡。
- 在 COM 组件列表中，向下滚动并单击 Microsoft Excel 12.0 对象库，然后单击“确定”。

2. 审查任务列表：

   a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

3. 在任务列表中，找到 TODO: 添加 Microsoft.Office.Interop.Excel 命名空间任务，然后双击此任务。此任务位于 GraphWindow.xaml.cs 文件的顶部附近。

4. 将 Microsoft.Office.Interop.Excel 命名空间带入作用域，并为其指定别名 Excel。此别名可帮助你区分此命名空间中的项目并避免名称冲突，而无需在不明确的对象引用中指定完整的命名空间。

你的代码应类似于以下代码示例。

```
// TODO: Add the Microsoft.Office.Interop.Excel namespace.
using Excel = Microsoft.Office.Interop.Excel;
```

5. 找到 transferDataToExcelSheet 方法。





generateGraph_Click 方法将调用此方法。它采用三个参数：

- 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是对您将把数据复制到的 Office Excel 工作表的引用。
- 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。您将使用此对象指示工作表中包含复制后数据的区域。
- 一个名为 excelData 的 List<StressData> 对象。这是包含您将复制到 Office Excel 工作表的数据的 StressData 对象的集合。

如果此方法成功将数据复制到 Office Excel 工作表，则返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释 TODO: Copy the data for the applied stresses to the first column in the worksheet 之后，添加执行以下任务的代码：

  - a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。
  - b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。
  - c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格的值设置为文本 "Applied Stress"。

  > Hint: 您可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性的行为类似于二维数组。

  - d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象中的键。

  > Hint: 请记住，StressData 对象包含名为 Data 的 Dictionary 属性，字典中的键值是测试的应力（100、200、300，最高可达 1,500 kN）。您可以使用 Dictionary 对象的 Keys 属性获取可遍历的键集合。

  - e. 在 foreach 循环体中，递增 rowNum 变量，并将找到的每个键的值存储在 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

  您的代码应类似于以下代码示例。

```csharp
private bool transferDataToExcelSheet(Excel.Worksheet excelWS,
    out Excel.Range dataRange, List<StressData> excelData)
{
    try
    {
        // TODO: Copy the data for the applied stresses to the first
        column in the worksheet.
        // // This should be a list of values: 100, 200, 300, ..., 1500
        // // Each set of data in the list in the graphData object uses
        // the same set of stresses.
        int rowNum = 1;
        int colNum = 1;
        excelWS.Cells[rowNum, colNum] = "Applied Stress";
        foreach (short appliedStress in excelData[0].Data.Keys)
        {
            rowNum++;
            excelWS.Cells[rowNum, colNum] = appliedStress;
        }
        ...
    }
}
```

- 7. 找到注释 TODO: Give each column a header that specifies the temperature。

  此注释位于遍历 excelData 集合中每个项的 foreach 循环中。这些项是 StressData 对象，每个 StressData 对象包含给定温度的测试数据。完成后，此 foreach 循环中的代码将把每个 StressData 对象的数据复制到 excelWS 工作表对象中的新列，并且每个列都将有一个指定温度的标题。

  - a. 递增 colNum 变量，使其引用工作表中的下一列。
  - b. 将 rowNum 变量设置为 1。
  - c. 从 deflectionData StressData 对象中检索温度，将其格式化为末尾附加字母 "K"（表示开尔文）的字符串，并将此字符串存储在 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

  您的代码应类似于以下代码示例。

```csharp
foreach (StressData deflectionData in excelData)
{
    // TODO: Give each column a header that specifies the temperature.
    colNum++;
    rowNum = 1;
    excelWS.Cells[rowNum, colNum] = String.Format("{0}K",
        deflectionData.Temperature);
    ...
}
```

- 9. 找到注释 TODO: Only copy the deflection value if it is not null。

  此注释位于遍历 StressData 对象中每个值的嵌套 foreach 循环中。请记住，并非所有应力都有挠度值。在这种情况下，StressData 对象中的数据为 null。if 语句检测当前挠度值是否为 null。

- 10. 在注释之后，在 if 语句体中，添加执行以下任务的代码：

  - a. 递增 rowNum 变量，使其引用工作表中的下一行。
  - b. 将包含挠度数据的 deflection 变量的值复制到 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

  您的代码应类似于以下代码示例。

```csharp
// Copy the deflection data to this column in the worksheet
foreach (short? deflection in deflectionData.Data.Values)
{
    // TODO: Only copy the deflection value if it is not null
    if (deflection != null)
    {
        rowNum++;
        excelWS.Cells[rowNum, colNum] = deflection;
    }
}
```

- 11. 找到注释 TODO: Specify the range of cells in the spreadsheet containing the data in the dataRange variable。

  此注释位于所有 foreach 循环完成且所有数据已复制到工作表之后。

- 12. 在注释之后，添加一条语句，用包含已填充单元格集合的信息填充 dataRange 变量。

  > Hint 您可以通过查询 Office Excel 工作表的 UsedRange 属性来确定填充区域的边界。此属性返回一个 Excel.Range 对象。

  您的代码应类似于以下代码示例。

```csharp
// TODO: Specify the range of cells in the spreadsheet containing the
// data in the dataRange variable.
dataRange = excelWS.UsedRange;
...
```

- 13. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 5: 生成 Office Excel 图表

- 1. 找到 generateExcelChart 方法。

  generateGraph_Click 方法将在数据复制到 Office Excel 工作表后调用此方法。它采用三个参数：

  - 一个名为 fileName 的 string 对象。创建图表后，该方法将使用此文件名将 Office Excel 工作簿保存到文件。
  - 一个名为 excelWB 的 Excel.Workbook 对象。这是对包含用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。
  - 一个名为 dataRange 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含用于图表的数据的位置。

- 2. 在 generateExcelChart 方法中，在注释 TODO: Generate a line graph based on the data in the dataRange range 之后，添加执行以下任务的代码：

  - a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

    > Hint 您可以使用 Office Excel 工作簿对象的 Charts 属性的 Add 方法创建新图表。Add 方法不采用参数，并返回对图表对象的引用。

  - b. 调用图表对象的 ChartWizard 方法生成图表。下表列出了您应指定的参数。

    | 参数名称 | 值 |
    | :--- | :--- |
    | Title | "Applied Stress (kN) versus Deflection (mm)" |
    | Source | dataRange |
    | Gallery | Excel.XlChartType.xlLine |
    | PlotBy | Excel.XlRowCol.xlColumns |
    | CategoryLabels | 1 |
    | SeriesLabels | 1 |
    | ValueTitle | "Deflection" |
    | CategoryTitle | "Applied Stress" |

    您的代码应类似于以下代码示例。

```csharp
private static void generateExcelChart(string fileName, Excel.Workbook excelWB, Excel.Range dataRange)
{
    // TODO: Generate a line graph based on the data in the dataRange range.
    Excel.Chart chartExcel = excelWB.Charts.Add();
    Excel.ChartWizard(
        Title: "Applied Stress (kN) versus Deflection (mm)",
        Source: dataRange,
        Gallery: Excel.XlChartType.xlLine,
        PlotBy: Excel.XlRowCol.xlColumns,
        CategoryLabels: 1, ValueTitle: "Deflection",
        SeriesLabels: 1, CategoryTitle: "Applied Stress");
    ...
}
```

- 3. 在注释 TODO: Save the Excel workbook 之后，添加一条语句，使用 fileName 参数中的值保存 Office Excel 工作簿。

  > Hint: 使用 Office Excel Workbook 对象的 SaveAs 方法保存工作簿。此方法采用名为 Filename 的参数，用于指定要使用的文件名。

  您的代码应类似于以下代码示例。





```csharp
private static void generateExcelChart(string fileName, Excel.Workbook excelWB, Excel.Range dataRange)
{
    ...
    // TODO: Save the Excel workbook
    excelWB.SaveAs(Filename: fileName);
}
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

## 任务 6：完成测试框架

- 1. 返回到 generateGraph_Click 方法。
- 2. 在注释 TODO: 如果用户指定有效的文件名，启动 Excel 并创建新工作簿和工作表以保存数据，之后，添加代码以执行以下任务：
- a. 创建一个名为 excelApp 的新 Excel.Application 对象。
- b. 通过将 excelApp 对象的 Visible 属性设置为 true，使应用程序在用户的桌面上可见。（默认情况下，Office Excel 将在后台运行。）
- c. 将 excelApp 对象的 AlertBeforeOverwriting 属性设置为 false。这可确保 SaveAs 方法始终保存工作簿。
- d. 将 excelApp 对象的 DisplayAlerts 属性设置为 false。
- e. 创建一个新工作簿，并将对该工作簿的引用存储在名为 excelWB 的 Excel.Workbook 变量中。

提示：可以通过使用 Excel.Application 对象的 Workbooks 属性的 Add 方法来创建新工作簿。该方法不采用任何参数，并返回对新工作簿的引用。

- f. 创建一个名为 excelWS、类型为 Excel.Worksheet 的变量，并将其设置为新工作簿中的活动工作表。

提示：可以通过使用 ActiveSheet 属性来获取 Office Excel 工作簿中活动工作表的引用。

你的代码应类似于以下代码示例。

```
if (saveDialog.ShowDialog().Value)
{
    // TODO: If the user specifies a valid file name, start Excel
    // and create a new workbook and worksheet to hold the data

    excelApp = new Excel.Application();
    excelApp.Visible = true;
    excelApp.AlertBeforeOverwriting = false;
    excelApp.DisplayAlerts = false;
    Excel.Workbook excelWB = excelApp.Workbooks.Add();
    Excel.Worksheet excelWS = excelWB.ActiveSheet;
    ...
}
```

- 3. 在注释 TODO: 将 graphData 变量中的数据复制到新工作表并生成图表，之后，添加代码以执行以下任务：

- a. 创建一个名为 dataRange 的 Excel.Range 对象，并将其初始化为 null。

- b. 调用 transferDataToExcelSheet 方法，并将 excelWS 对象、dataRange 对象和 graphData 变量作为参数传递。请注意，dataRange 对象应为输出参数。

- c. 如果 transferDataToExcelSheet 方法返回的值为 true，则调用 generateExcelChart 方法。传递 SaveDialog 对象的 FileName 属性、excelWB 对象和 dataRange 对象作为参数。

你的代码应类似于以下代码示例。

```
if (saveDialog.ShowDialog().Value)
{
    ...
    // TODO: Copy the data from the graphData variable to the new
    // worksheet and generate a graph
    // The dataRange variable specifies the cells on the worksheet
    // that hold the data
    Excel.Range dataRange = null;
    if (transferDataToExcelSheet(excelWS, out dataRange,
        this.graphData))
    {
        generateExcelChart(saveDialog.FileName, excelWB, dataRange);
    }
}
}
```

- 4. 在 generateGraph_Click 方法的末尾，在 finally 块中，在注释 TODO: 关闭 Excel 并释放任何资源，之后，添加代码以检查 excelApp 变量是否为 null；如果不是，则关闭 Office Excel 应用程序。

提示：使用 Excel.Application 对象的 Quit 方法来关闭 Office Excel。

你的代码应类似于以下代码示例。

```
finally
{
    // TODO: Close Excel and release any resources
    // if (excelApp != null)
    {
        excelApp.Quit();
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

## 任务 7：测试应用程序

- 1. 在调试模式下启动应用程序：
  - 在“调试”菜单上，单击“开始调试”
- 2. 在“图表数据”窗口中，单击“获取数据”。
- 3. 在“图表数据”对话框中，单击 298K.txt 文件，然后单击“打开”。
- 4. 在“图表数据”窗口中，在树视图中，展开“温度: 298K”节点。验证数据是否已正确加载。
- 5. 重复步骤 2、3 和 4，并加载 318K.txt 和 338K.txt 文件中的数据。验证树视图是否列出所有三个文件的数据。

注意：displayData 方法对于任何缺失的偏转数据均显示值 –1。

- 6. 单击“图表”。

- 7. 在“图表数据”对话框中，接受要生成的 Office Excel 工作簿的默认文件名 StressData.xlsx，然后单击“保存”。

您将看到 Office Excel 开始运行，并且您的数据被复制到新工作表中。您还将简要地看到生成的图表，然后工作簿被保存且 Office Excel 关闭。

- 8. 使用 Windows 资源管理器，移动到 E:\\Labfiles\\Lab 15 文件夹。验证该文件夹是否包含 Office Excel 工作簿 StressData.xlsx。

- 9. 双击 StressData.xlsx 文件以启动 Office Excel 并打开工作簿。

工作簿应包含一个图表，该图表使用您指定的数据和设置显示应力测试结果。

- 10. 在 Office Excel 中，单击 Sheet1 选项卡。

这是您的代码生成的工作表。第一列包含应用的应力值，其余三列包含在三个温度下记录的挠度值。

- 11. 关闭 Office Excel。

- 12. 关闭“图表数据”窗口。

- 13. 关闭 Visual Studio：
  - 在“文件”菜单上，单击“退出”。


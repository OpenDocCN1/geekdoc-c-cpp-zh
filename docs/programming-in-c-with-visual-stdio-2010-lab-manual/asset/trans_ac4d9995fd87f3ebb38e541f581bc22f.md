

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


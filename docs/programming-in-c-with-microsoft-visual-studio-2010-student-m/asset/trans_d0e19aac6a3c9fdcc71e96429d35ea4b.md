
此项目是练习 1 中 SimpleEditor 项目的完成版本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\\Labs\\Files\\Lab 5\\Ex2\\Starter 文件夹，单击 SimpleEditor.sln，然后单击“打开”。

## 任务 2：向 TextFileOperations 类添加用于筛选 XML 字符的新方法

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 在 TextFileOperations 类中实现新方法”任务。双击此任务。
  此任务位于 TextFileOperations 类中。

- 3. 删除注释，然后添加一个名为 ReadAndFilterTextFileContents 的新公共静态方法。该方法应接受名为 fileName 的字符串参数，并返回一个字符串。
  你的代码应类似于以下代码示例。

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
...
public static string ReadAndFilterTextFileContents(string fileName)
{
    StringBuilder fileContents = new StringBuilder();
    int charCode;
}
...
```

- 5. 添加一条语句，使用 fileName 参数实例化名为 fileReader 的 StreamReader 对象。

你的代码应类似于以下代码示例。

```
...
{
    StringBuilder fileContents = new StringBuilder();
    int charCode;
    StreamReader fileReader = new StreamReader(fileName);
}
...
```

- 6. 添加一个 while 语句，读取 StreamReader 对象中的每个字符，直到到达文件末尾。

提示 使用 StreamReader 类的 Read 方法从流中读取下一个字符。如果没有更多数据，此方法返回 -1。

你的代码应类似于以下代码示例。

```
...
    StreamReader fileReader = new StreamReader(fileName);
    while ((charCode = fileReader.Read()) != -1)
    {
    }
...
```

- 7. 在 while 块中，添加一个计算 charCode 变量的 switch 语句。

在 switch 语句中，为下表中的每个字符添加 case 语句。在每个语句中，将表中显示的替代表示形式追加到 fileContent StringBuilder 对象。

| charCode | 标准表示形式 | 替代表示形式 |
|---|---|---|
| 34 | " (直引号) | &quot; |
| 38 | & (和符号) | &amp; |
| 39 | ' (撇号) | &apos; |
| 60 | < (小于号) | &lt; |
| 62 | > (大于号) | &gt; |

你的代码应类似于以下代码示例。

```
... while ((charCode = fileReader.Read()) != -1)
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

- 8. 添加一个 default case 语句，将从流中读取的实际字符追加到 fileContent StringBuilder 对象。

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

- 9. 在方法末尾，将 fileContent StringBuilder 对象的内容作为字符串返回。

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

  - • 在“生成”菜单上，单击“生成解决方案”。

## 任务 3：更新用户界面以调用新方法

- 1. 在任务列表中，找到“TODO - 更新 UI 以使用新方法”任务。双击此任务。

此任务位于 MainWindow.xaml.cs 类的 OpenButton_Click 方法中。

- 2. 删除注释，然后修改调用 TextFileOperations.ReadTextFileContents 方法的代码行，改为调用 TextFileOperations.ReadAndFilterTextFileContents 方法。将 fileName 字段作为参数传递，然后将结果保存在 editor TextBox 控件的 Text 属性中。你的代码应类似于以下代码示例。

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

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

- 4. 不调试启动应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 5. 在 MainWindow 窗口中，单击“打开”。

- 6. 在“打开”对话框中，移到 E:\Labfiles\Lab 5\Ex2\Starter 文件夹，单击 Commands.txt，然后单击“打开”。

- 7. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在 editor TextBox 控件中。

```
Move x, 10
Move y, 20
If x &lt; y Add x, y
If x &gt; y &amp;&amp; x &lt;&lt; 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。请注意，<、> 和 & 字符已被替换为文本 &lt;、&gt; 和 &amp;。

- 8. 关闭 MainWindow 窗口并返回到 Visual Studio。

## 任务 4：实现测试用例

- 1. 在任务列表中，找到“TODO - 完成单元测试”任务。双击此任务。

此任务位于 TextFileOperationsTest 类中。

- 2. 检查 ReadAndFilterTextFileContentsTest 方法，然后取消注释被注释的行。

此方法创建三个字符串：

- a. filename 字符串包含预写文件的路径，该文件包含特定内容。

- b. expected 字符串包含预写文件的内容，包括格式和转义字符。

- c. actual 字符串通过调用你刚刚实现的 ReadAndFilterTextFileContents 方法进行初始化。

测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同。

此方法已完成，无需进一步操作：

- • 取消注释第四行代码，以使该方法能够调用 FileEditor.TextFileOperations.ReadAndFilterTextFileContents 方法。

- 3. 运行解决方案中的所有测试，并验证所有测试是否正确执行：

  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否均已通过。

## 创建新类型

## 实验 6：创建新类型

### 练习 1：使用枚举指定域

### 任务 1：打开 Enumerations 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 打开 E:\\Labfiles\\Lab 6\\Ex1\\Starter 文件夹中的 Enumerations 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\\Labfiles\\Lab 6\\Ex1\\Starter 文件夹，单击 Enumerations.sln，然后单击“打开”。

### 任务 2：向 StressTest 命名空间添加枚举

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 找到“TODO - 实现 Material、CrossSection 和 TestResult 枚举”任务，然后双击此任务。此任务位于 StressTestType.cs 文件中。

- 3. 在 StressTest 命名空间中，定义一个名为 Material 的新枚举。该枚举应具有以下值：
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete


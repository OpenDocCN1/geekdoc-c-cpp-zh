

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


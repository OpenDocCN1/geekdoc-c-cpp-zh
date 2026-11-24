
此文件与其他两个文件类似。它包含在 338 Kelvin 温度下进行的挠度测试结果。测试在 800 kN 的力下停止。

- 7. 关闭记事本。

## 任务 2：打开启动项目并检查 StressData 类型

- 1. 使用 Visual Studio，打开 E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph 文件夹中的 GenerateGraph 解决方案。

- 2. 打开 StressData.cs 文件。

StressData 类型充当给定温度的应力数据容器。它包含以下公共属性：

- Temperature。这是一个 short 值，用于记录测试的温度。

- Data。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化的字符串，列出对象中存储的应力测试数据。

## 任务 3：检查 GraphWindow 测试工具

- 1. 打开 GraphWindow.xaml 文件。

此窗口提供一个简单的测试工具，用于从数据文件读取数据并调用 Office Excel 使用这些数据生成图表。

当用户单击“获取数据”时，系统会提示其选择要加载的数据文件。文件将读入新的 StressData 对象中，文件内容将显示在占据窗口主体部分的 TreeView 控件中。用户可以多次单击“获取数据”并加载多个文件；所有文件都将被读取并显示。StressData 对象存储在 GraphWindow 类的私有字段中保存的 List 集合中，该字段名为 graphData。此代码已为你编写。

当用户单击“生成图表”时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

- 2. 打开 GraphWindow.xaml.cs 代码文件。

- 3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取并解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

- 4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项显示在窗口的 TreeView 控件中。

此方法也已完成。

- 5. 找到 getData_Click 方法。

当用户单击“获取数据”按钮时，此方法将运行。它使用 OpenFileDialog 对象提示用户输入数据文件名，然后将文件名连同一个新的 StressData 对象传递给 populateFromFile 方法。随后，它将已填充的 StressData 对象添加到 graphData 集合中，然后再调用 displayData 方法将数据添加到窗口的 TreeView 控件中。

此方法已完成。

- 6. 找到 generateGraph_Click 方法。

当用户单击“生成”按钮时，此方法将运行。它提示用户输入要创建的 Office Excel 工作簿名称。然后，它将创建此新工作簿，并将 graphData 集合中的数据复制到该工作簿中的一个工作表，之后生成图表。

此方法未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

## 任务 4：将数据复制到 Office Excel 工作表

- 1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。
  这是实现 Office Excel 对象模型的 COM 对象库。

- 2. 查看任务列表。

- 3. 在任务列表中，找到“TODO: 添加 Microsoft.Office.Interop.Excel 命名空间”任务，然后双击此任务。此任务位于 GraphWindow.xaml.cs 文件的顶部附近。

- 4. 将 Microsoft.Office.Interop.Excel 命名空间引入作用域，并为其指定别名 Excel。此别名可帮助你区分该命名空间中的项目并避免名称冲突，而无需在不明确的对象引用中指定完整的命名空间。

- 5. 找到 transferDataToExcelSheet 方法。

generateGraph_Click 方法将调用此方法。它采用三个参数：

- 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是你将复制数据到的 Office Excel 工作表的引用。

- 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。你将使用此对象指示工作表中包含数据的区域（在数据复制后）。

- 一个名为 excelData 的 List<StressData> 对象。这是一组 StressData 对象，包含你将复制到 Office Excel 工作表的数据。

如果成功将数据复制到 Office Excel 工作表，则此方法返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释“TODO: 将应用应力的数据复制到工作表的第一列中”之后，添加执行以下任务的代码：

  - a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。

  - b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。

  - c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格值设置为文本“应用应力”。

    > 提示：你可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性类似于二维数组。

  - d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象中的键。

    提示：请记住，**StressData** 对象包含名为 **Data** 的 **Dictionary** 属性，该字典中的键值是测试的应用应力（100、200、300，最高可达 1,500 kN）。你可以使用 **Dictionary** 对象的 **Keys** 属性来获取可遍历的键集合。

  - e. 在 **foreach** 循环体中，递增 rowNum 变量，并将找到的每个键的值存储在 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 7. 找到注释“TODO: 为每个列指定温度的标题”。此注释位于遍历 **excelData** 集合中每个项的 **foreach** 循环中。这些项是 **StressData** 对象，每个 **StressData** 对象包含给定温度的测试数据。完成后，此 **foreach** 循环中的代码将把每个 **StressData** 对象的数据复制到 **excelWS** 工作表对象中的新列，并且每个列都将有一个指定温度的标题。

- 8. 在注释之后，添加执行以下任务的代码：a. 递增 colNum 变量，使其引用工作表中的下一列。b. 将 rowNum 变量设置为 1。c. 从 **deflectionData StressData** 对象中检索温度，将其格式化为末尾附加字母“K”（表示开尔文）的字符串，并将此字符串存储在 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 9. 找到注释“TODO: 仅当挠度值不为 null 时才复制该值”。此注释位于遍历 **StressData** 对象中每个值的嵌套 **foreach** 循环中。请记住，并非所有应力都有挠度值。在这种情况下，**StressData** 对象中的数据为 null。**if** 语句检测当前挠度值是否为 null。

- 10. 在注释之后，添加执行以下任务的代码：a. 递增 rowNum 变量，使其引用工作表中的下一行。b. 将包含挠度数据的 deflection 变量的值复制到 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 11. 找到注释“TODO: 在 dataRange 变量中指定电子表格中包含数据的单元格范围”。

此注释位于所有 foreach 循环完成且所有数据已复制到工作表之后。

- 12. 在注释之后，添加一条语句，使用已填充单元格集合的相关信息填充 dataRange 变量。

  **提示：** 你可以通过查询 **UsedRange** 属性来确定 Office Excel 工作表中填充区域的边界。此属性返回一个 **Excel.Range** 对象。

- 13. 生成解决方案并更正任何错误。

## 任务 5：生成 Office Excel 图表

- 1. 找到 generateExcelChart 方法。

generateGraph_Click 方法将在数据复制到 Office Excel 工作表后调用此方法。它采用三个参数：

- 一个名为 **fileName** 的 string 对象。创建图表后，该方法将使用此文件名将 Office Excel 工作簿保存到文件。

- 一个名为 **excelWB** 的 Excel.Workbook 对象。这是对包含要用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。

- 一个名为 **dataRange** 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含要用于图表的数据的位置。

- 2. 在 generateExcelChart 方法中，在注释“TODO: 根据 dataRange 范围中的数据生成折线图”之后，添加执行以下任务的代码：

  - a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

    **提示：** 你可以通过使用 Office Excel 工作簿对象的 **Charts** 属性的 **Add** 方法来创建新图表。**Add** 方法不采用任何参数，并返回对图表对象的引用。

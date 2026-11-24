
避免名称冲突，无需在模糊的对象引用中指定完整的命名空间。

你的代码应类似于以下代码示例。

```
// TODO: Add the Microsoft.Office.Interop.Excel namespace.
using Excel = Microsoft.Office.Interop.Excel;
```

- 5. 找到 transferDataToExcelSheet 方法。

generateGraph_Click 方法将调用此方法。它接受三个参数：

  - • 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是你将数据复制到的 Office Excel 工作表的引用。

  - • 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。你将使用此对象指示工作表中包含复制后数据的区域。

  - • 一个名为 excelData 的 List<StressData> 对象。这是一个包含 StressData 对象的集合，这些对象包含你将复制到 Office Excel 工作表的数据。

如果该方法成功将数据复制到 Office Excel 工作表，则返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释 TODO: Copy the data for the applied stresses to the first column in the worksheet 之后，添加执行以下任务的代码：

  - a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。

  - b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。

  - c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格值设置为文本 "Applied Stress"。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_874_0.png)

提示：你可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性的行为类似于二维数组。

  - d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象的键。

提示：请记住，**StressData** 对象包含一个名为 **Data** 的 **Dictionary** 属性，该字典中的键值是测试的应用应力（100、200、300，最高可达 1,500 kN）。你可以使用 **Dictionary** 对象的 **Keys** 属性来获取可遍历的键集合。

  - e. 在 **foreach** 循环体中，递增 **rowNum** 变量，并将找到的每个键的值存储在 **excelWS** 工作表对象中位置 **rowNum**、**colNum** 处的单元格中。

你的代码应类似于以下代码示例。

```
private bool transferDataToExcelSheet(Excel.Worksheet excelWS,
    out Excel.Range dataRange, List<StressData> excelData)
{
    try
    {
        // TODO: Copy the data for the applied stresses to the first
        // column in the worksheet.
        // This should be a list of values: 100, 200, 300, ... 1500
        // Each set of data in the list in the graphData object uses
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

此注释位于遍历 **excelData** 集合中每个项的 **foreach** 循环中。这些项是 **StressData** 对象，每个 **StressData** 对象包含给定温度的测试数据。完成后，此 **foreach** 循环中的代码将把每个 **StressData** 对象的数据复制到 **excelWS** 工作表对象的新列中，并且每个列都将有一个指定温度的标题。

- 8. 在注释之后，添加执行以下任务的代码：

  - a. 递增 **colNum** 变量，使其引用工作表中的下一列。

  - b. 将 rowNum 变量设置为 1。

  - c. 从 deflectionData StressData 对象中检索温度，将其格式化为末尾附加字母“K”（表示开尔文）的字符串，并将此字符串存储在 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

你的代码应类似于以下代码示例。

```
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

  - b. 将 deflection 变量（包含挠度数据）的值复制到 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

你的代码应类似于以下代码示例。

```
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

- 12. 在注释之后，添加一条语句，使用已填充单元格集的相关信息填充 dataRange 变量。

提示：你可以通过查询 UsedRange 属性来确定 Office Excel 工作表中填充区域的边界。此属性返回一个 Excel.Range 对象。

你的代码应类似于以下代码示例。

```
...
// TODO: Specify the range of cells in the spreadsheet containing the
data in the dataRange variable.
dataRange = excelWS.UsedRange;
...
```

- 13. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。

## 任务 5：生成 Office Excel 图表

- 1. 找到 generateExcelChart 方法。

generateGraph_Click 方法将在数据复制到 Office Excel 工作表后调用此方法。它接受三个参数：

  - 一个名为 fileName 的 string 对象。创建图表后，该方法将使用此文件名将 Excel 工作簿保存到文件。

  - 一个名为 excelWB 的 Excel.Workbook 对象。这是对包含用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。

  - 一个名为 dataRange 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含用于图表的数据的位置。

- 2. 在 generateExcelChart 方法中，在注释 TODO: Generate a line graph based on the data in the dataRange range 之后，添加执行以下任务的代码：

  - a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

> 提示：你可以通过使用 Office Excel 工作簿对象的 **Charts** 属性的 **Add** 方法来创建新图表。**Add** 方法不接受任何参数，并返回对图表对象的引用。

  - b. 调用图表对象的 ChartWizard 方法来生成图表。下表列出了你应指定的参数。

| 参数名称 | 值 |
| :--- | :--- |
| 标题 | "Applied Stress (kN) versus Deflection (mm)" |
| 源 | dataRange |
| 图库 | Excel.XlChartType.xlLine |
| 按 | Excel.XlRowCol.xlColumns |
| 类别标签 | 1 |
| 系列标签 | 1 |
| 值标题 | "Deflection" |
| 类别标题 | "Applied Stress" |

你的代码应类似于以下代码示例。

```
```csharp
private static void generateExcelChart(string fileName, Excel.Workbook excelWB, Excel.Range dataRange)
{
    // TODO: Generate a line graph based on the data in the dataRange range.
    Excel.Chart excelChart = excelWB.Charts.Add();
    excelChart.ChartWizard(
        Title: "Applied Stress (kN) versus Deflection (mm)",
        Source: dataRange, Gallery: Excel.XlChartType.xlLine,
        PlotBy: Excel.XlRowCol.xlColumns, CategoryLabels: 1,
        SeriesLabels: 1, ValueTitle: "Deflection",
        CategoryTitle: "Applied Stress");
    ...
}
```
```


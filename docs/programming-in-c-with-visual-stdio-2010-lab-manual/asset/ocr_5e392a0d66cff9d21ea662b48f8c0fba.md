You code should resemble the following code example.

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

+   3. After the comment TODO: Copy the data from the graphData variable to the new worksheet and generate a graph, add code to perform the following tasks:

+   a. Create an Excel.Range object called dataRange and initialize it to null.

+   b. Call the transferDataToExcelSheet method, and pass the excelWS object, the dataRange object, and the graphData variable as parameters. Note that the dataRange object should be an output parameter.

+   c. If the value that the transferDataToExcelSheet method returns is true, call the generateExcelChart method. Pass the FileName property of the SaveDialog object, the excelWB object, and the dataRange object as parameters.

Your code should resemble the following code example.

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
```
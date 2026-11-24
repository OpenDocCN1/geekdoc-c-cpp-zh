11. Locate the comment TODO: Specify the range of cells in the spreadsheet containing the data in the dataRange variable.

This comment is located after all of the foreach loops have completed and all of the data has been copied to the worksheet.

12. After the comment, add a statement that populates the dataRange variable with information about the set of cells that have been filled.

Hint: You can determine the boundaries of the filled area of an Office Excel worksheet by querying the UsedRange property. This property returns an Excel.Range object.

13. Build the solution and correct any errors.

# Task 5: Generate an Office Excel graph

1. Locate the generateExcelChart method.

The generateGraph_Click method will call this method after the data has been copied to the Office Excel worksheet. It takes three parameters:

+   • A string object called fileName. When the graph has been created, the method will save the Office Excel workbook to a file by using this file name.

+   • An Excel.Workbook object called excelWB. This is a reference to the Office Excel workbook containing the Office Excel worksheet that contains the data to use for the graph.

+   • An Excel.Range object called dataRange. This range specifies the location in the Office Excel worksheet that contains the data to use for the graph.

2. In the generateExcelChart method, after the comment TODO: Generate a line graph based on the data in the dataRange range, add code that performs the following tasks:

a. Add a new chart object to the Office Excel workbook, and store a reference to this chart object in an Excel.Chart variable called excelChart.

Hint: You can create a new chart by using the Add method of the Charts property of an Office Excel workbook object. The Add method takes no parameters and returns a reference to the chart object.

- 11. Locate the comment TODO: Specify the range of cells in the spreadsheet containing the data in the dataRange variable.

  This comment is located after all of the foreach loops have completed and all of the data has been copied to the worksheet.

- 12. After the comment, add a statement that populates the dataRange variable with information about the set of cells that have been filled.

  Hint: You can determine the boundaries of the filled area of an Office Excel worksheet by querying the UsedRange property. This property returns an Excel.Range object.

- 13. Build the solution and correct any errors.

## Task 5: Generate an Office Excel graph

1. Locate the generateExcelChart method.

The generateGraph_Click method will call this method after the data has been copied to the Office Excel worksheet. It takes three parameters:

- A string object called fileName. When the graph has been created, the method will save the Office Excel workbook to a file by using this file name.
- An Excel.Workbook object called excelWB. This is a reference to the Office Excel workbook containing the Office Excel worksheet that contains the data to use for the graph.
- An Excel.Range object called dataRange. This range specifies the location in the Office Excel worksheet that contains the data to use for the graph.

2. In the generateExcelChart method, after the comment TODO: Generate a line graph based on the data in the dataRange range, add code that performs the following tasks:

- a. Add a new chart object to the Office Excel workbook, and store a reference to this chart object in an Excel.Chart variable called excelChart.

  Hint: You can create a new chart by using the Add method of the Charts property of an Office Excel workbook object. The Add method takes no parameters and returns a reference to the chart object.

- b. Call the ChartWizard method of the chart object to generate the chart.

  The following table lists the parameters that you should specify.

  | Parameter name | Value |
  | :--- | :--- |
  | Title | "Applied Stress (kN) versus Deflection (mm)" |
  | Source | dataRange |
  | Gallery | Excel.XlChartType.xlLine |
  | PlotBy | Excel.XlRowCol.xlColumns |
  | CategoryLabels | 1 |
  | SeriesLabels | 1 |
  | ValueTitle | "Deflection" |
  | CategoryTitle | "Applied Stress" |

- 3. After the comment TODO: Save the Excel workbook, add a statement that saves the Office Excel workbook by using the value in the fileName parameter.

  Hint: Use the SaveAs method of the Office Excel Workbook object to save a workbook. This method takes a parameter called Filename that specifies the name of the file to use.

- 4. Build the solution and correct any errors.

## Task 6: Complete the test harness

- 1. Return to the generateGraph_Click method.

- 2. After the comment TODO: If the user specifies a valid file name, start Excel and create a new workbook and worksheet to hold the data, add code to perform the following tasks:

  - a. Create a new Excel Application object called excelApp.

  - b. Make the application visible on the user's desktop by setting the Visible property of the excelApp object to true. (By default, Office Excel will run in the background.)

  - c. Set the AlertBeforeOverwriting property of the excelApp object to false. This ensures that the SaveAs method always saves the worksheet.

  - d. Set the DisplayAlerts property of the excelApp object to false.

  - e. Create a new workbook, and store a reference to this workbook in an Excel.Workbook variable called excelWB.

    Hint: You can create a new workbook by using the Add method of the Workbooks property of an Excel.Application object. This method takes no parameters and returns a reference to the new workbook.

  - f. Create a variable called excelWS of type Excel.Worksheet and set it as the active worksheet in the new workbook.

    Hint: You can obtain a reference to the active worksheet in an Office Excel workbook by using the ActiveSheet property.

- 3. After the comment TODO: Copy the data from the graphData variable to the new worksheet and generate a graph, add code to perform the following tasks:

  - a. Create an Excel.Range object called dataRange and initialize it to null.

  - b. Call the transferDataToExcelSheet method, and pass the excelWS object, the dataRange object, and the graphData variable as parameters. Note that the dataRange object should be an output parameter.

  - c. If the value that the transferDataToExcelSheet method returns is true, call the generateExcelChart method. Pass the FileName property of the SaveDialog object, the excelWB object, and the dataRange object as parameters.

- 4. At the end of the generateGraph_Click method, in the finally block, after the comment TODO: Close Excel and release any resources, add code to check whether the excelApp variable is null; if it is not, close the Office Excel application.

  Hint: Use the Quit method of an Excel.Application object to close Office Excel.

- 5. Build the solution and correct any errors.

## Task 7: Test the application

- 1. Start the application in Debug mode.

- 2. In the Graphing Data window, click Get Data.

- 3. In the Graph Data dialog box, click the 298K.txt file, and then click Open.

- 4. In the Graphing Data window, in the tree view, expand the Temperature: 298K node. Verify that the data has been correctly loaded.

- 5. Repeat steps 2, 3, and 4 and load the data in the 318K.txt file and 338K.txt files. Verify that the tree view lists the data from all three files.

  Note: The displayData method displays the value –1 for any missing deflection data.

- 6. Click Graph.

- 7. In the Graph Data dialog box, accept the default file name, StressData.xlsx, for the name of the Office Excel workbook to be generated, and then click Save.

  You will see Office Excel start to run and your data copied across to a new worksheet. You will also briefly see the graph that is generated before the worksheet is saved and Office Excel closes.

- 8. Using Windows Explorer, move to the E:\Labfiles\Lab 15 folder. Verify that this folder contains the Office Excel workbook StressData.xlsx.

- 9. Double-click the StressData.xlsx file to start Office Excel and open the workbook.

  The workbook should contain a chart that displays the stress test results by using the data and settings that you specified.

- 10. In Office Excel, click the Sheet1 tab.

  This is the worksheet that your code generated. The first column contains the applied stress values, and the remaining three columns contain the deflections recorded at each of the three temperatures.

- 11. Close Office Excel.

- 12. Close the Graphing Data window.

- 13. Close Visual Studio.

## Module 1

## Lab Answer Key: Introducing C# and the .NET Framework

Contents:

- Exercise 1: Building a Simple Console Application 2
- Exercise 2: Building a WPF Application 8
- Exercise 3: Verifying the Application 14
- Exercise 4: Generating Documentation for an Application 18

## Lab 1: Introducing C# and the .NET Framework

## Exercise 1: Building a Simple Console Application

### Task 1: Create a new Console Application project

- 1. Log on to the 10266A-GEN-DEV machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft Visual Studio 2010:

  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Create a new console application project called ConsoleApplication in the E:\Labfiles\Lab 1\Ex1\Starter folder:

  - a. In Visual Studio, on the File menu, point to New, and then click Project.

  - b. In the New Project dialog box, in the Installed Templates pane, expand Visual C#, and then click Windows.

  - c. In the Templates pane, click Console Application.

  - d. Specify the following values for each of the properties in the dialog box, and then click OK:

    - Name: ConsoleApplication
    - Location: E:\Labfiles\Lab 1\Ex1\Starter
    - Solution name: ConsoleApplication
    - Create directory for solution: Select the check box.

### Task 2: Add code to read user input and write output to the console

- 1. In the Main method, add the statements shown in bold in the following code example, which read a line of text from the keyboard and store it in a string variable called line.

```
static void Main(string[] args)
{
```

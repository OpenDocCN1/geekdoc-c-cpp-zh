+   2. Open the GraphWindow.xaml.cs code file.

+   3. Locate the populateFromFile method.

This method uses a StreamReader object to read and parse the stress data from a file that is specified as a parameter, and it populates a StressData object that is also specified as a parameter.

This method is complete.

+   4. Locate the displayData method.

This method takes a populated StressData object and displays the items in this object in the TreeView control in the window.

This method is also complete.

+   5. Locate the getData_Click method.

This method runs when the user clicks the Get Data button. It uses an OpenFileDialog object to prompt the user for the name of a data file and then passes the file name together with a new StressData object to the populateFromFile method. It then adds the populated StressData object to the graphData collection before it calls the displayData method to add the data to the TreeView control in the window.

This method is complete.

+   6. Locate the generateGraph_Click method.

This method runs when the user clicks the Generate button. It prompts the user for the name of an Office Excel workbook to create. It will then create this new workbook and copy the data in the graphData collection into a worksheet in this workbook before it generates a graph.

This method is not complete. You will add the missing functionality and complete the transferDataToExcelSheet and generateExcelChart helper methods that this code will use.

# Task 4: Copy data to an Office Excel worksheet

+   1. Add a reference to the Microsoft Excel 12.0 Object Library to the application.
+   This is the COM object library that implements the Office Excel object model.

+   2. Review the task list.
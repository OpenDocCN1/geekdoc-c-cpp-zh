This method runs when the user clicks the Get Data button. It uses an OpenFileDialog object to prompt the user for the name of a data file and then passes the file name together with a new StressData object to the populateFromFile method. It then adds the populated StressData object to the graphData collection before it calls the displayData method to add the data to the TreeView control in the window. This method is complete.

+   6. Locate the generateGraph_Click method.
+   
+   This method runs when the user clicks the Generate button. It prompts the user for the name of an Office Excel workbook to create. It will then create this new workbook and copy the data in the graphData collection into a worksheet in this workbook before it generates a graph.
+   
+   This method is not complete. You will add the missing functionality and complete the transferDataToExcelSheet and generateExcelChart helper methods that this code will use.

# Task 4: Copy data to an Office Excel worksheet

+   1. Add a reference to the Microsoft Excel 12.0 Object Library to the application. This is the COM object library that implements the Office Excel object model:
+   
+   a. In Solution Explorer, right-click References, and then click Add Reference.
+   
+   b. In the Add Reference dialog box, click the COM tab.
+   
+   c. In the list of COM components, scroll down and click Microsoft Excel 12.0 Object Library, and then click OK.

+   2. Review the task list:
+   
+   a. If the task list is not already visible, on the View menu, click Task List.
+   
+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

+   3. In the task list, locate the TODO: Add the Microsoft.Office.Interop.Excel namespace task, and then double-click this task. This task is located near the top of the GraphWindow.xaml.cs file.

+   4. Bring the Microsoft.Office.Interop.Excel namespace into scope, and give it an alias of Excel. This alias helps you to distinguish items in this namespace and
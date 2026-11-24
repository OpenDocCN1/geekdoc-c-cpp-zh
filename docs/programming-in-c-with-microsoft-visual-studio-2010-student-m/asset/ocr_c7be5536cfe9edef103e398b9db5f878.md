avoid name clashes without having to specify the full namespace in ambiguous object references.

Your code should resemble the following code example.

```
// TODO: Add the Microsoft.Office.Interop.Excel namespace.
using Excel = Microsoft.Office.Interop.Excel;
```

+   5. Locate the transferDataToExcelSheet method.

The generateGraph_Click method will call this method. It takes three parameters:

+   • An Excel.Worksheet object called excelWS. This object is a reference to the Office Excel worksheet that you will copy the data to.

+   • An Excel.Range object called dataRange. This is an output parameter. You will use this object to indicate the area of the worksheet that contains the data after it has been copied.

+   • A List<StressData> object called excelData. This is a collection of StressData objects that contain the data that you will copy to the Office Excel worksheet.

This method returns true if it successfully copies the data to the Office Excel worksheet and false if an exception occurs.

+   6. In the transferDataToExcelSheet method, after the comment TODO: Copy the data for the applied stresses to the first column in the worksheet, add code that performs the following tasks:

+   a. Declare an integer variable called rowNum and initialize it to 1.

+   b. Declare an integer variable called colNum and initialize it to 1.

+   c. Set the value of the cell at location rowNum, colNum in the excelWS worksheet object to the text "Applied Stress".

![](bbox=[0.15, 0.72, 0.2, 0.75])

Hint: You can use the Cells property to read and write a cell in an Excel worksheet object. This property acts like a two-dimensional array.

+   d. Use a foreach loop to iterate through the keys in the first StressData object in the excelData collection.
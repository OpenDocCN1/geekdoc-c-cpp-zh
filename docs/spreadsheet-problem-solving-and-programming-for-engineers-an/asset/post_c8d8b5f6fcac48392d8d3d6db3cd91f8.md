
When you save an Excel workbook that has associated VBA code, you cannot use the .xlsx file extension, rather the .xlsm extension. Using the Save As command (F12) from the Excel environment, select the Save as type: field as Excel Macro-Enabled Workbook (*.xlsm).

## 9.4 USING THE MACRO RECORDER AS A CODE DETECTIVE

The VBA language has many commands, keywords, and features. It is not possible to study and learn all these. A common need we have is to carry out operations in the Excel environment using commands from the VBA environment. These commands are often obscure. The help facility in the VBE may not be that “helpful”. A detailed reference is always useful to have nearby, such as one of the books by Alexander and Kusleika (2019) and former editions by Walkenbach. A good habit to learn is to use the Macro Recorder to discover how to program a particular operation. We will illustrate this with several examples.

Figure 9.29 illustrates a column of data and the spreadsheet operations to select the entire column. These steps work with a column of any number of cells, as long as there aren’t any blank cells within the column. After selecting the first cell in the column, the Ctrl-Shift-↓ keystroke command is issued, and the entire column of numbers is selected.

Having rehearsed this operation, we now create a brief macro to replicate it. This is shown in Figure 9.30 including the VBA code created. You will note that we do not change the default name Macro1, and we allow the macro to be stored with This Workbook. Once the recorder is activated, with the top cell of the column selected, the keystroke combination is executed, and then the Stop Recording command is clicked. The result is a brief macro containing the key VBA statement:

```
Range(Selection, Selection.End(xlDown)).Select
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_299_0.png)

FIGURE 9.29 Spreadsheet command to select an entire column of filled cells.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_300_0.png)

FIGURE 9.30 Recording a macro to select a column of filled cells.

This statement can be saved for future use or copied into another VBA program. It is not a statement we would have thought of, but now we know. The first part of the statement identifies an object that is the entire filled column, and the second part uses the Select method to accomplish the selection. In object-oriented code, an alternate format is

object.method

Where a method is an action taken on the object. As we have seen, the other format is where a property of the object is referenced.

As we know from Chapter 7, Goal Seek and the Solver produce fixed (not “live”) results. If any values on the spreadsheet change that would affect those results, the application needs to be run again. That brings up the question how we would run, for example, Goal Seek from VBA. We can investigate this with the Macro Recorder.

If we consider the example equation from Problem 7.1,

```
sin(x + 2)cosh(x) + 2 = 0
```

and finding a root in the interval 1 ≤ x ≤ 3. We can formulate the solution of this on a spreadsheet using Goal Seek. This is illustrated in Figure 9.31. The solution is found to be approximately 1.82289 with the equation error, the difference to zero, being about –2 × 10–5.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_301_0.png)

FIGURE 9.31 Application of Goal Seek to find the solution of an equation.

We now wish to know how to execute Goal Seek in this way from VBA. To do this, we record a macro that duplicates the procedure shown in Figure 9.31. The result is shown in Figure 9.32. The key VBA statement is seen there. Seeing it, we now know how to invoke Goal Seek from VBA.

As a final example, we will investigate how to add a new worksheet to the workbook in Excel. Again, we rehearse this on the spreadsheet, as shown in Figure 9.33. In addition to adding the worksheet with the default name, here in Sheet2, we change the name to Results.

```
Option Explicit
Sub Macro2()
    ' Macro2 Macro
    '
    Application.CutCopyMode = False
    Application.CutCopyMode = False
    Application.CutCopyMode = False
    Range("F3").GoalSeek Goal:=0, ChangingCell:=Range("F2")
End Sub
```

FIGURE 9.32 Recorded macro to execute Goal Seek.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_301_1.png)

FIGURE 9.33 Procedure to add a worksheet to the workbook in Excel and name the new worksheet Results.

```
Sub Macro3()
 ' Macro3 Macro
 Sheets.Add After:=ActiveSheet
 Application.Run "getUnits"
 Sheets("Sheet3").Select
 Sheets("Sheet3").Name = "Results"
 End Sub
```

FIGURE 9.34 Recorded macro to add and name a worksheet to the Excel workbook.

We now use the Macro Recorder to repeat the operation of adding the worksheet and naming it. Figure 9.34 shows the resulting VBA code. The main statement to add a worksheet is

```
Sheets.Add
```

The After assignment is not required but specifies the position of the added sheet. If it is not there, the sheet added will be at the far left. The Application.Run statement is not required either, nor is the Sheets.Select statement. To name the new sheet, the VBA code is

```
Sheets("sheet3").Name = "Results"
```

If we try to use this code generally, there will be a problem because the new worksheet will not always be named Sheet3. When a new worksheet is added, it becomes the ActiveSheet. Consequently the code can be simplified to

```
Sheets.Add
ActiveSheet.Name = "Results"
```

This illustrates that the Macro Recorder doesn't always give you exactly what you need, rather you need to adapt the code produced using a bit of VBA knowledge.

Most macros created to determine VBA code are “throw-aways” once they are created. The discovered code can be copied to other modules in other projects. Additionally, an entire module can be dragged and dropped into another project.

In this chapter, we have introduced some VBA code without getting into too much detail. Also, you have learned some techniques for finding and fixing errors. It is not a good strategy to study VBA in depth all at once. It works much better to build your knowledge as you go along. Repetition will cause you to learn aspects of VBA that you need, and there are ways to expand your knowledge with your programming activities.

A good strategy for learning and working with VBA is to find examples of code elsewhere and ask questions of those who know more. You can find a lot of information on the Internet, and you should tap the knowledge of colleagues and fellow students. Finally, this process of expanding your knowledge requires some patience. Now that we have discussed the creation of macros and general Subs, in Chapter 10, we will move on to user-defined functions in VBA.

## PROBLEMS

- 9.1 Create macros in the Personal Macro Workbook for the following procedures with the shortcut keys suggested. Document the macros by testing.
  - a. Format one or more selected cells with horizontal text alignment right indent of one space. Ctrl-J
  - b. Transfer the labels in one or more selected cells as names on the cells to their right. Ctrl-N
  - c. Create a green background color for one or more cells selected. Ctrl-G
  - d. Remove any background color for one or more cells selection. Ctrl-B
  - e. Clear all borders for one or more selected cells. Ctrl-L
  - f. Copy a cell to the next cell below it. Use Ctrl-C, ↓, and Ctrl-V. Do not use a drag copy. Ctrl-D
  - g. Change the worksheet zoom setting to 150%. Ctrl-Z

- 9.2 Based on your own experience, create a macro that would be useful to you. Assign a shortcut key combination to it. Review and, if feasible, simplify the VBA code. Document the code and its application.

- 9.3 Describe in ordinary language what the following Sub accomplishes.

```
Sub Problem_3()
Temp = Range("B2").Value
Range("B2").Value = Range("C2").Value
Range("C2").Value = Temp
End Sub
```

- 9.4 The radius, r, of the largest circle that can be inscribed in a triangle with sides a, b, and c, is given by

r = √(((s-a)(s-b)(s-c))/s) where s = (a + b + c) / 2

Develop and test a VBA Sub that obtains a, b, and c, from the spreadsheet and returns r to the spreadsheet. Investigate what happens when a, b, and c cannot form a triangle.

- 9.5 A bin with square cross-section and pyramidal base is shown in Figure P9.5. Excluding the top of the bin, create a VBA Sub that computes the area of material required and the volume of the bin.
  - a. Using the variables noted, and for values of s = 3 m, h = 4.5 m, and d = 2.5 m, established on the spreadsheet, return the area and volume to cells on the spreadsheet.

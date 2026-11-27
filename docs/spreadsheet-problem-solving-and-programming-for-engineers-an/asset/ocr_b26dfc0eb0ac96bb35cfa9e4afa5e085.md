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

A good strategy for learning and working with VBA is to find examples of code elsewhere and ask questions of those who know more. You can find a lot of
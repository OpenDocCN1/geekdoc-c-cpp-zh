

我们在第 10 章中遇到了作为函数参数的数组。对于大多数工程和科学应用，我们使用一维数组或二维数组。虽然这些可能与电子表格上的单元格范围相关，但它们也可能完全位于 VBA 中。在处理电子表格上的一维或二维范围时，VBA 提供了两种替代方案：

- 1. 使用 VBA 命令直接在电子表格上操作范围内容，或
- 2. 将范围转移到 VBA 中的数组变量以进行操作，然后再转移回来。

通常，我们希望考虑第二种替代方案，因为操作更高效，和/或我们希望在不影响其在电子表格上外观的情况下修改数组。我们将用一个简单的示例说明这两种替代方案。

图 11.8 显示了一个带有条目的简短列范围，并说明了我们称之为 *向下旋转* 的操作。我们希望将每个值向下移动一个单元格，并将最后一个值返回到范围的顶部单元格。如右侧的修改方案所示，要完成旋转，在方法将倒数第二个值向下移动之前，有必要存储范围底部的值；否则，我们将丢失最后一个值。

完成旋转的一种方法是将最后一个值存储在 Temp 位置或变量中，然后从下往上遍历范围，将倒数第二个值向下移动一个单元格，依此类推，直到将第一个值向下移动到第二个位置。最后，我们可以将 Temp 值转移到第一个位置。

图 11.9 中的 VBA 代码说明了如何直接在电子表格上完成旋转，并显示了电子表格上单元格范围的前后外观。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_340_0.png)

FIGURE 11.8 向下旋转操作和临时存储位置的需求。

```
Option Explicit
Sub Rotate()
Dim datarange() As Integer, Tempval
Dim n As Integer
Range("datarange").Select ' Find the number of cells in the range
n = Selection.Count ' Count the number of cells in the cell
Range("datarange").Select ' select the range, ActiveCell is the top cell
Tempval = ActiveCell.Value ' store the value of the top cell in Tempval
For i = n To 2 Step -1 ' move values down starting at the bottom of the range
ActiveCell.Offset(i - 1, 0).Value = ActiveCell.Offset(i - 2, 0).Value
Next i
ActiveCell.Value = Tempval ' assign the stored value to the top cell
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_341_0.png)

FIGURE 11.9 用于在电子表格上实现向下旋转的 VBA 子程序。

您会注意到在 VBA 代码中，我们将 n 和 i 变量声明为 Integer 类型。这是因为它们是计数变量。我们默认将 Tempval 保留为 Variant 类型。电子表格上的单元格范围名为 datarange。我们也可以使用单元格地址 B2:B8。Range("datarange") 对象的 Count 属性用于确定单元格数量 n。然后使用 Select 方法在电子表格上选择单元格范围。

选择范围后，顶部单元格是 ActiveCell。我们使用 Offset 属性相对于 ActiveCell 进行操作。Offset 属性的语法如下：

```
cell_reference.Offset(row offset, column offset).property (or .method)
```

Offset 属性的参数指定从单元格引用移动多远。例如，Offset(n-1, 0) 引用 datarange 中的最后一个单元格，因为它距离 ActiveCell n-1 行且零列偏移。通过这种方式，VBA 代码将 datarange 中的最后一个值存储在 Tempval 变量中。

图 11.9 中的以下语句表示一个计数控制的 For-Next 循环。我们将在本章后面详细介绍这种结构。目前，请理解该循环将索引变量 i 从 n 到 2 以步长 -1 进行循环。i 值用于 Offset 属性，以引用从位于正上方的单元格向单元格分配值所需的单元格。最后，代码将 Tempval 值分配给范围中的顶部单元格，即 ActiveCell。

```
Option Explicit
Option Base 1
Public Sub DownRotate()
    Dim DataArray(1 To 4, 1 To 4) As Integer
    Dim DataArray1(1 To 16) As Integer
    n = Range("datarange").Count 'Find the number of cells in the range
    DataArray = Range("datarange").Value 'transfer the spreadsheet range to local array
    DataArray1 = Range("datarange1").Value 'transfer the spreadsheet range to local array
    For i = n To 2 Step -1 'move values down starting at the last item in the array
        DataArray1(i, 1) = DataArray1(i - 1, 1)
    Next i
    DataArray1(1, 1) = TempVal 'assign the stored value to the first location in the array
    Range("datarange1").Value = DataArray1 'transfer the array back to the spreadsheet
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_342_0.png)

另一种方法是将单元格范围转移到 VBA 中的数组，在那里执行旋转，然后将结果返回到电子表格。如图 11.10 所示。除了 `Explicit` 选项声明外，还有 Option Base 1。如前所述，这使得数组索引/下标的起点为 1，而不是默认的 0。

在此，整个 datarange 被转移到局部变量 DataArray，默认声明为 Variant 类型。DataArray 会自动调整大小以容纳来自 datarange 的 n 值。您会注意到 DataArray 的下标包括第二个 1，它表示数组的第一列。当然，这只是一列，但以这种方式操作要求我们指定第二个下标。将最终数组值存储在 TempVal 然后再从下往上遍历数组的代码与图 11.9 中的前一个 VBA 子程序类似。最后，重新排列的数组被分配回电子表格。一种可能性是它可以转移到电子表格上的不同位置。结果与图 11.9 所示相同。

也可以在 VBA 中创建数组而无需引用电子表格。一种可能性是允许用户输入值来构建数组。这涉及使用 InputBox 函数（第 12 章将详细介绍），如图 11.11 所示。在编写 Dim 语句时需要一些注意。NumVals 变量声明为 Integer 类型，因为它是计数变量。NewVal 声明为 Double，因为我们期望用户输入数值。数组变量 MyArray 声明为带 () 的空数组，并将随着

```
Option Explicit
Sub BuildArray()
    Dim NumVals As Integer, NewVal As Double, MyArray(), MyArraymedian
    Dim TempVal As Double, i As Integer
    Do 'loop to allow user to enter values into array
        NewVal = InputBox("Enter a value or -9999", "get values from user")
        If NewVal = -9999 Then Exit Do 'if user enters -9999, entry is complete
        NumVals = NumVals + 1 'increment number of values
        ReDim Preserve MyArray(NumVals) 'expand size of array
        MyArray(NumVals) = NewVal 'assign the new value to the new, last element of MyArray
    Loop
    MyArraymedian = Application.WorksheetFunction.Average(MyArray)
    TempVal = (Array median) = # MyArraymedian
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_342_1.png)

用户输入而扩展。这里的迭代结构是 Do-Loop 循环（本章后面将详细介绍）。循环将重复，直到用户输入 -9999（称为哨兵值），此时将执行 Exit Do 命令。

InputBox 语句包含引号中的提示，并返回 String 类型的结果。当将其分配给 NumVal 时，将其转换为 Double 类型。在用户输入新值后，NumVals 变量递增，然后 MyArray 扩展到 NumVals 个条目。ReDim Preserve 语句保留数组中的早期条目。然后将 NewVal 值添加为 MyArray 的新最终元素。子程序的最后两条语句计算 MyArray 值的中位数，并在消息框中显示结果，作为数组使用的示例。

我们在 VBA 中看到了许多数组的用途，本章后面和第 12 章中将有示例。

## 11.3 对象、属性、方法和事件

面向对象编程是 VBA 的基础。对象是具有属性并可被操作的基于计算机的实体。这是一个非常通用的定义。Excel 具有一个对象和属性的层次结构。这始于 Excel 本身——名为 Application 的大对象。在 Microsoft Office 和 Windows 环境中还有其他 Application 对象，例如 Word、PowerPoint 和 Access。也可以定义新对象、对象类和属性；但是，本书不强调这一点。

图 11.12 展示了 Excel 对象树结构部分的示意图。整体对象结构复杂，无法全部记忆。您会了解经常使用的对象，偶尔需要扩展知识。

探索结构的一种方法是使用 Visual Basic 编辑器中提供的对象浏览器。您可以通过从“视图”菜单选择或按 F2 键来查看对象浏览器。VBE 工具栏上也有一个图标。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_343_0.png)

FIGURE 11.12 Excel 对象结构部分的示意图。


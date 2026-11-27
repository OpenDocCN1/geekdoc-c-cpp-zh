

## 9.3 调试 VBA 代码

Changes to VBA programs are more common when we write them ourselves and don't rely on the Macro Recorder to generate the code, although occasionally it is necessary to edit recorded macros. To illustrate debugging techniques, we will introduce an example that includes transmitting values back and forth between Excel and VBA.

当我们自己编写 VBA 程序而不依赖宏录制器生成代码时，对 VBA 程序的修改更为常见，尽管偶尔也有必要编辑录制的宏。为了说明调试技巧，我们将介绍一个示例，该示例包括在 Excel 和 VBA 之间来回传递值。

From Chapter 5, we repeat Figure 5.25 as Figure 9.14 here. The figure describes a cylindrical bin with a conical base, typical for storage of granular materials and includes the pertinent formulas. We will create formulas on the spreadsheet to compute the total volume and surface area of the bin, not including the lid, and then create a VBA Sub to replicate those.

从第 5 章中，我们在此处将图 5.25 重复为图 9.14。该图描述了一个带有圆锥底的圆柱形料仓，典型用于颗粒材料的储存，并包含相关公式。我们将在电子表格上创建公式来计算料仓的总体积和表面积（不包括盖子），然后创建一个 VBA Sub 来复制这些计算。

Figure 9.15 shows the spreadsheet calculation including the formulas for an example set of bin dimensions. The calculations are broken down following the formulas in Figure 9.14, and then sums are used to compute the total volume and

图 9.15 显示了电子表格计算，包括一组示例料仓尺寸的公式。计算按照图 9.14 中的公式进行分解，然后使用求和来计算总体积和

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_291_0.png)

FIGURE 9.14 Cylindrical bin with conical base including dimensions and formulas. In addition, V = volume, and S = surface area.

图 9.14 带有尺寸和公式的圆锥底圆柱形料仓。此外，V = 体积，S = 表面积。

| | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |
| 2 | 带有圆锥底的圆柱形罐 | | | | | | | | | |
| 3 | 半径 | 2.4 m | Vcyl | 72.4 m³ | Scyl | 60.0 m² | | | | |
| 4 | 圆柱高 | 4 m | Vcon | 18.7 m³ | Scon | 29.9 m² | | | | |
| 5 | 圆锥高 | 3.1 m | Vtot | 91.1 m³ | Stot | 89.9 m² | | | | |
| 6 | | | | | | | | | | |
| 7 | | φ | | 37.7 度 | | | | | | |

| | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 3 | 半径 | 2.4 m | =Vcyl=PI()*radius^2*hcyl | m³ | =Scyl=2*PI()*radius*hcyl | m² | | | |
| 4 | 圆柱高 | 4 m | =Vcon=PI()*radius^2*hcon/3 | m³ | =Scon=PI()*radius*SQRT(radius^2+hcon^2) | m² | | | |
| 5 | 圆锥高 | 3.1 m | =Vtot=Vcyl+Vcon | m³ | =Stot=Scyl+Scon | | | | |
| 6 | | | | | | | | | |
| 7 | | φ | =DEGREES(ATAN(radius/hcon)) | 度 | | | | | | |

FIGURE 9.15 Spreadsheet calculations and formulas for bin volume and surface area.

图 9.15 料仓体积和表面积的电子表格计算和公式。

```vba
Sub GrainBin()
    r = 2.4
    hcyl = 4
    hcon = 3.1
    Vcyl = Pi() * r ^ 2 * hcyl
    Vcon = Pi() * r ^ 2 * hcon
    Vtot = Vcyl + Vcon
    Scyl = 2 * Pi() * r * hcon
    Scon = Pi() * r * SQR(r ^ 2 + h ^ 2)
    Stot = Scyl + Scon
    Phi = Atn(r / hcon) * 180 / Pi()
End Sub
```

FIGURE 9.16 Initial VBA code for bin volume and surface area calculations.

图 9.16 料仓体积和表面积计算的初始 VBA 代码。

surface area. The angle of repose of the conical wall is also calculated as this may be compared to the angle of repose of the material stored to ensure it is steep enough to facilitate downward flow.

表面积。圆锥壁的静止角也会被计算，以便将其与所储存材料的静止角进行比较，确保其足够陡峭以促进向下流动。

Initially, we will create a new module associated with the project for this workbook and type in an attempt to replicate the spreadsheet calculations. Figure 9.16 illustrates this. As you type in this code, you may encounter an error (shown in red) unless you put spaces around the ^ operator.

最初，我们将为本工作簿的项目创建一个新模块，并输入代码以尝试复制电子表格计算。图 9.16 说明了这一点。在输入此代码时，除非在 ^ 运算符周围加上空格，否则您可能会遇到错误（显示为红色）。

The code in the GrainBin Sub has been entered naively. If we attempt to run the code (F5 key), we run into an error, as noted in Figure 9.17. Since, to obtain the value of π on the spreadsheet we use the PI() function, we have assumed that this will work in VBA. That function is not part of the VBA language and hence is not directly available in VBA.

GrainBin Sub 中的代码是天真地输入的。如果我们尝试运行代码（按 F5 键），我们会遇到一个错误，如图 9.17 所示。由于在电子表格上获取 π 值时我们使用 PI() 函数，我们假设这在 VBA 中也可用。该函数不是 VBA 语言的一部分，因此在 VBA 中不可直接使用。

There are a couple of ways to remedy the error in Figure 9.17. One is to compute π using VBA code,

有几种方法可以修复图 9.17 中的错误。一种是使用 VBA 代码计算 π，

```vba
Pi = 4 * ATAN(1)
```

We will find that this generates another error because Excel's ATAN function is not available in VBA either. However, there is an Atn function. We will also find that there is not an SQRT function but rather Sqr(). Clicking OK on the error

我们会发现这会生成另一个错误，因为 Excel 的 ATAN 函数在 VBA 中也不可用。但是，有一个 Atn 函数。我们还会发现没有 SQRT 函数，而是 Sqr()。单击错误上的“确定”

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_292_0.png)

The PI() function is in Excel but is unknown in VBA.

PI() 函数在 Excel 中存在，但在 VBA 中未知。

FIGURE 9.17 First execution error in VBA code.

图 9.17 VBA 代码中的第一个执行错误。

```vba
Sub GrainBin()
Pi = 4 * Atn(1)
r = 2.4
hcyl = 4
hcon = 3.1
Vcon = Pi * r ^ 2 * hcon
Vcon = Pi * r ^ 2 * hcon
Vtot = Vcyl + Vcon
Stot = 2 * Pi * r * hcyl
Scon = Pi * r * Sqr(r ^ 2 + h ^ 2)
Stot = Scyl + Scon
Phi = Atn(r / hcon) * 180 / Pi
End Sub
```

```vba
Sub GrainBin()
Pi = 4 * Atn(1)
Range("Radius").Value = r
Range("HeightCyl").Value = hcyl
Range("HeightCon").Value = hcon
Vcyl = Pi * r ^ 2 * hcyl
Vcon = Pi * r ^ 2 * hcon
Vtot = Vcyl + Vcon
Scyl = 2 * Pi * r * hcyl
Scon = Pi * r * Sqr(r ^ 2 + hcon ^ 2)
Stot = Scyl + Scon
Phi = Atn(r / hcon) * 180 / Pi
Range("Vtot").Value = Vtot
Range("Stot").Value = Stot
Range("Phi").Value = Phi
End Sub
```

FIGURE 9.18 VBA code with errors removed and then spreadsheet interchange added.

图 9.18 删除错误后并添加电子表格交互的 VBA 代码。

message box will clear it, and the first line of the code will be highlighted in yellow. The usual procedure at this point is to reset VBA before correcting the code. That is accomplished with blue square reset button on the toolbar, [image].

消息框将清除它，代码的第一行将被黄色高亮显示。此时通常的做法是在更正代码之前重置 VBA。这是通过工具栏上的蓝色方形重置按钮完成的，[image]。

If we make the required changes, the code will now appear as shown in Figure 9.18 on the left, and it will execute successfully with the F5 key. The only problem is that we haven't provided for any display of output. We could do that with one or more message boxes (MsgBox command as before); however, at this point, we will address how to obtain the dimensions (r, hcyl, and hcon) from the spreadsheet and return our results back to the spreadsheet.

如果我们进行所需的更改，代码现在将如图 9.18 左侧所示，并且可以使用 F5 键成功执行。唯一的问题是我们没有提供任何输出显示。我们可以使用一个或多个消息框（如前所述的 MsgBox 命令）来实现；然而，此时，我们将讨论如何从电子表格获取尺寸（r、hcyl 和 hcon）并将结果返回到电子表格。

In the VBA code on the right, we have replaced the statements for the dimensions with those using the Range type, making reference to the named cells on the spreadsheet. The syntax used here is similar to many statements in VBA:

在右侧的 VBA 代码中，我们用使用 Range 类型的语句替换了尺寸的语句，引用了电子表格上的命名单元格。此处使用的语法与 VBA 中的许多语句类似：

```
object.property
Range(cell name or address).value
```

Notice that radius is the cell name, but that is assigned to the VBA variable r. We couldn't use a cell name r on the spreadsheet, but we can use that in VBA. Also, the hcyl and hcon references in the Range type statements are for the cell names, and the hcyl and hcon variables to which they are assigned are in VBA and separate from the cell names on the spreadsheet.

请注意，radius 是单元格名称，但它被分配给 VBA 变量 r。我们不能在电子表格上使用单元格名称 r，但在 VBA 中可以使用它。另外，Range 类型语句中的 hcyl 和 hcon 引用是针对单元格名称的，而它们被分配给的 hcyl 和 hcon 变量是在 VBA 中的，与电子表格上的单元格名称分开。

The first three statements boxed in the figure transfer the spreadsheet values to variables in VBA, and the last three boxed statements transfer the result variable values back to the named cells on the spreadsheet. Figure 9.19 shows worksheet cells before and after the VBA Sub's execution.

图中方框内的前三条语句将电子表格值传输到 VBA 变量中，最后三条方框内的语句将结果变量值传输回电子表格上的命名单元格。图 9.19 显示了 VBA Sub 执行前后的工作表单元格。

Given the spreadsheet in Figure 9.19, if we were to change one or more values in the dimensions, the results would not update until we would run the Sub again. That is a distinction from the live formulas in Figure 9.15. We can also run the Sub from the Excel environment, as shown in Figure 9.20. This is done via the Macro window. Although these calculations are of a scale that they can be conveniently implemented on the spreadsheet, we will encounter others that are difficult-to-impossible, and VBA will be a natural choice.

鉴于图 9.19 中的电子表格，如果我们更改一个或多个尺寸值，结果将不会更新，直到我们再次运行 Sub。这与图 9.15 中的实时公式不同。我们也可以从 Excel 环境中运行 Sub，如图 9.20 所示。这是通过宏窗口完成的。虽然这些计算的规模可以方便地在电子表格上实现，但我们会遇到其他难以实现甚至无法实现的计算，VBA 将是自然的选择。

| | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 3 | 半径 | 2.4 | m | 总体积 | | m³ |
| 4 | 圆柱高 | 4 | m | 总表面积 | | m² |
| 5 | 圆锥高 | 3.1 | m | φ | | 度 |

| | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 3 | 半径 | 2.4 | m | 总体积 | 128.5 | m³ |
| 4 | 圆柱高 | 4 | m | 总表面积 | 89.9 | m² |
| 5 | 圆锥高 | 3.1 | m | φ | 37.7 | 度 |

FIGURE 9.19 Execution of the VBA Sub with results appearing on the spreadsheet.

图 9.19 执行 VBA Sub，结果出现在电子表格上。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_294_0.png)

FIGURE 9.20 Executing the GrainBin Sub from the Excel environment.

图 9.20 从 Excel 环境执行 GrainBin Sub。

Next, we will delve into debugging tools that the VBA provides. The first of these is stepwise execution (invoked with the F8 key). If we start execution with the F8 key, instead of F5, the first executable line of the Sub is highlighted yellow. By pressing the F8 key again and again, the code will be executed one line at a time. Figure 9.21 shows this in before-and-after screenshots. As you move past

接下来，我们将深入探讨 VBA 提供的调试工具。其中第一个是逐步执行（使用 F8 键调用）。如果我们使用 F8 键而不是 F5 键开始执行，Sub 的第一条可执行行将被黄色高亮显示。通过反复按 F8 键，代码将一行一行地执行。图 9.21 在前后截图中显示了这一点。当您移动超过

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_294_1.png)

FIGURE 9.21 Stepwise execution of VBA code using the F8 key.

图 9.21 使用 F8 键逐步执行 VBA 代码。


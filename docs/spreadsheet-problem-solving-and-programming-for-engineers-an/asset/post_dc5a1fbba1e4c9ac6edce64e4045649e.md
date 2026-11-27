
## 9.3 DEBUGGING VBA CODE

Changes to VBA programs are more common when we write them ourselves and don't rely on the Macro Recorder to generate the code, although occasionally it is necessary to edit recorded macros. To illustrate debugging techniques, we will introduce an example that includes transmitting values back and forth between Excel and VBA.

From Chapter 5, we repeat Figure 5.25 as Figure 9.14 here. The figure describes a cylindrical bin with a conical base, typical for storage of granular materials and includes the pertinent formulas. We will create formulas on the spreadsheet to compute the total volume and surface area of the bin, not including the lid, and then create a VBA Sub to replicate those.

Figure 9.15 shows the spreadsheet calculation including the formulas for an example set of bin dimensions. The calculations are broken down following the formulas in Figure 9.14, and then sums are used to compute the total volume and

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_291_0.png)

FIGURE 9.14 Cylindrical bin with conical base including dimensions and formulas. In addition, V = volume, and S = surface area.

| | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |
| 2 | Cylindrical Tank with Conical Base | | | | | | | | | |
| 3 | radius | 2.4 m | Vcyl | 72.4 m³ | Scyl | 60.0 m² | | | | |
| 4 | hcyl | 4 m | Vcon | 18.7 m³ | Scon | 29.9 m² | | | | |
| 5 | hcon | 3.1 m | Vtot | 91.1 m³ | Stot | 89.9 m² | | | | |
| 6 | | | | | | | | | | |
| 7 | | phi | | 37.7 degrees | | | | | | |

| | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 3 | radius | 2.4 m | =Vcyl=PI()*radius^2*hcyl | m³ | =Scyl=2*PI()*radius*hcyl | m² | | | |
| 4 | hcyl | 4 m | =Vcon=PI()*radius^2*hcon/3 | m³ | =Scon=PI()*radius*SQRT(radius^2+hcon^2) | m² | | | |
| 5 | hcon | 3.1 m | =Vtot=Vcyl+Vcon | m³ | =Stot=Scyl+Scon | | | | |
| 6 | | | | | | | | | |
| 7 | | phi | =DEGREES(ATAN(radius/hcon)) | degrees | | | | | | |

FIGURE 9.15 Spreadsheet calculations and formulas for bin volume and surface area.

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

surface area. The angle of repose of the conical wall is also calculated as this may be compared to the angle of repose of the material stored to ensure it is steep enough to facilitate downward flow.

Initially, we will create a new module associated with the project for this workbook and type in an attempt to replicate the spreadsheet calculations. Figure 9.16 illustrates this. As you type in this code, you may encounter an error (shown in red) unless you put spaces around the ^ operator.

The code in the GrainBin Sub has been entered naively. If we attempt to run the code (F5 key), we run into an error, as noted in Figure 9.17. Since, to obtain the value of π on the spreadsheet we use the PI() function, we have assumed that this will work in VBA. That function is not part of the VBA language and hence is not directly available in VBA.

There are a couple of ways to remedy the error in Figure 9.17. One is to compute π using VBA code,

```vba
Pi = 4 * ATAN(1)
```

We will find that this generates another error because Excel's ATAN function is not available in VBA either. However, there is an Atn function. We will also find that there is not an SQRT function but rather Sqr(). Clicking OK on the error

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_292_0.png)

The PI() function is in Excel but is unknown in VBA.

FIGURE 9.17 First execution error in VBA code.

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

message box will clear it, and the first line of the code will be highlighted in yellow. The usual procedure at this point is to reset VBA before correcting the code. That is accomplished with blue square reset button on the toolbar, [image].

If we make the required changes, the code will now appear as shown in Figure 9.18 on the left, and it will execute successfully with the F5 key. The only problem is that we haven't provided for any display of output. We could do that with one or more message boxes (MsgBox command as before); however, at this point, we will address how to obtain the dimensions (r, hcyl, and hcon) from the spreadsheet and return our results back to the spreadsheet.

In the VBA code on the right, we have replaced the statements for the dimensions with those using the Range type, making reference to the named cells on the spreadsheet. The syntax used here is similar to many statements in VBA:

```
object.property
Range(cell name or address).value
```

Notice that radius is the cell name, but that is assigned to the VBA variable r. We couldn't use a cell name r on the spreadsheet, but we can use that in VBA. Also, the hcyl and hcon references in the Range type statements are for the cell names, and the hcyl and hcon variables to which they are assigned are in VBA and separate from the cell names on the spreadsheet.

The first three statements boxed in the figure transfer the spreadsheet values to variables in VBA, and the last three boxed statements transfer the result variable values back to the named cells on the spreadsheet. Figure 9.19 shows worksheet cells before and after the VBA Sub's execution.

Given the spreadsheet in Figure 9.19, if we were to change one or more values in the dimensions, the results would not update until we would run the Sub again. That is a distinction from the live formulas in Figure 9.15. We can also run the Sub from the Excel environment, as shown in Figure 9.20. This is done via the Macro window. Although these calculations are of a scale that they can be conveniently implemented on the spreadsheet, we will encounter others that are difficult-to-impossible, and VBA will be a natural choice.

| | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 3 | radius | 2.4 | m | Vtot | | m³ |
| 4 | hcyl | 4 | m | Stot | | m² |
| 5 | hcon | 3.1 | m | phi | | degrees |

| | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 3 | radius | 2.4 | m | Vtot | 128.5 | m³ |
| 4 | hcyl | 4 | m | Stot | 89.9 | m² |
| 5 | hcon | 3.1 | m | phi | 37.7 | degrees |

FIGURE 9.19 Execution of the VBA Sub with results appearing on the spreadsheet.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_294_0.png)

FIGURE 9.20 Executing the GrainBin Sub from the Excel environment.

Next, we will delve into debugging tools that the VBA provides. The first of these is stepwise execution (invoked with the F8 key). If we start execution with the F8 key, instead of F5, the first executable line of the Sub is highlighted yellow. By pressing the F8 key again and again, the code will be executed one line at a time. Figure 9.21 shows this in before-and-after screenshots. As you move past

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_294_1.png)

FIGURE 9.21 Stepwise execution of VBA code using the F8 key.

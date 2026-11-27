

| Function | Description | Function | Description |
| :--- | :--- | :--- | :--- |
| Abs | absolute value | Log | natural logarithm |
| Atn | arctangent | Rnd | random number |
| Cos | cosine | Sgn | sign function |
| Exp | exponential | Sin | sine |
| Fix | converts to integer* | Sqr | square root |
| Int | converts to integer* | Tan | tangent |

* Both remove the fractional part of a number and return the resulting integer. They differ for negative numbers as Int returns the first negative integer less than or equal to the number, whereas Fix returns the first negative integer greater than or equal to the number.

We know that VBA has a very limited set of built-in mathematical functions, as listed in Table 10.1. A couple of notes on these:

- The Atn function is a two-quadrant function. It returns angles from quadrants I and IV, that is, from -π/2 (-90°) to +π/2 (+90°). See below for a user-defined four-quadrant arctangent function.
- The Fix and Int functions are similar but not the same for negative numbers. The Fix function returns the integer to the left of the argument number on the number line, e.g., Fix(-2.5) → -3. The Int function truncates (i.e., chops off) the fractional part, e.g., Int(-2.5) → -2.
- The Rnd function has no argument, i.e., Rnd(), and returns a pseudorandom, uniformly distributed, random number in the range 0 to 1.

From our spreadsheet experience, we know that there are far more built-in mathematical functions available in “spreadsheet world”, and we can always borrow those in VBA by using the Application.WorksheetFunction prefix. But that is somewhat unwieldy, and, if we have applications that require math functions, it would be convenient to have these available in VBA. Creating an add-in is the answer.

We will create a math functions add-in based on a list of derived functions. Trigonometric functions are listed in Table 10.2. Hyperbolic functions are listed in Table 10.3. Three additional functions are shown in Table 10.4.

Starting with a new, blank Excel workbook, we open a new module in the associated VBA project and enter a lengthy series of function definitions. These are shown in Figure 10.17.

Next, we return to the spreadsheet environment. With the spreadsheet empty, but the function collection part of the associated project, we initiate a Save As (F12), change the Save as type: field by selecting Excel Add-In (*.xlam), and enter a filename, such as MathFunctions.xlam. The SaveAs window is displayed in Figure 10.18. You will note that Excel has automatically shifted to the default

### TABLE 10.2 Derived Trigonometric Functions
| Function | VBA Name | How Related to Built-in VBA Functions |
|---|---|---|
| secant | Sec(x) | 1/Cos(x) |
| cosecant | Cosec(x) | 1/sin(x) |
| cotangent | Cot(x) | 1/Tan(x) |
| inverse sine | ASin(x) | Atn(x/Sqr(-x*x+1)) |
| inverse cosine | ACos(x) | 2*Atn(1)-Atn(x/Sqr(-x*x+1)) |
| inverse secant | ArcSec(x) | x > 0, Atn(Sqr(x*x-1)) x < 0, Atn(Sqr(x*x-1))-4*Atn(1) |
| inverse cosecant | ArcCosec(x) | x > 0, Atn(1/Sqr(x*x-1)) x < 0, Atn(1/Sqr(x*x-1))-4*Atn(1) |
| inverse cotangent | ArcCot(x) | 2*Atn(1)-Atn(x) |

### TABLE 10.3 Derived Hyperbolic Functions
| Function | VBA Name | How Related to Built-in VBA Functions |
|---|---|---|
| hyperbolic sine | HSin(x) | (Exp(x) - Exp(-x))/2 |
| hyperbolic cosine | HCos(x) | (Exp(x) + Exp(-x))/2 |
| hyperbolic tangent | HTan(x) | (Exp(x) - Exp(-x))/(Exp(x) + Exp(-x)) |
| hyperbolic secant | HSec(x) | 2/(Exp(x) + Exp(-x)) |
| hyperbolic cosecant | HCosec(x) | 2/(Exp(x) - Exp(-x)) |
| inverse hyperbolic sine | HArcSin(x) | Log(x+Sqr(x*x+1)) |
| inverse hyperbolic cosine | HArcCos(x) | Log(x+Sqr(x*x-1)) |
| inverse hyperbolic tangent | HArcTan(x) | Log((1+x)/(1-x))/2 |
| inverse hyperbolic secant | HArcSec(x) | Log((1+Sqr(1-x*x))/x) |
| inverse hyperbolic cosecant | HArcCosec(x) | x > 0, Log((1+Sqr(1+x*x))/x) x < 0, Log((1-Sqr(1+x*x))/x) |
| inverse hyperbolic cotangent | HArcCot(x) | Log((x+1)/(x-1))/2 |

### TABLE 10.4 Additional Functions. Note that the PI() Function Is Based on the Fact that the Tangent of 1 Is Equal to π/4
| Function | VBA Name | How Related to Built-in VBA Functions |
|---|---|---|
| logarithm to base n | LogN(x, n) | Log(x)/Log(n) |
| 4-quadrant arctangent | Atn2(x,y) | x > 0, Atn(y/x) x < 0, Atn(y/x) + 4*Atn(1) |
| value of π | PI() | 4*Atn(1) |

```vba
Function Sec(x) 'Secant
Sec = 1 / Cos(x)
End Function
Function Cosec(x) 'Cosecant
Cosec = 1 / Sin(x)
End Function
Function ArcSinh(x) 'Inverse sine
ArcSinh = Log(x + Sqr(x ^ 2 + 1))
End Function
Function ArcCosh(x) 'Inverse cosine
ArcCosh = 2 * Atn(1) - Atn(x / Sqr(x * x + 1))
End Function
Function ArcSec(x) 'Inverse secant
If x > 0 Then
ArcSec = Atn(Sqr(x * x - 1))
Else
ArcSec = Atn(Sqr(x * x - 1)) + 4 * Atn(1)
End If
End Function
Function ArcCosec(x) 'Inverse cosecant
If x > 0 Then
ArcCosec = Atn(1 / Sqr(x * x - 1))
Else
ArcCosec = Atn(1 / Sqr(x * x - 1)) + 4 * Atn(1)
End If
End Function
Function ArcCot(x) 'Inverse cotangent
ArcCot = 2 * Atn(1) - Atn(x)
End Function
Function HSin(x) 'Hyperbolic sine
HSin = (Exp(x) - Exp(-x)) / 2
End Function
Function HCos(x) 'Hyperbolic cosine
HCos = (Exp(x) + Exp(-x)) / 2
End Function
Function HTan(x) 'Hyperbolic tangent
HTan = (Exp(x) - Exp(-x)) / (Exp(x) + Exp(-x))
End Function
```

```vba
Function HSec(x) 'Hyperbolic secant
HSec = 2 / (Exp(x) + Exp(-x))
End Function
Function HCosec(x) 'Hyperbolic cosecant
HCosec = 2 / (Exp(x) - Exp(-x))
End Function
Function HCot(x) 'Inverse hyperbolic cotangent
HCot = Log((x + 1) / (x - 1)) / 2
End Function
Function HSec(x) 'Inverse hyperbolic secant
HSec = Log((1 + Sqr(1 - x ^ 2)) / x)
End Function
Function HCosec(x) 'Inverse hyperbolic cosecant
If x > 0 Then
HCosec = Log((1 + Sqr(1 + x ^ 2)) / x)
Else
HCosec = Log((1 - Sqr(1 + x ^ 2)) / x)
End If
End Function
Function HCot(x) 'Inverse hyperbolic cotangent
HCot = Log((x + 1) / (x - 1)) / 2
End Function
Function LogN(x, n) 'Logarithm to base n
LogN = Log(x) / Log(n)
End Function
Function Angle2(x, y) '4-quadrant arctangent
If x > 0 Then
Angle2 = Atn(y / x)
Else
Angle2 = Atn(y / x) + 4 * Atn(1)
End If
End Function
Function Pi() 'Value of pi
Pi = 4 * Atn(1)
End Function
```

### FIGURE 10.17 VBA code for collection of math functions.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_322_0.png)

### FIGURE 10.18 Save As window for saving an add-in.

folder, AddIns, and the path to the folder is denoted. You can change to another folder if you wish, but that will modify how you install the add-in in the next step. In any case, you can always locate the add-in by a Windows search for the filename. For our purposes here, it will be important to note the path, e.g., something like C:\Users\yourname\AppData\Roaming\Microsoft\AddIns. Click Save to store the add-in.

You can close the add-in workbook now and open a blank workbook. Next, to activate the add-in, follow the steps, File => Options => Add-ins => Go..., and the Add-ins window will appear. There is a shortcut, Alt-T-I, which will make the Add-ins window appear immediately. If you see your add-in listed (it should be if you stored it in the default location), you can select it by checking its box and click Ok. This is shown in Figure 10.19. Note: There are likely other add-ins in the list, such as the Analysis Toolpak (Data Analysis tools) and the Solver. In the figure, there are others that are blanked out. Having done that, any of the functions in the add-in are available on the spreadsheet for any workbook you open, just as macros in the Personal Macro Workbook similarly available.

The functions in our add-in are most often used within VBA code rather than on the spreadsheet because there are equivalent functions for most available already on the spreadsheet. To do this, the VBA References must be modified to include the add-in. This is similar to using Solver commands in VBA. To do that, in the VBA Editor, select Tools => References. Use the Browse button to locate the MathFunctions add-in file. You must change the file type to Microsoft Excel Files to do this. Select the file and click Open. Then, the AddIns files are accessible from VBA code. Note: The References process must be carried out for every new workbook project.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_323_0.png)

### FIGURE 10.19 Add-ins window with Math functions add-in selected.


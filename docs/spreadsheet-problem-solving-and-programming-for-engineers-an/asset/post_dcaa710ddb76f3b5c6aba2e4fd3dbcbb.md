
```vba
Sub grainBin()
    r = Range("radius").Value
    hcy = Range("hcy").Value
    hcon = Range("hcon").Value
    Vcy1 = Pi * r ^ 2 * hcy
    Vcon = 1 / 3 * Pi * r ^ 2 * hcon
    Vtot = Vcy1 + Vcon
End Sub
```

| Expression | Value | Type |
| :--- | :--- | :--- |
| r | 3.14159265358979 | Variant/Double |
| hcy | 4 | Variant/Double |
| hcon | 2 | Variant/Double |
| Vcy1 | 4.75 | Variant/Double |
| Vcon | 72.3822947387088 | Variant/Double |
| Vcy1 | 49.74092554263 | Variant/Double |
| Vtot | Empty | Variant/Empty |
| Scy | Empty | Variant/Empty |
| Scon | Empty | Variant/Empty |
| Stot | Empty | Variant/Empty |
| Pi | Empty | Variant/Empty |

FIGURE 9.22 The Locals window displaying variable values during single-stepping code.

statements in the code; you can hover the mouse cursor over a variable, and it will display the current value in a tooltip. As the figure shows, we can finish with a continuous execution at any point with the F5 key. If an error is found, we can reset the execution with the blue square reset button on the toolbar.

There is another useful way to observe the variable values as the VBA code is executed step-by-step. This is to use the Locals window. You can enable this from the VBE menu -> View -> Locals Window, and it will appear below the Code window. Figure 9.22 illustrates the Locals window along with the Code window with the single-step progression shown in Figure 9.22 on the left. In the figure, the Locals window has been increased in height and the column widths narrowed to improve visibility. The variable values are displayed in full precision (15 significant figures), and the variable type is shown. We will discuss variable types in Chapter 11.

Single-stepping code can become tedious with longer programs, especially those that have loops that may repeat many times. To remedy this, we introduce two additional debugging techniques. First, instead of using just the F8 key, we can use the Ctrl-F8 combination to run to cursor. As Figure 9.23 shows, we can

```vba
Sub crmain()
    Pi = 4 * Atn(1)
    r = Range("radius").Value
    hcy = Range("hcy").Value
    hcon = Range("hcon").Value
    Vcy1 = Pi * r ^ 2 * hcy
    Vcon = 1 / 3 * Pi * r ^ 2 * hcon
    Vtot = Vcy1 + Vcon
```

```vba
Sub crmain()
    Pi = 4 * Atn(1)
    r = Range("radius").Value
    hcy = Range("hcy").Value
    hcon = Range("hcon").Value
    Vcy1 = Pi * r ^ 2 * hcy
    Vcon = 1 / 3 * Pi * r ^ 2 * hcon
    Vtot = Vcy1 + Vcon
```

FIGURE 9.23 Execute to cursor with the Ctrl-F8 key combination.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_296_0.png)

FIGURE 9.24 Placing a breakpoint and executing to it.

place the cursor at a line of the code, press Ctrl-F8, and execution will stop at that line. From there, we can proceed with single-stepping. This process can be repeated as needed in longer codes.

A second technique is to use breakpoints. These can be placed on one or more lines of the code, and execution will stop there. From the breakpoint, one can single-step (F8) or run to the next breakpoint or end of the code with the F5 key. There are two ways to create a breakpoint. With the cursor on a line, press F9, and a red dot appears in the margin to the left of the line. The same key will clear the breakpoint. Alternately, we can just click in the margin next to a line, and the breakpoint will be placed. Clicking again will remove it. Figure 9.24 illustrates breakpoints.

During debugging, if you have placed several breakpoints, you can clear all of them with a single command, Ctrl-Shift-F9. The various debugging options are also available under the Debug menu in the VBE.

Many VBA syntax errors will be noted as soon as a statement is entered. Figure 9.25 illustrates such an error. VBA turns the line with the error red and presents a diagnostic message as shown. These are sometimes, but not always, clear and helpful. In this example, we have neglected to type the * between r and Sqr. The error message complains that there is no end of statement, which does not really describe what went wrong. The best we can do in cases like this is to review the statement carefully to discover the error and correct it.

```vba
Sub GrainBin()
    Pi = 4 * Atn(1)
    r = Range("radius1").Value
    hcyl = Range("hcyl1").Value
    hcon = Range("hcon1").Value
    Vcyl = Pi * r ^ 2 * hcyl
    Vcon = Pi * r ^ 2 * hcon / 3
    Vtot = Vcyl + Vcon
    scyl = 2 * Pi * r * hcyl
    Scon = Pi * r * Sqr(r ^ 2 + h ^ 2)
    Stot = Scyl + Scon
    Phi = Atn(1) * 4
    Range("phi").Value = 180 / Pi
    Range("Vtot").Value = Vtot
    Range("stot").Value = Stot
    Range("phi").Value = Phi
End Sub
* multiplication operator missing
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_296_1.png)

FIGURE 9.25 Syntax error noted when VBA statement is entered.

A typographical error in entering a variable name may not be directly discovered by the VBA. This is shown in Figure 9.26. Here we have entered hcn instead of hcon in the formula for Vcon. As a result, since hcon is created as an “empty” variable, zero is used in the formula, and zero results for the value of Vcon. This makes the value for Vtot incorrect.

Such errors are hard to recognize. We all make typographical errors on occasion. However, VBA has an important feature to catch and protect against these errors. It is called variable declaration and is entered as Option Explicit at the top of the module before the Sub statement. Figure 9.27 illustrates this and the consequences when we attempt to run the Sub. A requirement of the Option Explicit statement is that all variables must be declared in Dim statements. These have been added at the beginning of the Sub. This is customary. The Dim statements could be anywhere as long as they occur before the variable is used. You note in the figure that the hcn variable has been flagged as an error because it hasn’t been declared in a Dim statement. This is because it is a typographical error, and this has been pointed out.

It is good practice, in fact, very good practice to declare all variables you are using in your code. This is also a requirement of other programming languages. Later in Chapter 11, we will show how to declare variables of different types. For the present, we think this is such a good practice that VBA allows you to enforce it by making a setting in the VBE. This is shown in Figure 9.28. When you set this

```vb
Sub GrainBin()
    Pi = 4 * Atn(1)
    r = Range("Radius1").Value
    hcon = Range("hcon1").Value
    hcon = Range("hcon").Value
    Vcon = Pi * r ^ 2 * hcon
    Vcon = Pi * r ^ 2 * hcon
    Vtot = Vcy + Vcon
    Vtot = Vcy + Vcon
    Scon = Pi * r ^ Sqr(r + 2 ^ h ^ 2)
    Stot = Scy + Scon
    Range("Vtot").Value = 180 / Pi
    Range("hcon").Value = Vtot
    Range("Stot").Value = Stot
End Sub
```

| Expression | Value | Type |
| :--- | :--- | :--- |
| Pi | 3.14159265358979 | Variant/Double |
| r | 4 | Variant/Double |
| hcon | 4 | Variant/Double |
| hcon | Empty | Variant/Empty |
| hcon | 2.7832247170708 | Variant/Empty |
| Vcon | 0 | Variant/Empty |
| Vcy | 72.38245787088 | Variant/Double |
| Scy | 10.3967994924 | Variant/Double |
| Scon | 0 | Variant/Double |
| Stot | 27.2251654466 | Variant/Double |
| Vtot | 57.83395543705 | Variant/Double |
| h | 41.12594591695 | Variant/Double |

FIGURE 9.26 Typographical error and its consequences.

```vb
Option Explicit
Sub ScreenBI()
Dim Pi, r, hcy1, hcon, Vcy1, Vcon
Dim Vtot, Scyl, Scon, Stot, Phi
Pi = 4 * Atn(1)
r = Range("radius").Value
hcy1 = Range("hcy1").Value
hcon = Range("hcon").Value
Vcon = Pi * r ^ 2 * hcon
Vcy1 = Pi * r ^ 2 * hcy1
Vtot = Vcy1 + Vcon
Scyl = 2 * Pi * r * hcy1
Scon = Pi * r * sqr(r ^ 2
Stot = Scyl + Scon
Phi = Atn(r / hcon) * 180
Range("vtot").Value = Vtot
Range("stot").Value = Stot
Range("phi").Value = Phi
End Sub
```

FIGURE 9.27 Option Explicit statement and Dim statements prevent typos in variable names.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_298_0.png)

FIGURE 9.28 Setting the option in the VBE to require variable declaration.

option. every time you insert a module, the VBE will automatically provide the Option Explicit statement at the top of the Code Window. We encourage you to make this setting, and you will see the use of this statement and Dim statements from now on in the text.

In Chapter 11, we will introduce the use of the Locals Window in the VBE, but, for now, you have most of the useful tools for debugging VBA code. Happy debugging!

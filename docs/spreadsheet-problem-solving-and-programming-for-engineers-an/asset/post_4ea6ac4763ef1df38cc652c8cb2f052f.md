
Observe that we indent the code between the If and the End If statements. This is not provided automatically by the VBA. Rather, we do it manually and intentionally to make the code visually easier to follow; that is, the If/Then and the End If statements clearly define the start and the end of the structure. Also note that we have included a comment. Although this is a non-executable statement, it is meant to indicate that the body of the If/Then can be several (and often many) statements. In those cases, the advantage of indentation comes to the fore.

If we omit the comment from the code, only one statement is executed. In those cases, it is often convenient to implement a subset of the structure, the one-line If/Then,

```
Function SgnSqr(x)
SgnSqr = x ^ 2
If x < 0 Then SgnSqr = -SgnSqr
End Function
```

The single-line version can have multiple statements, but they must be separated by : so that they can be written as a single line. For instance, a multi-line If/Then:

```
If a > 0 Then
c = b / a
MsgBox c
End If
```

can also be written as a single-line If/Then as

```
If a > 0 Then c = b / a : MsgBox c
```

The two-way If structure, also called If-Then-Else, allows for code to execute when the condition tests False. Its syntax is

```
If condition Then
code executed if condition tests True
then continue past the End If
Else
code executed if condition tests False
End If
```

An example of an If/Then/Else is illustrated in Figure 11.16. The xLimit function constrains the value of the input x to its value between –1 and 1 but limits it to –1 or 1 outside those limits. As with Figure 11.15, the function takes advantage of the VBA Sgn function to produce the limiting values. You will also notice that we continue the practice of indenting code within the clauses of the structure.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_351_0.png)

```
Option Explicit
Function XLIMIT(x)
If Abs(x) < 1 Then
xLimit = x
Else
xLimit = sgn(x)
End If
End Function
```

| B | C |
|---|---|
| x | xLimit |
| 0 | 0 |
| 0.5 | 0.5 |
| -0.5 | -0.5 |
| 2 | 1 |
| -2 | -1 |

| B | C |
|---|---|
| x | xLimit |
| 0 | =xLimit(B2) |
| 0.5 | =xLimit(B3) |
| -0.5 | =xLimit(B4) |
| 2 | =xLimit(B5) |
| -2 | =xLimit(B6) |

### FIGURE 11.16 Example of two-way If with a limiting function.

VBA expands the two-way If to provide for testing a number of conditions in sequence. The structure is called the multi-alternative If, or If-Then-ElseIf, and its syntax is

```
If condition1 Then
code block 1
ElseIf condition2 Then
code block 2
.
.
.
ElseIf n then
code block n
Else
else code block
End If
```

Once one of the If, ElseIf, or Else conditions is satisfied, the corresponding code is executed, and then execution jumps beyond the End If statement. Note that in order to reach a particular ElseIf statement, all the conditions before that must have tested False. Also, the Else clause of the structure, which executes if all previous conditions are False, is not required if there is no code needed there.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_352_0.png)

### FIGURE 11.17 Thermocouple circuit.

A realistic example, where the multi-alternative If is appropriate, involves the use of a thermocouple to measure temperature. See Figure 11.17 for a schematic drawing of a thermocouple. This device generates a small voltage, also called an electromotive force or emf, that is proportional to the temperature difference, dT, between a "hot junction" where the temperature, Th, is measured and a "cold junction" where a reference temperature, Tc, is known. However, the relationship between the emf and temperature is not quite linear. To provide an accurate scheme relating voltage to temperature, NIST publishes a series of polynomials for different voltage ranges. These are shown in Figure 11.18 for a Type J thermocouple (iron-constantan). The voltages are in millivolt units, and the resulting temperature is in °C. The temperature computed is for a thermocouple with reference junction at 0°C, so a different reference junction temperature must be added to the result.

```
dT = 19.53V - 1.229V^2 - 1.075V^3 - 0.5909V^4
-0.1726V^5 - 0.02813V^6 - 2.396x10^-3 V^7
-8.382x10^-5 V^8
-8.10 <= V < 0.0 mV
```

```
dT = 19.78V - 0.2001V^2 + 0.01037V^3 - 2.550x10^-4 V^4
+ 3.585x10^-6 V^5 - 5.344x10^-8 V^6 + 5.100x10^-10 V^7
0.0 <= V < 42.92 mV
```

```
dT = -3114.0 + 300.5V - 9.948V^2 + 0.1703V^3 - 1.430x10^-4 V^4
+ 4.739x10^-6 V^5
42.92 <= V < 69.55 mV
```

### FIGURE 11.18 Polynomial relationships between voltage and temperature for a Type J thermocouple with 0°C reference junction.

```
Option Explicit
Function TypeJ(mv)
    If mv < -4.6 Then
        TypeJ = "mv out of range low"
    ElseIf -4.6 <= mv < 0 Then
        TypeJ = 0.193 mv - 1.229 + mv ^ 2 - 0.075 + mv ^ 3
        - 0.002194 mv ^ 4 + 0.000083 mv ^ 5 - 0.0000003 mv ^ 6
    ElseIf 0 <= mv < 760 Then
        TypeJ = 19.789 + mv * 0.0001 * 2 * 0.001037 * mv ^ 3 - 3
        - 0.000000344 * mv ^ 4 + 6 * 6 - 0.0000000051 * mv ^ 7
    ElseIf 760 <= mv < 1200 Then
        TypeJ = 312 + 305 mv - 9 * mv ^ 4 + mv ^ 2 -
        0.000004759 * mv ^ 3 + 0.00143 * mv ^ 4 -
        0.000000479 * mv ^ 5
    Else
        TypeJ = "mv out of range high"
    End If
End Function
```

| | B | C | D |
|---|---|---|---|
| 1 | Voltage | Temperature | |
| 2 | (mv) | (°C) | |
| 3 | | | |
| 4 | 5 | 96.8 | |
| 5 | 5 | 95.0 | |
| 6 | 45 | 799.0 | |
| 7 | -70 | mv out of range low | |

| | B | C |
|---|---|---|
| 1 | Voltage | Temperature (°C) |
| 2 | 5 | =TypeJ(B3) |
| 3 | 5 | =TypeJ(B4) |
| 4 | 45 | =TypeJ(B5) |
| 5 | 6 | =TypeJ(B6) |
| 6 | 9 | =TypeJ(B6) |
| 7 | 70 | =TypeJ(B7) |

### FIGURE 11.19 Function for Type J thermocouple.

A VBA function, TypeJ, is shown in Figure 11.19 along with several examples of its application on the spreadsheet. The small coefficients from Figure 11.18 were entered in exponential format in the VBE, e.g., 2.396e-3, but they are reformatted automatically as shown in the figure. Since the type of the function is not declared, by default it is a Variant type. For this reason, the returns from the function can be either numerical or text, as shown.

The final selection structure in VBA is called Select-Case. It is similar to the multi-alternative If, but it doesn't require that the condition tests occur in any order. The general syntax is

```
select Case test expression
    case list1
        code block 1
    case list2
        code block 2
        .
        .
    case Else
        else code block
End Select
```

A typical application for the Select-Case is that of a menu with a number of choices. In the example shown in Figure 11.20, a temperature in °C is provided by the user via an InputBox statement. Then, the user inputs a choice for another unit of temperature, and the Select-Case carries out the appropriate conversion to that unit. Finally, the result is displayed in a message box. Two examples of execution of the TempConvert Sub are shown in Figure 11.21.

```
Option Explicit
Sub TempConvert()
Dim Choice As String, TempIn As Double, TempOut
TempIn = InputBox("Enter temperature in degC: ")
Choice = InputBox("Enter your choice of choice: " & vbCrLf & _
"A: degF" & vbCrLf & _
"B: K" & vbCrLf & _
"C: degR" & vbCrLf)
choice = UCase(choice)
Select Case Choice
Case "A"
TempOut = 1.8 * TempIn + 32
Case "B"
TempOut = TempIn + 273.15
Case "C"
TempOut = 1.8 * TempIn + 491.67
End Select
MsgBox TempOut
End Sub
```

### FIGURE 11.20 Example of Select-Case for temperature conversion from °C.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_354_0.png)

### FIGURE 11.21 Two examples of the TempConvert Sub.

## 11.5.2 REPETITION STRUCTURES

Iteration or looping is an essential element in programming languages. VBA provides two structures to accomplish repetition: a general Do-Loop and a count-controlled For-Next. You have seen examples of these previously in the text, but now we will introduce them in detail. The distinction between the two, and what governs your choice of which to use, is whether you know the number of iterations that the loop will perform ahead of time or not.

### 11.5.2.1 The Do-Loop Structure

The form of the Do-Loop structure that we recommend has the following syntax:

```
Do
pre-test code
If condition Then Exit Do
post-test code
Loop
```

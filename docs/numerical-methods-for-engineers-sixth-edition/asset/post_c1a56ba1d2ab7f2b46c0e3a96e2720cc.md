
![](img/fc7b42e05f5134f23c6670046af93d32_444_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_444_1.png)

Solution. An expression for power for the circuit can be derived from Kirchhoff's laws as

P(R_a) = \frac{[\frac{V R_3 R_a}{R_1(R_a + R_2 + R_3) + R_3 R_2 + R_3 R_a}]^2}{R_a} \quad (16.11)

Substituting the parameter values gives the plot shown in Fig. 16.9. Notice that a maximum power transfer occurs at a resistance of about 16 \(\Omega\).

We will solve this problem in two ways with the Excel spreadsheet. First, we will employ trial-and-error and the Solver option. Then, we will develop a Visual Basic macro program to perform the sensitivity analysis.

(a) An Excel spreadsheet to implement Eq. (16.11) is shown in Fig. 16.10. As indicated, Eq. (16.11) can be entered into cell B9. Then the value of R_a (cell B8) can be varied in a trial-and-error fashion until a maximum power was determined. For this example, the result is a power of 30.03 W and a potentiometer setting of R_a = 16.44 \(\Omega\).

A superior approach involves using the Solver option from the spreadsheet's Tools menu. At this point a dialogue box will be displayed, querying you for pertinent information. The pertinent cells of the Solver dialogue box would be filled out as

| Set target cell: | B9 |
|---|---|
| Equal to | Max |
| By changing cells | B8 |

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 1 | Maximum Power Transfer | | | | | | | |
| 2 | | | | | | | | |
| 3 | V | 80 | | | | | | |
| 4 | Res1 | 8 | | | | | | |
| 5 | Res2 | 12 | | | | | | |
| 6 | Res3 | 10 | | | | | | |
| 7 | | | | | | | | |
| 8 | Ra | 16.44444 | | | | | | |
| 9 | P(Ra) | 30.03003 | | | | | | |
| 10 | | | | | | | | |

FIGURE 16.10 Excel determination of maximum power across a potentiometer using trial and error.

When the OK button is selected, a dialogue box will open with a report on the success of the operation. For the present case, the Solver obtains the same correct solution shown in Fig. 16.10.

(b) Now, although the foregoing approach is excellent for a single evaluation, it is not convenient for cases where multiple optimizations would be employed. Such would be the case for the second part of this application, where we are interested in determining how the maximum power varies for different voltage settings. Of course, the Solver could be invoked multiple times for different parameter values, but this would be inefficient. A preferable course would involve developing a macro function to come up with the optimum.

Such a function is listed in Fig. 16.11. Notice how closely it resembles the golden-section-search pseudocode previously presented in Fig. 13.5. In addition, notice that a function must also be defined to compute power according to Eq. (16.11).

An Excel spreadsheet utilizing this macro to evaluate the sensitivity of the solution to voltage is given in Fig. 16.12. A column of values is set up that spans the range of V’s (that is, from 45 to 105 V). A function call to the macro is written in cell B9 that references the adjacent value of V (the 45 in A9). In addition, the other parameters in the function argument are also included. Notice that, whereas the reference to V is relative, the references to the lower and upper guesses and the resistances are absolute (that is, including leading $). This was done so that when the formula is copied down, the absolute references stay fixed, whereas the relative reference corresponds to the voltage in the same row. A similar strategy is used to place Eq. (16.11) in cell C9.

When the formulas are copied downward, the result is as shown in Fig. 16.12. The maximum power can be plotted to visualize the impact of voltage variations. As seen in Fig. 16.13, the power increases with V.

The results for the corresponding potentiometer settings (R_a) are more interesting. The spreadsheet indicates that the same setting, 16.44 Ω, results in maximum power. Such a result might be difficult to intuit based on casual inspection of Eq. (16.11).

FIGURE 16.11
Excel macro written in Visual
Basic to determine a maximum
with the golden-section search.

```
Option Explicit
Function Golden(xlow, xhigh, R1, R2, R3, V)
    Dim iter As Integer, maxit As Integer, ea As Double, es As Double
    Dim f1 As Double, x1 As Double, x2 As Double, d As Double, xL As Double
    Dim xU As Double, f2 As Double, xopt As Double, fx As Double
    Const R As Double = (5 ^ 0.5 - 1) / 2
    maxit = 50
    es = 0.001
    xL = xlow
    xU = xhigh
    iter = 0
    d = R * (xU - xL)
    x1 = xL + d
    x2 = xU - d
    f1 = f(x1, R1, R2, R3, V)
    f2 = f(x2, R1, R2, R3, V)
    If f1 > f2 Then
        xopt = x1
        fx = f1
    Else
        xopt = x2
        fx = f2
    End If
    Do
        d = R * d
        If f1 > f2 Then
            xL = x1
            x1 = x2
            x2 = xU - d
            f2 = f1
            f1 = f(x1, R1, R2, R3, V)
        Else
            xU = x2
            x2 = x1
            x1 = xL + d
            f1 = f2
            f2 = f(x2, R1, R2, R3, V)
        End If
        iter = iter + 1
        If f1 > f2 Then
            xopt = x1
            fx = f1
        Else
            xopt = x2
            fx = f2
        End If
        If es <= 0 Then ea = (1 - R) * Abs((xU - xL) / xopt) * 100
        If ea < es Or iter >= maxit Then Exit Do
    Loop
    Golden = xopt
End Function

Function f(Ra, R1, R2, R3, V)
f = (V * R3 * Ra / (R1 * (Ra + R2 + R3) + R3 * Ra + R3 * R2)) ^ 2 / Ra
End Function
```

| A | B | C | D |
|---|---|---|---|
| Maximum Power Transfer | | | |
| R1 | 8 | | |
| R2 | 12 | | |
| R3 | 10 | | |
| Rmin | 0.1 | | |
| Rmax | 100 | | |
| | | | |
| 45 | 16.444444 | 9.501689 | |
| 60 | 16.444444 | 16.892189 | |
| 75 | 16.444444 | 26.39358 | |
| 90 | 16.444444 | 38.00676 | |
| 105 | 16.444444 | 51.73142 | |

Call to Visual Basic macro function

= Golden($B$6,$B$7,$B$5,$B$4,$B$5,$B$5,A9)

Power calculation

=(A9*B$5*B9/(B$5*3+(B9*$B$4+$B$5)+$B$5*B9+$B$5*3*$B$4))^2/B9

FIGURE 16.12 Excel spreadsheet to implement a sensitivity analysis of the maximum power to variations of voltage. This routine accesses the macro program for golden-section search from Fig. 16.11.

![](img/fc7b42e05f5134f23c6670046af93d32_447_0.png)

FIGURE 16.13 Results of sensitivity analysis of the effect of voltage variations on maximum power.

![](img/fc7b42e05f5134f23c6670046af93d32_448_0.png)

FIGURE 16.14 (a) An unloaded spring attached to a wall mount. (b) Application of a horizontal force stretches the spring where the relationship between force and displacement is described by Hooke's law.

![](img/fc7b42e05f5134f23c6670046af93d32_448_1.png)

FIGURE 16.15 A two-spring system: [a] unloaded, and [b] loaded.

Background. As in Figure 16.14a, an unloaded spring can be attached to a wall mount. When a horizontal force is applied, the spring stretches. The displacement is related to the force by Hooke's law, F = kx. The potential energy of the deformed state consists of the difference between the strain energy of the spring and the work done by the force,

PE(x) = 0.5kx^2 - Fx

Equation (16.12) defines a parabola. Since the potential energy will be at a minimum at equilibrium, the solution for displacement can be viewed as a one-dimensional optimization problem. Because this equation is so easy to differentiate, we can solve for the displacement as $x = F/k$. For example, if $k = 2$ N/cm and $F = 5$ N, $x = 5N / (2 N/cm) = 2.5$ cm.

A more interesting two-dimensional case is shown in Figure 16.15. In this system, there are two degrees of freedom in that the system can move both horizontally and vertically. In the same way that we approached the one-dimensional system, the equilibrium deformations are the values of $x_1$ and $x_2$ that minimize the potential energy,

```
PE(x_1, x_2) = 0.5k_a \left( \sqrt{x_1^2 + (L_a - x_2)^2} - L_a \right)^2 + 0.5k_b \left( \sqrt{x_1^2 + (L_b + x_2)^2} - L_b \right)^2 - F_1 x_1 - F_2 x_2 \quad (16.13)
```

If the parameters are $k_a = 9$ N/cm, $k_b = 2$ N/cm, $L_a = 10$ cm, $L_b = 10$ cm, $F_1 = 2$ N, and $F_2 = 4$ N, solve for the displacements and the potential energy.

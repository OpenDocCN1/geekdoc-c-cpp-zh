```
Option Explicit
Function Bisect(x1, xh, n)
    Dim xm, i
    If f(x1) * f(xh) > 0 Then
        Bisect = "initial estimates do not bracket solution"
    Else
        For i = 1 To n
            xm = (x1 + xh) / 2
            If f(x1) * f(xm) > 0 Then
                x1 = xm
            Else
                xh = xm
            End If
        Next i
        Bisect = xm
    End If
End Function
```

# FIGURE 11.28 Function to implement the bisection method.

You note in the pseudocode that reference is made to a generic function, f(x). This will have to be supplied separately. A VBA Function, based on the pseudocode, is shown in Figure 11.28. To check whether f(x) and f(xi) have the same sign, we use their product, testing whether that is greater than zero. If this test is True, the function name is assigned an error message. Note: the function is a variant type by default, so Bisect can take on different type values. If the test is False, the For-Next loop is entered. It is a simple loop with the midpoint, xm, computed. This is followed by testing whether f(xi) and f(xm) have the same sign. If so, xi is assigned the value of xm. If the test fails, it is assumed that f(xi) and f(xm) have the same sign, and xi is assigned the value of xm. The loop is then repeated. Finally, when the loop is exited, the last value of xm is assigned to Bisect and the function is returned.

To test the Bisect function, we could do so from VBA, but it would be more common to invoke the function from the spreadsheet. Figure 11.29 illustrates the additional VBA code for the function f and the implementation on the spreadsheet.

```
Function f(h)
    Dim Pi, R, V
    Pi = 4 * Atn(1)
    R = Range("radius").Value
    V = Range("V").Value
    f = h ^ 3 - 3 * R * h ^ 2 + 3 * V / Pi
End Function
```

| | B | C |
|---|---|---|
| 2 | radius | 5 | m |
| 3 | V | 200 | m³ |
| 4 | hL | 0 | m |
| 5 | hH | 10 | m |
| 6 | n | 20 | |
| 8 | h_soln | 4.206 | m |

| | B | C |
|---|---|---|
| 8 | =Bisect(f(L,hH,n)) | m |

# FIGURE 11.29 Function f for the spherical tank equation and implementation on the spreadsheet.
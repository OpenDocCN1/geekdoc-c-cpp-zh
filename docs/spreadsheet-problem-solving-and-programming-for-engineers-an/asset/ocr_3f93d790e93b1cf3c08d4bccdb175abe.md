![](bbox=[0.32, 0.09, 0.72, 0.33])

# **FIGURE 7.29** Trapezoidal rule scheme for quadrature.

The spreadsheet solution for this example for \(0 \le t \le \pi/2\) is shown in Figure 7.30. In this case, 100 intervals are used, the trapezoidal areas are computed for each interval, and a running sum approximates the integral up to the end of each interval, including the final \(t = \pi/2\). For this example, there happens to be an analytical solution for the integral.

\(y(t) = \int_0^t t \cos(t) dt = \cos(t) + t \sin(t) - 1\)
\(y\left(\frac{\pi}{2}\right) = \frac{\pi}{2} - 1 \equiv 0.5708\)
(7.22)

and we can see that our approximate result in Figure 7.30 is accurate. If better accuracy is desired, we could divide the integration range into smaller intervals.

| A | B | C | D | E |
|---|---|---|---|---|
| t | 1.5708 | | | |
| n | 100 | | | |
| | | | | |
| t | f(t) | Trapezoid | Sum | |
| 0 | 0.00000 | | 0.00000 | |
| 0.0157 | 0.01571 | 0.00012 | 0.00012 |
| 0.0314 | 0.03140 | 0.00037 | 0.00049 |
| 0.0471 | 0.04707 | 0.00065 | 0.00114 |
| 0.0628 | 0.06271 | 0.00096 | 0.00210 |
| | | | | |
| ... | ... | ... | ... | ... |
| 100 | 1.4923 | 0.11708 | 0.00201 | 0.56607 |
| 101 | 1.5080 | 0.09469 | 0.00166 | 0.56773 |
| 102 | 1.5237 | 0.07220 | 0.00130 | 0.56903 |
| 103 | 1.5394 | 0.04835 | 0.00094 | 0.56998 |
| 104 | 1.5551 | 0.02443 | 0.00057 | 0.57056 |
| 105 | 1.5708 | 0.00000 | 0.00019 | 0.57074 |

| A | B | C | D | E |
|---|---|---|---|---|
| t | =PI()/2 | | | |
| n | 100 | | | |
| | | | | |
| t | f(t) | Trapezoid | Sum | |
| 0 | =B5*COS(B5) | | 0 | |
| =B5+$B$1 | =B6*COS(B6) | =C5/2+C6/2*($B$6-$B$5) | =D6+E5 | |
| =B6+$B$1 | =B7*COS(B7) | =C6/2+C7/2*($B$7-$B$6) | =D7+E6 | |
| =B7+$B$1 | =B8*COS(B8) | =C7/2+C8/2*($B$8-$B$7) | =D8+E7 | |
| =B8+$B$1 | =B9*COS(B9) | =C8/2+C9/2*($B$9-$B$8) | =D9+E8 | |

# **FIGURE 7.30** Trapezoidal rule solution of Equation 7.20 for \(0 \le t \le \pi/2\) with 100 intervals.

Finally, the four slope estimates are combined to yield an average slope. This average slope is then used to make the final prediction at the end of the interval.

\(\phi = \frac{1}{6}[3 + 2(3.510611) + 2(3.446785) + 4.105603] = 3.503399\)

\(y(0.5) = 2 + 3.503399(0.5) = 3.751699\)

which compares favorably with the true solution of 3.751521.

## 25.3.4 Higher-Order Runge-Kutta Methods

Where more accurate results are required, Butcher's (1964) fifth-order RK method is recommended:

```
\(y_{i+1} = y_i + \frac{1}{90}(7k_1 + 32k_3 + 12k_4 + 32k_5 + 7k_6)h\)
```

where

```
\(k_1 = f(x_i, y_i)\)
\(k_2 = f(x_i + \frac{1}{4}h, y_i + \frac{1}{4}k_1 h)\)
\(k_3 = f(x_i + \frac{1}{4}h, y_i + \frac{1}{8}k_1 h + \frac{1}{8}k_2 h)\)
\(k_4 = f(x_i + \frac{1}{2}h, y_i - \frac{1}{2}k_2 h + k_3 h)\)
\(k_5 = f(x_i + \frac{3}{4}h, y_i + \frac{3}{16}k_1 h + \frac{9}{16}k_4 h)\)
\(k_6 = f(x_i + h, y_i - \frac{3}{7}k_1 h + \frac{2}{7}k_2 h + \frac{12}{7}k_3 h - \frac{12}{7}k_4 h + \frac{8}{7}k_5 h)\)
```

Note the similarity between Butcher's method and Boole's Rule in Table 21.2. Higher-order RK formulas such as Butcher's method are available, but in general, beyond fourth-order methods the gain in accuracy is offset by the added computational effort and complexity.

## EXAMPLE 25.8 Comparison of Runge-Kutta Methods

Problem Statement. Use first- through fifth-order RK methods to solve

```
\(f(x, y) = 4e^{0.8x} - 0.5y\)
```

with y(0) = 2 from x = 0 to x = 4 with various step sizes. Compare the accuracy of the various methods for the result at x = 4 based on the exact answer of y(4) = 75.33896.

Solution. The computation is performed using Euler's, the noniterative Heun, the third-order RK [Eq. (25.39)], the classical fourth-order RK, and Butcher's fifth-order RK

![](img/fc7b42e05f5134f23c6670046af93d32_757_0.png)

## FIGURE 25.16 Comparison of percent relative error versus computational effort for first through fifth-order RK methods.

methods. The results are presented in Fig. 25.16, where we have plotted the absolute value of the percent relative error versus the computational effort. This latter quantity is equivalent to the number of function evaluations required to attain the result, as in

```
Effort = n_f (b - a) / h (E25.8.1)
```

where n_f = the number of function evaluations involved in the particular RK computation. For orders <= 4, n_f is equal to the order of the method. However, note that Butcher's fifth-order technique requires six function evaluations [Eq. (25.4a) through (25.4f)]. The quantity (b - a)/h is the total integration interval divided by the step size-that is, it is the number of applications of the RK technique required to obtain the result. Thus, because the function evaluations are usually the primary time-consuming steps, Eq. (E25.8.1) provides a rough measure of the run time required to attain the answer.

Inspection of Fig. 25.16 leads to a number of conclusions: first, that the higher-order methods attain better accuracy for the same computational effort and, second, that the gain in accuracy for the additional effort tends to diminish after a point. (Notice that the curves drop rapidly at first and then tend to level off.)

Example 25.8 and Fig. 25.16 might lead one to conclude that higher-order RK techniques are always the preferred methods. However, other factors such as programming

```
SUB RK4 (x, y, h, ynew)
CALL Derivs(x, y, k1)
ym = y + k1 · h/2
CALL Derivs(x + h/2, ym, k2)
ym = y + k2 · h/2
CALL Derivs(x + h/2, ym, k3)
ye = y + k3 · h
CALL Derivs(x + h, ye, k4)
slope = (k1 + 2(k2 + k3) + k4)/6
ynew = y + slope · h
x = x + h
END SUB
```

## FIGURE 25.17 Pseudocode to determine a single step of the fourth-order RK method.

costs and the accuracy requirements of the problem also must be considered when choosing a solution technique. Such trade-offs will be explored in detail in the engineering applications in Chap. 28 and in the epilogue for Part Seven.

## 25.3.5 Computer Algorithms for Runge-Kutta Methods

As with all the methods covered in this chapter, the RK techniques fit nicely into the general algorithm embodied in Fig. 25.7. Figure 25.17 presents pseudocode to determine the slope of the classic fourth-order RK method [Eq. (25.40)]. Subroutines to compute slopes for all of the other versions can be easily programmed in a similar fashion.

## 25.4 SYSTEMS OF EQUATIONS

Many practical problems in engineering and science require the solution of a system of simultaneous ordinary differential equations rather than a single equation. Such systems may be represented generally as

```
dy1/dx = f1(x, y1, y2,..., yn)
dy2/dx = f2(x, y1, y2,..., yn)
.
.
.
dyn/dx = fn(x, y1, y2,..., yn)
```

The solution of such a system requires that n initial conditions be known at the starting value of x.

### 25.4.1 Euler's Method

All the methods discussed in this chapter for single equations can be extended to the system shown above. Engineering applications can involve thousands of simultaneous equations. In each case, the procedure for solving a system of equations simply involves applying the one-step technique for every equation at each step before proceeding to the next step. This is best illustrated by the following example for the simple Euler's method.

### EXAMPLE 25.9 Solving Systems of ODEs Using Euler's Method

Problem Statement. Solve the following set of differential equations using Euler's method, assuming that at x = 0, y1 = 4, and y2 = 6. Integrate to x = 2 with a step size of 0.5.

dy1/dx = -0.5y1      dy2/dx = 4 - 0.3y2 - 0.1y1

Solution. Euler's method is implemented for each variable as in Eq. (25.2):

y1(0.5) = 4 + [-0.5(4)]0.5 = 3
y2(0.5) = 6 + [4 - 0.3(6) - 0.1(4)]0.5 = 6.9

Note that y1(0) = 4 is used in the second equation rather than the y1(0.5) = 3 computed with the first equation. Proceeding in a like manner gives

| x | y1 | y2 |
|---|---|---|
| 0 | 4 | 6 |
| 0.5 | 3 | 6.9 |
| 1.0 | 2.25 | 7.715 |
| 1.5 | 1.6875 | 8.44525 |
| 2.0 | 1.265625 | 9.094087 |

### 25.4.2 Runge-Kutta Methods

Note that any of the higher-order RK methods in this chapter can be applied to systems of equations. However, care must be taken in determining the slopes. Figure 25.15 is helpful in visualizing the proper way to do this for the fourth-order method. That is, we first develop slopes for all variables at the initial value. These slopes (a set of k1's) are then used to make predictions of the dependent variable at the midpoint of the interval. These midpoint values are in turn used to compute a set of slopes at the midpoint (the k2's). These new slopes are then taken back to the starting point to make another set of midpoint predictions that lead to new slope predictions at the midpoint (the k3's). These are then employed to make predictions at the end of the interval that are used to develop slopes at the end of the interval (the k4's). Finally, the k's are combined into a set of increment functions [as in Eq. (25.40)] and brought back to the beginning to make the final prediction. The following example illustrates the approach.

### EXAMPLE 25.10 Solving Systems of ODEs Using the Fourth-Order RK Method

Problem Statement. Use the fourth-order RK method to solve the ODEs from Example 25.9.

Solution. First, we must solve for all the slopes at the beginning of the interval:

```
$$k_{1,1} = f_1(0, 4, 6) = -0.5(4) = -2$$
$$k_{1,2} = f_2(0, 4, 6) = 4 - 0.3(6) - 0.1(4) = 1.8$$
```

where \(k_{i,j}\) is the \(i\)th value of \(k\) for the \(j\)th dependent variable. Next, we must calculate the first values of \(y_1\) and \(y_2\) at the midpoint:

```
$$y_1 + k_{1,1} \frac{h}{2} = 4 + (-2) \frac{0.5}{2} = 3.5$$
$$y_2 + k_{1,2} \frac{h}{2} = 6 + (1.8) \frac{0.5}{2} = 6.45$$
```

which can be used to compute the first set of midpoint slopes,

```
$$k_{2,1} = f_1(0.25, 3.5, 6.45) = -1.75$$
$$k_{2,2} = f_2(0.25, 3.5, 6.45) = 1.715$$
```

These are used to determine the second set of midpoint predictions,

```
$$y_1 + k_{2,1} \frac{h}{2} = 4 + (-1.75) \frac{0.5}{2} = 3.5625$$
$$y_2 + k_{2,2} \frac{h}{2} = 6 + (1.715) \frac{0.5}{2} = 6.42875$$
```

which can be used to compute the second set of midpoint slopes,

```
$$k_{3,1} = f_1(0.25, 3.5625, 6.42875) = -1.78125$$
$$k_{3,2} = f_2(0.25, 3.5625, 6.42875) = 1.715125$$
```

These are used to determine the predictions at the end of the interval

```
$$y_1 + k_{3,1} h = 4 + (-1.78125)(0.5) = 3.109375$$
$$y_2 + k_{3,2} h = 6 + (1.715125)(0.5) = 6.857563$$
```

which can be used to compute the endpoint slopes,

```
$$k_{4,1} = f_1(0.5, 3.109375, 6.857563) = -1.554688$$
$$k_{4,2} = f_2(0.5, 3.109375, 6.857563) = 1.631794$$
```

The values of \(k\) can then be used to compute [Eq. (25.40)]:

```
$$y_1(0.5) = 4 + \frac{1}{6} [-2 + 2(-1.75 - 1.78125) - 1.554688]0.5 = 3.115234$$
$$y_2(0.5) = 6 + \frac{1}{6} [1.8 + 2(1.715 + 1.715125) + 1.631794]0.5 = 6.857670$$
```

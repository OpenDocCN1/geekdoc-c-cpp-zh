
to the right of the $h_l$ and $h_m$ values for the corresponding evaluations. Cell G9 contains the simple formula to compute the midpoint of $h_l$ and $h_m$, the $h_m$ value. By examining the $f(h_l)$ and $f(h_m)$ values in Figure 7.7, we see that they are of opposite sign. Considering Figures 7.3-7.5, this is good news. As we would expect from our physical example, there is a solution in the interval. We also note that the sign of the $f(h_m)$ value is the same as the $f(h_l)$ value. Based on our previous discussion, it appears that, for the second iteration, $h_m$ should replace $h_l$.

Before we consider entering the second row of the table, the operational row, we should note that this might not always be the case; in other words, it is possible that $h_m$ should replace $h_l$ instead. For example, if we specified a volume of 400 m^3, $f(h_l)$ and $f(h_m)$ would have the same sign, of +132 and +382 approximately and respectively. Our second row must reflect this possibility.

If we look at the cell just below the initial value of $h_l$, C10, we see that it will either contain the value from the cell above, the same left side of the bracket, or the $h_m$ value, a new left side. The latter will take place if the sign of $f(h_l)$ is the same as that of $f(h_m)$. We can implement this choice in cell C10 by using Excel's IF Function as

```
IF(D9 * H9>0,G9,C9)
```

Note that the product of cells D9 and H9 will be positive if the $f(h_l)$ and $f(h_m)$ values are both either positive or negative. We can apply the same logic for the $h_r$ and the formula will be

```
IF(F9 * H9>0,G9,E9)
```

The formula for the $f(x)$ values and the midpoint formula in cell G9 can be copied down to row 10. The result is shown in Figure 7.8. Here you will see that we opted for a simple increment formula in cell B8 for the iteration number. The other formulas follow our discussion above. It is evident that, for the third iteration, 2.5 should replace 0 as the value for $h_l$.

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 8 | Iteration | h_l | f(h_l) | h_m | f(h_m) | h_r | f(h_r) | |
| 9 | 1 | 0 | 190.986 | 10 | -309.014 | 5 | -59.014 | |
| 10 | 2 | 0 | 190.986 | 5 | -59.014 | 2.5 | 112.861 | |

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_201_0.png)

FIGURE 7.8 Implementing the first operational row of the bisection method showing results and formulas.

| Iteration | h_l | f(h_l) | h_u | f(h_u) | h_m | f(h_m) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 190.986 | 10 | -309.014 | 5 | -59.014 |
| 2 | 0 | 190.986 | 5 | -59.014 | 2.5 | 112.861 |
| 3 | 2.5 | 112.861 | 5 | -59.014 | 3.75 | 32.783 |
| 4 | 3.75 | 32.783 | 5 | -59.014 | 4.375 | -12.383 |
| 5 | 3.75 | 32.783 | 4.375 | -12.383 | 4.0625 | 10.474 |
| 6 | 4.0625 | 10.474 | 4.375 | -12.383 | 4.21875 | -0.907 |
| 15 | 4.20593 | 0.040 | 4.20654 | -0.004 | 4.20624 | 0.018 |
| 16 | 4.20624 | 0.018 | 4.20654 | -0.004 | 4.20639 | 0.007 |
| 17 | 4.20639 | 0.007 | 4.20654 | -0.0043 | 4.20647 | 0.001 |
| 18 | 4.20647 | 0.001 | 4.20654 | -0.0015 | 4.20650 | -0.002 |
| 19 | 4.20647 | 0.001 | 4.20650 | -0.0015 | 4.20649 | 0.000 |
| 20 | 4.20647 | 0.001 | 4.20649 | -0.0001 | 4.20648 | 0.001 |

FIGURE 7.9 Complete bisection table with 20 iterations.

Now that we have a fully operational row for iteration 2, we can copy that row downward for the desired number of iterations of the bisection method. Here, based on our prior calculations, we choose 20 iterations. The results are summarized in Figure 7.9. From the table, you can see that the original equation errors are in the hundreds, and the final ones are around one thousandth. This is a reduction of five orders of magnitude. And our original bracket width of 10 has been reduced to one part in 100,000, giving us our expected reduction of one part in a million. We can use the final h_m value of 4.20468 m as our close approximation to the solution of the equation.

The finishing touch for our solution of the spherical tank equation is to enter a pointer formula to cell C28 in our depth cell, C4.

```
C4: =G28
```

It is notable that this is a “five” solution. What do we mean by that? By changing the volume cell to 400 m³, the depth cell displays 6.843 m automatically. Now that we have a computational “engine” that provides the solution for a given volume of liquid, we can add a case study to produce all the depth values for a set of evenly spaced volume values. Figure 7.10 summarizes this case study that employs the Data Table feature of Excel illustrated in Chapter 5.

For the given tank, the total volume is calculated as

$$V_t = \frac{4}{3} \pi R^3 = 523.6 m^3$$ (7.4)

Given this value, we have chosen intervals of 1 m³ which require 523 solutions of the nonlinear algebraic equation. The results on the spreadsheet could then be used to calibrate a level-measuring device, although not all values might be required. The figure also includes a plot of depth versus volume produced from the data table.

| J | K |
|---|---|
| Volume m³ | Depth - m |
| 4.206 | |
| 1 | 0.254 |
| 2 | 0.361 |
| 3 | 0.444 |
| 4 | 0.513 |
| 5 | 0.575 |

| J | K |
|---|---|
| Volume | Depth - m |
| | [depth] |

| | | |
|---|---|---|
| 518 | 516 | 9.287 |
| 519 | 517 | 9.337 |
| 520 | 518 | 9.390 |
| 521 | 519 | 9.449 |
| 522 | 520 | 9.513 |
| 523 | 521 | 9.588 |
| 524 | 522 | 9.677 |
| 525 | 523 | 9.803 |

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_203_0.png)

FIGURE 7.10 Case study of liquid depth versus evenly spaced values of volume.

It should be noted that, with minimal modifications, the implementation of bisection on the spreadsheet could be adapted to the solution of a different nonlinear algebraic equation. This would be accomplished by replacing one of the formulas, such as that in cell D9, with the new equation, copying this new formula throughout the table, and adjusting the initial $h_l$ (or now $x_l$) and $h_u$ (or now $x_u$) values. Of course, the basic data at the top of the spreadsheet and any case study would have to be replaced. This adaptation will be appropriate for certain problems at the end of this chapter.

There are other bracketing methods. One of the most common is false position (also known as regula falsi). This method uses a straight line between the points $(x_l, f(x_l))$ and $(x_u, f(x_u))$ with the next solution estimated where the line intersects the $f(x) = 0$ axis. This method may converge more quickly to the solution, but it may not, depending on the shape of the function between the two guesses. Additionally, the method does not provide a predictable error bound for the solution as does bisection. We choose not to illustrate false position here, although its "live" solution is a minor modification of our bisection spreadsheet technique. Rather, we include it in one of the end-of-the-chapter problems.

### 7.1.2 OPEN METHODS – NEWTON-RAPHSON

The Newton-Raphson method is the most common open technique for solving nonlinear algebraic equations. It requires only one initial solution estimate, and one needs to supply the derivative function, $f'(x)$. If that function is difficult or

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_204_0.png)

FIGURE 7.11 Schematic description of the Newton-Raphson method.

impossible to determine, there is a modification using a numerical approximation to the derivative. This is called the *modified secant method*.

The basis for the Newton-Raphson method is depicted in Figure 7.11. For an initial estimate, \(x_0\), a tangent line to the point \([x_0, f(x_0)]\) is extended to the \(f(x) = 0\) line to determine \(x_1\). To do this, we need the slope of that line, \(f'(x_0)\). The formula that encapsulates this from the \(i^{th}\) to the \((i+1)^{th}\) iteration is

```
\(x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)}\) (7.5)
```

The method is repeated by extending another tangent line from the point \(\{x_1, f(x_1)\}\) again to the axis to determine \(x_2\). The method is repeated until there is a judgment that there is convergence to the solution. Unlike bisection, we cannot guarantee an interval of convergence given a number of iterations. Typically, we use a relative convergence strategy. This means that we stop the process when the subsequent values of x are not changing significantly. We quantify this as an absolute relative error,

```
\(\epsilon_a = \left| \frac{x_{i+1} - x_i}{x_{i+1}} \right| \times 100\% < \epsilon_s\) (7.6)
```

A typical value of the stopping criterion, \(\epsilon_s\), would be \(1 \times 10^{-6}\), one part in a million.

Next, let's see how to implement the Newton-Raphson method on the spreadsheet. To do that, we continue Example 7.1.

Creating a “live” solution of the spherical tank equation with the Newton-Raphson method is actually simpler than for the bisection method. We first need

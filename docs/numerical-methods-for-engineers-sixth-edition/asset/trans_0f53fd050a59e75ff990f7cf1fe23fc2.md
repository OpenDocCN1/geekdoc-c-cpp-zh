

and the approximate errors can be evaluated by Eqs. (7.37) and (7.38),

$|e_{a,r}| = \frac{0.3558}{-0.6442} \times 100\% = 55.23\% \quad |e_{a,s}| = \frac{1.1381}{0.1381} \times 100\% = 824.1\%$

Next, the computation is repeated using the revised values for $r$ and $s$. Applying Eqs. (7.32) and (7.36) yields

$b_5 = 1 \quad b_4 = -4.1442 \quad b_3 = 5.5578 \quad b_2 = -2.0276 \quad b_1 = -1.8013 \quad b_0 = 2.1304 \quad c_5 = 1 \quad c_4 = -4.7884 \quad c_3 = 8.7806 \quad c_2 = -8.3454 \quad c_1 = 4.7874$

Therefore, we must solve

$-8.3454\Delta r + 8.7806\Delta s = 1.8013$

$4.7874\Delta r - 8.3454\Delta s = -2.1304$

for $\Delta r = 0.1331$ and $\Delta s = 0.3316$, which can be used to correct the root estimates as

$r = -0.6442 + 0.1331 = -0.5111 \quad |e_{a,r}| = 26.0\%$

$s = 0.1381 + 0.3316 = 0.4697 \quad |e_{a,s}| = 70.6\%$

The computation can be continued, with the result that after four iterations the method converges on values of $r = -0.5$ ($|e_{a,r}| = 0.063\%$) and $s = 0.5$ ($|e_{a,s}| = 0.040\%$). Equation (7.39) can then be employed to evaluate the roots as

$x = \frac{-0.5 \pm \sqrt{(-0.5)^2 + 4(0.5)}}{2} = 0.5, -1.0$

At this point, the quotient is the cubic equation

$f(x) = x^3 - 4x^2 + 5.25x - 2.5$

Bairstow's method can be applied to this polynomial using the results of the previous step, $r = -0.5$ and $s = 0.5$, as starting guesses. Five iterations yield estimates of $r = 2$ and $s = -1.249$, which can be used to compute

$x = \frac{2 \pm \sqrt{2^2 + 4(-1.249)}}{2} = 1 \pm 0.499i$

At this point, the quotient is a first-order polynomial that can be directly evaluated by Eq. (7.40) to determine the fifth root: 2.

Note that the heart of Bairstow's method is the evaluation of the $b$'s and $c$'s via Eqs. (7.32) and (7.36). One of the primary strengths of the method is the concise way in which these recurrence relationships can be programmed.

Figure 7.5 lists pseudocode to implement Bairstow's method. The heart of the algorithm consists of the loop to evaluate the $b$'s and $c$'s. Also notice that the code to solve the simultaneous equations checks to prevent division by zero. If this is the case, the values of $r$ and $s$ are perturbed slightly and the procedure is begun again. In addition, the algorithm places a user-defined upper limit on the number of iterations (MAXIT) and should be designed to avoid division by zero while calculating the error estimates. Finally, the algorithm requires initial guesses for $r$ and $s$ ($rr$ and $ss$ in the code). If no prior knowledge of the roots exist, they can be set to zero in the calling program.

### (a) Bairstow Algorithm

```
SUB Bairstow(a,nn,es,rr,ss,maxit,re,im,ifer)
DIMENSION b(mn), c(mn)
r = rr; s = ss; n = nn
iter = 0; ea1 = 1; ea2 = 1
DO
  IF n < 3 OR iter >= maxit EXIT
  iter = 0
  DO
    iter = iter + 1
    b(n) = a(n)
    b(n - 1) = a(n - 1) + r * b(n)
    c(n) = b(n)
    c(n - 1) = b(n - 1) + r * c(n)
    DO i = n - 2, 0, -1
      b(i) = a(i) + r * b(i+1) + s * b(i + 2)
      c(i) = b(i) + r * c(i+1) + s * c(i + 2)
    END DO
    det = c(2) * c(2) - c(3) * c(1)
    IF det <> 0 THEN
      dr = (-b(1) * c(2) + b(0) * c(3))/det
      ds = (-b(0) * c(2) + b(1) * c(1))/det
      r = r + dr
      s = s + ds
      IF r<>0 THEN ea1 = ABS(dr/r) * 100
      IF s<>0 THEN ea2 = ABS(ds/s) * 100
    ELSE
      r = r + 1
      s = s + 1
      iter = 0
    END IF
    IF ea1 <= es AND ea2 <= es OR iter >= maxit EXIT
  END DO
  CALL Quadratic(r,s,r1,i1,r2,i2)
  re(n) = r1
  im(n) = i1
  re(n - 1) = r2
  im(n - 1) = i2
  n = n - 2
  DO i = 0, n
    a(i) = b(i + 2)
  END DO
END DO
IF iter < maxit THEN
  IF n = 2 THEN
    r = -a(1)/a(2)
    s = -a(0)/a(2)
    CALL Quadratic(r,s,r1,i1,r2,i2)
    re(n) = r1
    im(n) = i1
    re(n - 1) = r2
    im(n - 1) = i2
  ELSE
    re(n) = -a(0)/a(1)
    im(n) = 0
  END IF
ELSE
  iter = 1
END IF
END Bairstow
```

### (b) Roots of Quadratic Algorithm

```
SUB Quadratic(r,s,r1,i1,r2,i2)
disc = r ^ 2 + 4 * s
IF disc > 0 THEN
  r1 = (r + SQRT(disc))/2
  r2 = (r - SQRT(disc))/2
  i1 = 0
  i2 = 0
ELSE
  r1 = r/2
  r2 = r1
  i1 = SQRT(ABS(disc))/2
  i2 = -i1
END IF
END Quadratic
```

FIGURE 7.5
(a) Algorithm for implementing Bairstow's method, along with (b) an algorithm to determine the roots of a quadratic.

## 7.6 OTHER METHODS

Other methods are available to locate the roots of polynomials. The Jenkins-Traub method (Jenkins and Traub, 1970) is commonly used in software libraries. It is fairly complicated, and a good starting point to understanding it is found in Ralston and Rabinowitz (1978). Laguerre's method, which approximates both real and complex roots and has cubic convergence, is among the best approaches. A complete discussion can be found in Householder (1970). In addition, Press et al. (1992) present a nice algorithm to implement the method.

## 7.7 ROOT LOCATION WITH SOFTWARE PACKAGES

Software packages have great capabilities for locating roots. In this section, we will give you a taste of some of the more useful ones.

### 7.7.1 Excel

A spreadsheet like Excel can be used to locate a root by trial and error. For example, if we want to find a root of

```
f(x) = x - cos x
```

first, you can enter a value for x in a cell. Then set up another cell for f(x) that would obtain its value for f from the first cell. You can then vary the x cell until the f(x) cell approaches zero. This process can be further enhanced by using Excel's plotting capabilities to obtain a good initial guess (Fig. 7.6).

Although Excel does facilitate a trial-and-error approach, it also has two standard tools that can be employed for root location: Goal Seek and Solver. Both these tools can be employed to systematically adjust the initial guesses. Goal Seek is expressly used to drive an equation to a value (in our case, zero) by varying a single parameter.

FIGURE 7.6 A spreadsheet set up to determine the root of f(x) = x - cos x by trial and error. The plot is used to obtain a good initial guess.

![](img/fc7b42e05f5134f23c6670046af93d32_211_0.png)

## EXAMPLE 7.4

### Using Excel's Goal Seek Tool to Locate a Single Root

Problem Statement. Employ Goal Seek to determine the root of the transcendental function

```
f(x) = x - cos x
```

Solution. As in Fig. 7.6, the key to solving a single equation with Excel is creating a cell to hold the value of the function in question and then making the value dependent on another cell. Once this is done, the selection Goal Seek is chosen from the What-If Analysis button on your Data ribbon. At this point a dialogue box will be displayed, asking you to set a cell to a value by changing another cell. For example, suppose that as in Fig. 7.6 your guess is entered in cell A11 and your function result in cell B11. The Goal Seek dialogue box would be filled out as

![](img/fc7b42e05f5134f23c6670046af93d32_212_0.png)

When the OK button is selected, a message box displays the results,

![](img/fc7b42e05f5134f23c6670046af93d32_212_1.png)

The cells on the spreadsheet would also be modified to the new values (as shown in Fig. 7.6).

The Solver tool is more sophisticated than Goal Seek in that (1) it can vary several cells simultaneously and (2) along with driving a target cell to a value, it can minimize and maximize its value. The next example illustrates how it can be used to solve a system of nonlinear equations.

## EXAMPLE 7.5

### Using Excel's Solver for a Nonlinear System

Problem Statement. Recall that in Sec. 6.6 we obtained the solution of the following set of simultaneous equations.

```
u(x, y) = x^2 + xy - 10 = 0
v(x, y) = y + 3xy^2 - 57 = 0
```

Note that a correct pair of roots is x = 2 and y = 3. Use Solver to determine the roots using initial guesses of x = 1 and y = 3.5.

Solution. As shown below, two cells (B1 and B2) can be created to hold the guesses for x and y. The function values themselves, u(x, y) and v(x, y) can then be entered into two other cells (B3 and B4). As can be seen, the initial guesses result in function values that are far from zero.

![](img/fc7b42e05f5134f23c6670046af93d32_213_0.png)

Next, another cell can be created that contains a single value reflecting how close both functions are to zero. One way to do this is to sum the squares of the function values. This is done and the result entered in cell B6. If both functions are at zero, this function value should also be at zero. Further, using the squared functions avoids the possibility that both functions could have the same nonzero value, but with opposite signs. For this case, the target cell (B6) would be zero, but the roots would be incorrect.

Once the spreadsheet is created, the selection Solver is chosen from the Data ribbon.¹ At this point a dialogue box will be displayed, querying you for pertinent information. The pertinent cells of the Solver dialogue box would be filled out as

![](img/fc7b42e05f5134f23c6670046af93d32_213_1.png)

¹Note that you may have to install Solver by choosing Office, Excel Options, Add-Ins. Select Excel Add-Ins from the Manage drop-down box at the bottom of the Excel options menu and click Go. Then, check the Solver box. The Solver then should be installed and a button to access it should appear on your Data ribbon.


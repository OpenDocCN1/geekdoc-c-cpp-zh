
and the calculation is repeated. The results, tabulated below, show that the method converges rapidly on the root, xr = 4:

| i | xr | ea (%) |
|---|---|---|
| 0 | 5 | |
| 1 | 3.976487 | 25.74 |
| 2 | 4.00105 | 0.6139 |
| 3 | 4 | 0.0262 |
| 4 | 4 | 0.0000119 |

Pseudocode to implement Müller's method for real roots is presented in Fig. 7.4. Notice that this routine is set up to take a single initial nonzero guess that is then perturbed to develop the other two guesses. Of course, the algorithm can also be programmed to accommodate three guesses. For languages like Fortran, the code will find complex roots if the proper variables are declared as complex.

### FIGURE 7.4 Pseudocode for Müller's method.

```
SUB Muller(xr, h, eps, maxit)
x2 = xr
x1 = xr + h*xr
x0 = xr - h*xr
DO
  iter = iter + 1
  h0 = x1 - x0
  h1 = x2 - x1
  d0 = (f(x1) - f(x0)) / h0
  d1 = (f(x2) - f(x1)) / h1
  a = (d1 - d0) / (h1 + h0)
  b = a*h1 + d1
  c = f(x2)
  rad = SQRT(b*b - 4*a*c)
  If |b+rad| > |b-rad| THEN
    den = b + rad
  ELSE
    den = b - rad
  END IF
  dx = -2*c / den
  xr = x2 + dx
  PRINT iter, xr
  If (|dx| < eps*xr OR iter >= maxit) EXIT
  x0 = x1
  x1 = x2
  x2 = xr
END DO
END Muller
```

## 7.5 BAIRSTOW'S METHOD

Bairstow's method is an iterative approach related loosely to both the Müller and Newton-Raphson methods. Before launching into a mathematical description of the technique, recall the factored form of the polynomial,

$$f_5(x) = (x + 1)(x - 4)(x - 5)(x + 3)(x - 2)$$ (7.28)

If we divided by a factor that is not a root (for example, x + 6), the quotient would be a fourth-order polynomial. However, for this case, a remainder would result.

On the basis of the above, we can elaborate on an algorithm for determining a root of a polynomial: (1) guess a value for the root x = t, (2) divide the polynomial by the factor x - t, and (3) determine whether there is a remainder. If not, the guess was perfect and the root is equal to t. If there is a remainder, the guess can be systematically adjusted and the procedure repeated until the remainder disappears and a root is located. After this is accomplished, the entire procedure can be repeated for the quotient to locate another root.

Bairstow's method is generally based on this approach. Consequently, it hinges on the mathematical process of dividing a polynomial by a factor. Recall from our discussion of polynomial deflation (Sec. 7.2.2) that synthetic division involves dividing a polynomial by a factor x - t. For example, the general polynomial [Eq. (7.1)]

$$f_n(x) = a_0 + a_1x + a_2x^2 + \cdots + a_nx^n$$ (7.29)

can be divided by the factor x - t to yield a second polynomial that is one order lower,

$$f_{n-1}(x) = b_1 + b_2x + b_3x^2 + \cdots + b_nx^{n-1}$$ (7.30)

with a remainder R = b0, where the coefficients can be calculated by the recurrence relationship

$$b_n = a_n$$
$$b_i = a_i + b_{i+1}t \quad \text{for } i = n-1 \text{ to } 0$$

Note that if t were a root of the original polynomial, the remainder b0 would equal zero.

To perform the evaluation of complex roots, Bairstow's method divides the polynomial by a quadratic factor x^2 - rx - s. If this is done to Eq. (7.29), the result is a new polynomial

$$f_{n-2}(x) = b_2 + b_3x + \cdots + b_{n-1}x^{n-3} + b_nx^{n-2}$$

with a remainder

$$R = b_1(x - r) + b_0$$ (7.31)

As with normal synthetic division, a simple recurrence relationship can be used to perform the division by the quadratic factor:

$$b_n = a_n$$ (7.32a)

$$b_{n-1} = a_{n-1} + rb_n$$ (7.32b)

$$b_i = a_i + rb_{i+1} + sb_{i+2} \quad \text{for } i = n-2 \text{ to } 0$$ (7.32c)

The quadratic factor is introduced to allow the determination of complex roots. This relates to the fact that, if the coefficients of the original polynomial are real, the complex roots occur in conjugate pairs. If \(x^2 - rx - s\) is an exact divisor of the polynomial, complex roots can be determined by the quadratic formula. Thus, the method reduces to determining the values of \(r\) and \(s\) that make the quadratic factor an exact divisor. In other words, we seek the values that make the remainder term equal to zero.

Inspection of Eq. (7.31) leads us to conclude that for the remainder to be zero, \(b_0\) and \(b_1\) must be zero. Because it is unlikely that our initial guesses at the values of \(r\) and \(s\) will lead to this result, we must determine a systematic way to modify our guesses so that \(b_0\) and \(b_1\) approach zero. To do this, Bairstow’s method uses a strategy similar to the Newton-Raphson approach. Because both \(b_0\) and \(b_1\) are functions of both \(r\) and \(s\), they can be expanded using a Taylor series, as in [recall Eq. (4.26)]

$$b_1(r + \Delta r, s + \Delta s) = b_1 + \frac{\partial b_1}{\partial r} \Delta r + \frac{\partial b_1}{\partial s} \Delta s$$
$$b_0(r + \Delta r, s + \Delta s) = b_0 + \frac{\partial b_0}{\partial r} \Delta r + \frac{\partial b_0}{\partial s} \Delta s$$ (7.33)

where the values on the right-hand side are all evaluated at \(r\) and \(s\). Notice that second- and higher-order terms have been neglected. This represents an implicit assumption that \(-r\) and \(-s\) are small enough that the higher-order terms are negligible. Another way of expressing this assumption is to say that the initial guesses are adequately close to the values of \(r\) and \(s\) at the roots.

The changes, \(\Delta r\) and \(\Delta s\), needed to improve our guesses can be estimated by setting Eq. (7.33) equal to zero to give

$$\frac{\partial b_1}{\partial r} \Delta r + \frac{\partial b_1}{\partial s} \Delta s = -b_1$$ (7.34)
$$\frac{\partial b_0}{\partial r} \Delta r + \frac{\partial b_0}{\partial s} \Delta s = -b_0$$ (7.35)

If the partial derivatives of the \(b\)’s can be determined, these are a system of two equations that can be solved simultaneously for the two unknowns, \(\Delta r\) and \(\Delta s\). Bairstow showed that the partial derivatives can be obtained by a synthetic division of the \(b\)’s in a fashion similar to the way in which the \(b\)’s themselves were derived:

$$c_n = b_n$$ (7.36a)
$$c_{n-1} = b_{n-1} + rc_n$$ (7.36b)
$$c_i = b_i + rc_{i+1} + sc_{i+2} \quad \text{for } i = n-2 \text{ to } 1$$ (7.36c)

where \(\partial b_0 / \partial r = c_1\), \(\partial b_0 / \partial s = \partial b_1 / \partial r = c_2\), and \(\partial b_1 / \partial s = c_3\). Thus, the partial derivatives are obtained by synthetic division of the \(b\)’s. Then the partial derivatives can be substituted into Eqs. (7.34) and (7.35) along with the \(b\)’s to give

$$c_2 \Delta r + c_3 \Delta s = -b_1$$
$$c_1 \Delta r + c_2 \Delta s = -b_0$$

These equations can be solved for \(\Delta r\) and \(\Delta s\), which can in turn be employed to improve the initial guesses of \(r\) and \(s\). At each step, an approximate error in \(r\) and \(s\) can be estimated, as in

$$|e_{a,r}| = \left| \frac{\Delta r}{r} \right| 100\%$$ (7.37)

and

$$|e_{a,s}| = \left| \frac{\Delta s}{s} \right| 100\%$$ (7.38)

When both of these error estimates fall below a prespecified stopping criterion \(\varepsilon_s\), the values of the roots can be determined by

$$x = \frac{r \pm \sqrt{r^2 + 4s}}{2}$$ (7.39)

At this point, three possibilities exist:

- 1. *The quotient is a third-order polynomial or greater.* For this case, Bairstow's method would be applied to the quotient to evaluate new values for \(r\) and \(s\). The previous values of \(r\) and \(s\) can serve as the starting guesses for this application.
- 2. *The quotient is a quadratic.* For this case, the remaining two roots could be evaluated directly with Eq. (7.39).
- 3. *The quotient is a first-order polynomial.* For this case, the remaining single root can be evaluated simply as

$$x = -\frac{s}{r}$$ (7.40)

## EXAMPLE 7.3 Bairstow's Method

Problem Statement. Employ Bairstow's method to determine the roots of the polynomial

$$f_3(x) = x^5 - 3.5x^4 + 2.75x^3 + 2.125x^2 - 3.875x + 1.25$$

Use initial guesses of \(r = s = -1\) and iterate to a level of \(\varepsilon_s = 1\%\).

Solution. Equations (7.32) and (7.36) can be applied to compute

| b5 = 1 | b4 = -5.5 | b3 = 7.36 | b2 = 0.375 | b1 = -10.5 |
| :--- | :--- | :--- | :--- | :--- |
| b0 = 11.375 | | | | |
| c5 = 1 | c4 = -5.5 | c3 = 10.75 | c2 = -4.875 | c1 = -16.375 |

Thus, the simultaneous equations to solve for \(\Delta r\) and \(\Delta s\) are

$$-4.875\Delta r + 10.75\Delta s = 10.5$$
$$-16.375\Delta r - 4.875\Delta s = -11.375$$

which can be solved for \(\Delta r = 0.3558\) and \(\Delta s = 1.1381\). Therefore, our original guesses can be corrected to

$$r = -1 + 0.3558 = -0.6442$$
$$s = -1 + 1.1381 = 0.1381$$

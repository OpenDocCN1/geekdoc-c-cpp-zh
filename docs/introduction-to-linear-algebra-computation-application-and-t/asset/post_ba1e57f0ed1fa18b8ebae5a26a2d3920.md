
From all these facts listed one can obtain the following results which follow almost immediately from the Generalized Taylor's Theorem (proofs omitted).

### **Theorem 7.3** Let \(x^* \in D^\circ\) be a critical point of \(f\) where \(f : D \subseteq \mathbb{R}^n \to \mathbb{R}\) has continuous first and second order partials.

- Global Information
  - 1. If \(Hf(x)\) is positive definite for all \(x \neq x^*\), then \(x^*\) is a strict global minimizer.
  - 2. If \(Hf(x)\) is negative definite for all \(x \neq x^*\), then \(x^*\) is a strict global maximizer.
  - 3. If \(Hf(x)\) is positive semi-definite, then \(x^*\) is a global minimizer.
  - 4. If \(Hf(x)\) is negative semi-definite, then \(x^*\) is a global maximizer.

- Local Information
  - 1. If \(Hf(x^*)\) is positive definite, then \(x^*\) is a strict local minimizer.
  - 2. If \(Hf(x^*)\) is negative definite, then \(x^*\) is a strict local maximizer.
  - 3. If \(Hf(x^*)\) is indefinite, then \(x^*\) is a saddlepoint.

Before we dive into some detailed examples, it might be good to see the connection between Theorem 7.3 and Theorem 7.1 and multivariate calculus. In that class when critical points were analyzed students were basically applying the Principal Minor Criterion in the case of local extrema in Theorem 7.3. Indeed, given \(f : \mathbb{R}^2 \to \mathbb{R}\) and a critical point \(x^*\) students evaluated \(f_{xx}(x^*)\) and \(f_{xx}(x^*)f_{yy}(x^*) - f_{xy}(x^*)^2\) to determine if they had a relative maximum, relative minimum or a saddlepoint. But these two quantities are precisely \(\Delta_1(x^*)\) and \(\Delta_2(x^*)\) of the Principal Minor Criterion!

### **Example 7.9** In these examples, we will apply either the Principal Minor Criterion or Eigenvalue Criterion in order to analyze critical points.

- 1. Let \(f(x, y) = e^{x^2+y^2}\). First, we compute \(\nabla f = [f_x, f_y] = [2xe^{x^2+y^2}, 2ye^{x^2+y^2}]\) and find critical points by solving \(\nabla f = 0\), i.e.

```
\begin{cases} 2xe^{x^2+y^2} = 0 \\ 2ye^{x^2+y^2} = 0 \end{cases}
```

Therefore, the only critical point is \(x^* = (0, 0)\). To analyze the critical points we compute the Hessian. Note that

\(f_{xx} = 2e^{x^2+y^2} + 2x(2xe^{x^2+y^2}) = 2(1+2x^2)e^{x^2+y^2}, \quad f_{xy} = 2x(2ye^{x^2+y^2}) = 4xye^{x^2+y^2}\)

and by symmetry \(f_{yy} = 2(1+2y^2)e^{x^2+y^2}\). Therefore,

$$ H f(x, y) = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix} = \begin{bmatrix} 2(1+2x^2)e^{x^2+y^2} & 4xye^{x^2+y^2} \\ 4xye^{x^2+y^2} & 2(1+2y^2)e^{x^2+y^2} \end{bmatrix} . $$

Notice that \(\Delta_1 = 2(1+2x^2)e^{x^2+y^2} > 0\) for all \((x, y)\) and

$$ \Delta_2 = 2(1+2x^2)e^{x^2+y^2}2(1+2y^2)e^{x^2+y^2} - (4xye^{x^2+y^2})^2 = (e^{x^2+y^2})^2 (4(1+2x^2)(1+2y^2) - (4xy)^2) = 4e^{2x^2+2y^2}(1+2x^2+2y^2) > 0 \quad \text{for all } (x, y). $$

Therefore, \(H f(x, y)\) is positive definite which implies \((0, 0)\) is the strict global minimizer. Figure 7.1 shows the graph of the surface with its strict global minimizer.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_400_0.png)

Figure 7.1 The graph of \(z = e^{x^2+y^2}\) with strict global minimizer \((0, 0, 0)\).

- 2. Let \(f(x, y) = -\frac{1}{3}x^3 + xy + \frac{1}{2}y^2 - 12y\). Then \(\nabla f = [f_x, f_y] = [-x^2 + y, x + y - 12]\). To find critical points we solve \(\nabla f = 0\), i.e.

$$ \begin{cases} -x^2 + y = 0 \\ x + y - 12 = 0 \end{cases} $$

One can show that the solutions to this non-linear system are \(x^* = (-4, 16)\) and \((3, 9)\). Next we compute the Hessian,

```
\(\begin{aligned} Hf(x, y) &= \begin{bmatrix} f_{xx} & f_{xy} \\ f_{xy} & f_{yy} \end{bmatrix} = \begin{bmatrix} -2x & 1 \\ 1 & 1 \end{bmatrix}. \end{aligned}\)
```

It's clear that \(Hf\) can not be used to determine global information, since \(\Delta_1 = -2x\) and its sign can be both positive and negative for different values of \(x\). Therefore, we will plug in each critical point and determine local information.

We show that \(Hf(-4, 16) = \begin{bmatrix} 8 & 1 \\ 1 & 1 \end{bmatrix}\) is positive definite. For comparison, we will verify this using each of the two criteria. First, since \(\Delta_1 = 8 > 0\) and \(\Delta_2 = 7 > 0\). Second, the eigenvalues of \(Hf(-4, 16)\) turn out to be both positive. Therefore, \((-4, 16)\) is a strict local minimizer.

We show that \(Hf(3, 9) = \begin{bmatrix} -6 & 1 \\ 1 & 1 \end{bmatrix}\) is indefinite. One way to see this is since the determinant of \(Hf(3, 9) = -7 < 0\). Another way to see this is to compute the eigenvalues of \(Hf(3, 9)\), which has one positive and one negative eigenvalue. Therefore, \((3, 9)\) is a saddlepoint. Figure 7.2 shows the graph of the surface with its strict local minimizer and saddlepoint.

- 3. Let \(f(x, y, z) = x^2 + y^2 + z^2 + xy\). One can compute that the only critical point for \(f\) is \((0, 0, 0)\) and the Hessian is \(\nabla f = [f_x, f_y, f_z] = [2x + y, x + 2y, 2z]\). To find critical points we solve \(\nabla f = 0\), i.e.

```
\(\begin{cases} 2x + y = 0 \\ x + 2y = 0 \\ 2z = 0 \end{cases}\)
```

Since the determinant of the coefficient matrix of this linear system equals zero, the system has only the trivial solution, \((0, 0, 0)\). Next we compute the Hessian,

```
\(\begin{aligned} Hf(x, y, z) &= \begin{bmatrix} f_{xx} & f_{xy} & f_{xz} \\ f_{xy} & f_{yy} & f_{yz} \\ f_{xz} & f_{yz} & f_{zz} \end{bmatrix} = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} \end{aligned}\)
```

Now \(Hf(x, y, z)\) is positive definite, since \(\Delta_1 = 2 > 0\), \(\Delta_2 = 3 > 0\) and \(\Delta_3 = 6 > 0\). Therefore, \((0, 0, 0)\) is a strict global minimizer (or since the eigenvalues of \(Hf(x, y, z)\) are 1, 2 and 3, which are all positive).

- 4. Let \(f(x, y, z) = -x^4 - y^4 - z^4\). One can compute that the only critical point for \(f\) is \((0, 0, 0)\) and the Hessian is

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_402_0.png)

Figure 7.2 The graph of \( z = -\frac{1}{3}x^3 + xy + \frac{1}{2}y^2 - 12y \) with its local minimizer \((-4, 16, -320/3)\) and saddlepoint \((3, 9, -99/2)\).

```
H f(x, y, z) = \begin{bmatrix} -12x^2 & 0 & 0 \\ 0 & -12y^2 & 0 \\ 0 & 0 & -12z^2 \end{bmatrix}.
```

Since Hf is a diagonal matrix with diagonal entries \(\le 0\) we have seen this implies Hf is negative semi-definite (or since the eigenvalues of Hf(x,y,z) are \(-12x^2\), \(-12y^2\) and \(-12z^2\), which are all non-negative). Therefore, \((0,0,0)\) is a global maximizer. Now we cannot conclude Hf is negative definite, but there are two ways we can argue that \((0,0,0)\) is a strict global maximizer. One argument is that since \((0,0,0)\) is the only critical point it must be the strict global maximizer. Another argument is "by inspection". Notice that for \((x,y,z) \neq (0,0,0)\) we have \(f(x,y,z) < 0 = f(0,0,0)\) and this shows that \((0,0,0)\) is the strict global maximizer.

## EXERCISES

- 1. Use the Principal Minor Criterion to classify the critical points of f.
  - a. \( f(x, y, z) = x^2 + \frac{1}{2}y^2 + z^2 + \frac{1}{12}y^4 + xz - yz \).
  - b. f(x, y) = x^3 + y^2 - 2xy + 2
  - c. f(x, y, z) = x^2 + 2y^2 - 3z^2 + 4xy - 5x - 6y - 2z
  - d. f(x, y, z) = -\frac{1}{2}x^2 - y^2 - \frac{3}{2}z^2 + xy + xz
  - e. f(x, y) = x^4 + y^4 - 4xy + 1
  - f. f(x, y) = x^2y - 2y^2 - (1/24)x^4 - 2y^4
  - g. f(x, y) = x^2e^y + x^4 + e^{2y}
  - h. f(x, y, z) = e^{x^2+y^2+z}
  - i. f(x, y) = 3x^4 + 2y^3 - 6x^2y
  - j. f(x, y) = 6xy^2 - 2x^3 - 3y^4
  - k. f(x, y, z) = e^x + e^y + e^z + 2e^{-x-y-z}

- 2. Use the Eigenvalue Criterion to classify the critical points of f (you can at times use your work in Problem 1).
  - a. f(x, y, z) = x^2 + \frac{1}{2}y^2 + z^2 + \frac{1}{12}y^4 + xz - yz.
  - b. f(x, y) = x^3 + y^2 - 2xy + 2
  - c. f(x, y, z) = x^2 + 2y^2 - 3z^2 + 4xy - 5x - 6y - 2z
  - d. f(x, y, z) = -\frac{1}{2}x^2 - y^2 - \frac{3}{2}z^2 + xy + xz
  - e. f(x, y, z) = x^3y + y^3z + z^2 + xy.
  - f. f(x, y, z) = x^2 + y^2 + 2yz + (1/2)z^2 + z
  - g. f(x, y, z) = x^2 + 2xy + (1/2)y^2 + y + z^2
  - h. f(x, y, z) = x + xz - 2x^2 - xy - y^2 - z^2

- 3. Use either criterion to classify the critical points of f.
  - a. f(x, y, z) = x^2 + y^2 + xyz + 4z^2
  - b. f(x, y, z) = 6xy^2 - 2x^3 - 3y^4 - z^4 + 4z.

- 4. Apply both criteria to classify the critical points of
  f(x, y, z) = e^{x^2+y^2+z^2}

## 7.5 GENERAL QUADRATIC FORMS

In this section, we generalize the notion of a quadratic form with the ultimate goal of proving an elegant result of J. J. Sylvester.

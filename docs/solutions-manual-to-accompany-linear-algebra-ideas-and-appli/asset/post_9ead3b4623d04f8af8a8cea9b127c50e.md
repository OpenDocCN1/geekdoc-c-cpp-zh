
- **5.41** Find the solution to the system from Example 5.7 on page 293 that satisfies x(0) = 5 and y(0) = 3.

- **5.42** Find the solution to the system from Example 5.8 on page 294 that satisfies x_1(0) = -3, x_2(0) = 1, and x_3(0) = -1.

- **5.43** Let A = QDQ^{-1}, where D is diagonal. Prove that the unique solution to the system X' = AX satisfying X(0) = X_0 is X = QZ, where Z is as in formula (5.17) on page 294 and C = Q^{-1}X_0.

## 5.3 COMPLEX EIGENVECTORS

Before beginning our discussion of complex eigenvectors, let us take a moment to review the complex numbers. The symbol i represents \sqrt{-1}. Thus, i^2 = -1. A complex number is an expression of the form a + bi, where a and b are real numbers. Thus, 2 + 3i is a complex number. We say that two complex numbers a + bi and c + di are equal if and only if a = c and b = d.

We add complex numbers according to the formula

```
(a + bi) + (c + di) = a + c + (b + d)i
```

The formula for multiplication is based on the fact that i^2 = -1. Hence,

```
(a + bi)(c + di) = ac + di + bi(c + di)
= ac + adi + bci + bdi^2
= ac - bd + (ad + bc)i
```

Thus, for example,

```
(2 + 3i) + (7 - 6i) = 9 - 3i
(2 + 3i)(7 - 6i) = 2 * 7 - 3 * (-6) + (3 * 7 + 2 * (-6))i = 32 + 9i
```

Students often feel uneasy about using complex numbers because they have a belief that they do not really exist—they are not "real." This is wrong. We think of 2 + 3i as just another way of representing the point [2, 3i] in R^2. Thus, the set of complex numbers is just R^2. Formula (5.20) says that addition of complex numbers is simply vector addition (Figure 5.1).

The set of real numbers is the set of numbers of the form x + 0i. This is the same as the set of points [x, 0]^t that is just the x-axis. From this point of view, formula (5.21) is just a special way of multiplying points in R^2. Note that if we accept formula (5.21) as a definition, then we can prove that i^2 = -1 since

```
i^2 = (0 + 1i)(0 + 1i) = 0 * 0 - 1 * 1 + (0 * 1 + 1 * 0)i = -1
```

Thus, \sqrt{-1} does exist; it is the point [0, 1]^t in R^2.

![](img/424a3dbd3bb34a79d970369378aa2955_318_0.png)

FIGURE 5.1 Addition of complex numbers.

Actually, the multiplication of complex numbers has an interesting geometric interpretation. Any point [x, y]^t in R^2 may be expressed in polar coordinates. This amounts to writing

x = r \cos \theta, \quad y = r \sin \theta \tag{5.22}

where r and \theta are as in Figure 5.2. From Figure 5.2, in the first quadrant,

r = \sqrt{x^2 + y^2}, \quad \theta = \tan^{-1} \frac{y}{x}

Notice that r is just the length of the vector [x, y]^t. From formula (5.22)

x + iy = r \cos \theta + (r \sin \theta)i = r(\cos \theta + i \sin \theta)

The angle \theta is called the argument of the complex number.

Now, let u + vi be another complex number written in polar form as

u + vi = s(\cos \psi + i \sin \psi)

Then, from formula (5.21),

(x + yi)(u + vi) = rs(\cos \theta \cos \psi - \sin \theta \sin \psi + (\sin \theta \cos \psi + \cos \theta \sin \psi)i) = rs(\cos(\theta + \psi) + i \sin(\theta + \psi))

![](img/424a3dbd3bb34a79d970369378aa2955_318_1.png)

FIGURE 5.2 Polar form.

The last equality came from the angle addition formulas for the sine and cosine functions. The term on the right side defines a point in polar form with argument \(\theta + \psi\) and length \(rs\). Thus, we multiply two complex numbers by adding their arguments and multiplying their lengths.

In particular, we square a complex number by squaring its length and doubling its argument. In fact, if we apply the above formula repeatedly, we obtain the following formula, which is known as De Moivre's theorem:

\((r(\cos \theta + i \sin \theta))^n = r^n(\cos n\theta + i \sin n\theta)\) (5.23)

### EXAMPLE 5.9

Compute \((1 + \sqrt{3}i)^{20}\).

Solution. As Figure 5.3 indicates, the argument of \(1 + \sqrt{3}i\) is

\(\theta = \tan^{-1} \sqrt{3} = \pi/3\)

and the magnitude is

\(r = \sqrt{1^2 + (\sqrt{3})^2} = 2\)

Hence,

\(1 + \sqrt{3}i = 2 \left( \cos \frac{\pi}{3} + i \sin \frac{\pi}{3} \right)\)

Thus, from formula (5.23),

\((1 + \sqrt{3}i)^{20} = 2^{20} \left( \cos \frac{20\pi}{3} + i \sin \frac{20\pi}{3} \right) = -2^{19} + 2^{19}\sqrt{3}i\)

Now, let us turn to the main topic of this section. As usual, we begin with an example.

### EXAMPLE 5.10

![](img/424a3dbd3bb34a79d970369378aa2955_319_0.png)

FIGURE 5.3 Example 5.9.

Compute \( A^{20} \) where

\( A = \begin{bmatrix} 1 & -3 \\ 1 & 1 \end{bmatrix} \)

Solution. This problem looks very much like some problems that we solved in Section 5.2. The technique was to diagonalize \( A \). Specifically, we found a diagonal matrix \( D \) and an invertible matrix \( Q \) such that \( A = QDQ^{-1} \). Then Theorem 5.4 on page 287 in Section 5.2 shows that \( A^{20} = QD^{20}Q^{-1} \).

To find \( Q \), we need to find the eigenvalues of \( A \). We compute

\( \begin{vmatrix} 1 - \lambda & -3 \\ 1 & 1 - \lambda \end{vmatrix} = \lambda^2 - 2\lambda + 4 \)

Using the quadratic formula, we find

\( \lambda = \frac{2 \pm \sqrt{4-16}}{2} = 1 \pm \sqrt{3}i \)

Now we are concerned—the roots are complex.

Let us, however, proceed with our computation and see what happens. To find the eigenvectors, we must solve the equation \( (A - \lambda I)\mathbf{X} = \mathbf{0} \). Assume first that \( \lambda = 1 + \sqrt{3}i \). Then our equation is

\( \begin{bmatrix} -\sqrt{3}i & -3 \\ 1 & -\sqrt{3}i \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \)

This corresponds to the system

\( (-\sqrt{3}i)x - 3y = 0 \\ x - (\sqrt{3}i)y = 0 \)

Notice that if we multiply the second equation by \( -\sqrt{3}i \) we obtain

\( 0 = -\sqrt{3}i(x - (\sqrt{3}i)y) = (-\sqrt{3}i)x - 3y \)

This is the first equation. Thus our system is equivalent with the system consisting of only the second equation. The dependency of this system should not surprise us since a system of two equations in two unknowns cannot have any nonzero solutions unless it is linearly dependent.

We solve this system by letting \( y \) be arbitrary and setting \( x = (\sqrt{3}i)y \). In vector form, this becomes

\( [x, y]^t = [\sqrt{3}i, 1]^t y \)

A basis for the solution set is the single complex vector

```
$Q_1 = [\sqrt{3}i, 1]^t$
```

As a check on our work, we compute

```
$\begin{bmatrix} 1 & -3 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} \sqrt{3}i \\ 1 \end{bmatrix} = \begin{bmatrix} \sqrt{3}i - 3 \\ \sqrt{3}i + 1 \end{bmatrix} = (1 + \sqrt{3}i) \begin{bmatrix} \sqrt{3}i \\ 1 \end{bmatrix}$
```

Thus, $Q_1$ really is an eigenvector with eigenvalue $1 + \sqrt{3}i$!

Similarly, if we use $\lambda = 1 - \sqrt{3}i$, we find the eigenvector

```
$Q_2 = [-\sqrt{3}i, 1]^t$
```

Hence, our diagonalizing matrix is

```
$Q = \begin{bmatrix} \sqrt{3}i & -\sqrt{3}i \\ 1 & 1 \end{bmatrix}$
```

Does this matrix really diagonalize A? To check it, we recall that the inverse of a general $2 \times 2$ matrix is given by the formula

```
$\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \frac{1}{ad-cb} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$
```

Applying this to Q (and hoping that it works for complex numbers), we find

```
$Q^{-1} = \frac{1}{2\sqrt{3}i} \begin{bmatrix} 1 & \sqrt{3}i \\ -1 & \sqrt{3}i \end{bmatrix} = \frac{-\sqrt{3}i}{6} \begin{bmatrix} 1 & \sqrt{3}i \\ -1 & \sqrt{3}i \end{bmatrix}$
```

Now, it is easily computed that, indeed, $Q^{-1}Q = I$ and

```
$Q^{-1}AQ = \begin{bmatrix} 1 + \sqrt{3}i & 0 \\ 0 & 1 - \sqrt{3}i \end{bmatrix}$
```

Let us call this latter matrix D. From Example 5.1, and a similar computation for $1 - \sqrt{3}i$, we see that

```
$D^{20} = \begin{bmatrix} (1 + \sqrt{3}i)^{20} & 0 \\ 0 & (1 - \sqrt{3}i)^{20} \end{bmatrix} = 2^{19} \begin{bmatrix} -1 + \sqrt{3}i & 0 \\ 0 & -1 - \sqrt{3}i \end{bmatrix}$
```

Hence, doing the required matrix multiplication, we find that

```
A^{20} = QD^{20}Q^{-1} = 2^{19} \begin{bmatrix} -1 & 3 \\ -1 & 1 \end{bmatrix}
```

Remarkably, the final answer only involves real numbers.

Having done this work and having arrived at an answer, let us step back to ask whether we can be confident that our answer is correct. Since \(A = QDQ^{-1}\), \(A^2\) should equal

```
(QDQ^{-1})(QDQ^{-1}) = QD(Q^{-1}Q)DQ^{-1} = QDIDQ^{-1} = QD^2Q^{-1}
```

We can use similar arguments to prove that \(A^k = QD^kQ^{-1}\), justifying our work. But the preceding proof used many properties of matrix multiplication such as the associative law and \(DI = D\). Can we be sure that such laws are valid for matrices with complex entries?

The answer is "Yes!" The reason is that, for the most part, real and complex numbers have the same algebraic properties. Specifically, all the following properties hold for both real and complex numbers:

- (a) \(a + b = b + a\).
- (b) \(a + (b + c) = (a + b) + c\).
- (c) \(a + 0 = a\).
- (d) For every element \(a\) there is an element \(-a\) such that \(a + (-a) = 0\).
- (e) \(a(bc) = (ab)c\).
- (f) \(a1 = 1a = a\).
- (g) For every element \(a \neq 0\) there is an element \(a^{-1}\) such that \(aa^{-1} = 1\).
- (h) \(ab = ba\).
- (i) \(a(b + c) = ab + ac\).

The above properties are referred to as the field properties and any system satisfying these properties is said to be a field. The set of all \(m \times n\) complex matrices (matrices with complex entries) is denoted \(M_{m,n}(n)\). Addition, multiplication by scalars, and matrix multiplication is defined just as in the real case. All of the basic properties of matrix algebra (such as the associative law for matrix multiplication) may be proved directly from the field properties. Hence, they are all true for complex matrices. Thus, our calculation really is correct.

Let us ask a more philosophical question: why were we forced to use the complex numbers to solve a problem that involved only real numbers? The answer is, of course, that the characteristic polynomial for our matrix had complex roots. This demonstrates why the complex numbers were invented in the first place. To find the roots of a second-degree polynomial, one often needs to be able to take the square root

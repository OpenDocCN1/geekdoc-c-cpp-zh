
2.54 Show that the space P of all polynomial functions (no restriction on degree) is an infinite-dimensional vector space. [Hint: It suffices to exhibit an infinite set of linearly independent elements of P.]

2.55 Show that the space P_e of all polynomial functions containing no odd powers of x (no restriction on degree) is an infinite dimensional vector space. [Hint: It suffices to exhibit an infinite set of linearly independent elements of P.]

2.56 Show that the space C^∞(R) of infinitely differentiable functions is an infinite dimensional vector space. [Hint: It suffices to exhibit an infinite set of linearly independent elements of C^∞(R).]

2.57 An m x ∞ matrix is a matrix

```
A = 
[ A_1 ]
[ A_2 ]
[ ... ]
[ A_m ]
```

where A_i ∈ R^∞. The space of all such matrices is denoted by M(m, ∞).

- (a) Exhibit three elements of M(2, ∞).
- (b) Prove that M(2, ∞) is infinite-dimensional.
- (c) Prove that M(m, ∞) is infinite-dimensional.

## 2.2.1 Computer Projects

Let

```
A = [ -1  2  6 -8 -14  3 ]
    [  2  4  1 -8  5 -1 ]
    [ -3  1  4 -9 -10  0 ]
    [  3 -2 -1 12 -1  4 ]
    [  5  7 11 -11 -19  9 ]
```

Please use A for the following exercises.

### EXERCISES

- 1. Use the "rank" command in MATLAB to find the rank of A. Using only the value of the rank, explain why statements (a) and (b) are true.
  - (a) The reduced form for the augmented matrix for the system AX = 0 has three nonzero rows. (Recall that in Section 1.3.1 we commented that the rank is the number of nonzero rows in the reduced form.)
  - (b) The nullspace of A is at most three-dimensional. [Hint: How many spanning vectors are there in the general solution to AX = 0?]

- 2. Show that each of the following vectors satisfies AX = 0:
  X1 = [-5, 13, -10, 2, -3, 1]'
  X2 = [3, -6, 11, 1, 2, -5]'
  X3 = [-4, 7, 9, 5, 1, -6]'

- 3. Prove that X1, X2, and X3 are linearly independent by computing the rank of the matrix X = [X1, X2, X3]. (Recall that the maximal number of linearly independent columns equals the rank.)

- 4. How does it follow that the dimension of the nullspace of A is 3? How does it follow that the Yi constitute a basis for the nullspace?

- 5. Use Y=null(A) to find a basis for the nullspace of A. Express each column of Y as a linear combination of the Xi.

Remark. An efficient way of doing this is as follows. In MATLAB, set B=[X,Y], where X is as in Exercise 3. Then B = [X1, X2, X3, Y1, Y2, Y3], where the Yi are the columns of Y. Let C=ref(B) and write the last three columns of C as linear combinations of the pivot columns, which are the first three columns. According to Theorem 2.5 on page 106, the same coefficients express the Yi as linear combinations of the Xi. You should check that this really works.
[Note: The matrix B should have rank 3. (Why?) You may need to increase the tolerance in ref to get B to have rank 3.]

- 6. In Exercise 5, what made us so sure that the first three columns would be the pivot columns? Why, for example, could not the pivot columns be columns 1, 3, and 4? (Hint: Think about what this would say regarding the reduced form of [X1, X2, X3].)

- 7. Express each of the Xi as a linear combination of the Yi. This shows that the Yi also span the nullspace of A.

- 8. Find (by inspection) a vector T such that AT = [6, 1, 4, -1, 11]'.

- 9. Generate a 1 x 3 random matrix [r, s, t] and let Z = T + r * X1 + s * X2 + t * X3, where T is as in Exercise 8. Compute AZ. Explain why you get what you do. Find constants u, v, and w such that Z = T + u * Y1 + v * Y2 + w * Y3. What theorem does this demonstrate?

## 2.2.2 Applications to Differential Equations

Informally, a differential equation may be defined as an equation relating a number of the derivatives of a function with each other. For example the functions y1(t) = cos t and y2(t) = sin t both satisfy the equation

```
y'' + y = 0
```

In fact, the solution space is a subspace of \( C^\infty(\mathbb{R}) \) (Exercise 1.119, page 92). Hence, any function of the form

```
y(t) = A \cos t + B \sin t
```

where \( A \) and \( B \) are scalars, is also a solution of equation (2.16). It turns out that all solutions of equation (2.16) are of the preceding form—that is, the functions \( y_1 \) and \( y_2 \) span the solution space. Theorem 2.9 below proves our comment. Specifically, Theorem 2.9 shows that the solution space is two-dimensional and Theorem 2.8 says that any two linearly independent elements of the solution space (such as \( y_1 \) and \( y_2 \)) span the solution space.

### Theorem 2.9

Consider the differential equation

```
a_n y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_0 y = 0 \quad (2.17)
```

where \( y^{(k)} \) denotes the kth derivative of \( y \) and the \( a_i \) are scalars with \( a_n \neq 0 \). Then the set of solutions to this equation is an \( n \)-dimensional subspace of \( C^\infty(\mathbb{R}) \).

Using Theorem 2.9 to solve an equation of the form (2.17) typically involves the following steps:

- 1. Find all solutions of the form \( y = e^{rt} \).
- 2. If there are \( n \) linearly independent solutions of this form, then your work is finished: the general solution is their span.
- 3. If not, you must look for more solutions. See Example 2.13 below.

The following theorem, which we do not prove, saves proving the linear independence of the functions found in step (2).

### Theorem 2.10

Let \( r_1, r_2, \dots, r_n \) be \( n \) distinct real numbers and let \( y_i(t) = e^{r_i t} \). Then \( \{y_1, \dots, y_n\} \) is a linearly independent subset of \( C^\infty(\mathbb{R}) \).

### EXAMPLE 2.12

Find all solutions to the following equation:

```
y'''' + 3y'' + 2y' = 0
```

Solution. Substituting \( y = e^{rt} \) into this equation produces

```
r^4 e^{rt} + 3r^2 e^{rt} + 2re^{rt} = 0
r^3 + 3r^2 + 2r = 0
r(r+1)(r+2) = 0
```

The roots are \(r=0, r=-1\), and \(r=-2\) corresponding to the solutions

```
1, \quad e^{-t}, \quad e^{-2t}
```

These functions are linearly independent by Theorem 2.10. From Theorem 2.9, the solution space is three-dimensional. Hence, the general solution to the differential equation is

```
y(t) = c_1 + c_2 e^{-t} + c_3 e^{-2t}
```

where the \(c_i\) are arbitrary constants.

As in Example 2.12, \(y = e^{rt}\) solves equation (2.17) if and only if \(p(r) = 0\), where

```
p(r) = a_n r^n + a_{n-1} r^{n-1} + \dots + a_0 = 0 \quad (2.18)
```

The polynomial \(p(r)\) is called the **characteristic polynomial** for the equation.

### EXAMPLE 2.13

Find the general solution to the following differential equation:

```
y'' - 2y' + y = \mathbf{0} \quad (2.19)
```

Solution. Setting the characteristic polynomial equal to 0 yields

```
0 = r^2 - 2r + 1 = (r-1)^2
```

We obtain only one solution \(y = e^t\). A single function cannot, however, span the solution space since, according to Theorem 2.9, the solution space is two-dimensional. There must be another linearly independent solution.

However, Theorem 2.11 below states that since \((r-1)^2\) is a factor of the characteristic polynomial, both \(e^t\) and \(te^t\) are solutions. To prove the linear independence of these solutions, we write the dependency equation together with its derivative:

```
c_1 e^t + c_2 t e^t = \mathbf{0}
```

```
(c_1 + c_2)e^t + c_2 t e^t = \mathbf{0}
```

Setting \(t=0\) yields

```
c_1 = 0
```

```
c_1 + c_2 = 0
```

Hence, \(c_1 = c_2 = 0\), proving linear independence.

Since the solution space is two-dimensional, the general solution is

```
y(t) = c_1 e^t + c_2 t e^t \qquad (2.20)
```

### Theorem 2.11

If \((r - a)^n\) is a factor of the characteristic polynomial for equation (2.17), then \(t^k e^{rt}\) is a solution to this equation for all integers \(k, 0 \le k < n\). If the characteristic polynomial factors as

```
p(r) = a(r - r_1)^{n_1} \cdots (r - r_k)^{n_k}
```

then the functions

```
y_{mj}(t) = t^j e^{r_m t}, 0 \le j < n_m, 1 \le m \le k
```

form a basis for the solution set to equation (2.17).

### Self-Study Questions

- 2.1 The functions \(y_1(t) = e^{2t}\) and \(y_2(t) = e^{-3t}\) satisfy the differential equation

```
y'' + y' - 6y = 0
```

  - (a) Write three more solutions to this equation.
  - (b) What is the dimension of the solution space of this system?
  - (c) What theorems from this subsection prove that \(y_1\) and \(y_2\) span the solution space?
  - (d) What differential equation has characteristic polynomial \(p(r) = r^2(r - 1)^2(r + 2)\)?
  - (e) What is the dimension of the solution space of the differential equation in (d)?
  - (f) Write the general solution to the differential equation in (a).

- 2.2 True or False: The general solution to the following differential equation is \(y = Ae^t - Be^{2t} + Ce^{-3t}\):

```
y^{(4)} - y^{(3)} - 7y^{(2)} + 13y' - 6y = 0
```

### EXERCISES

- 2.58 Prove that the solution space to equation (2.17) on page 129 is a subspace of \(C^\infty(\mathbb{R})\).

- 2.59 For each equation find all solutions of the form \(y(t) = e^{rt}\) and, if possible, find a basis for the solution space.

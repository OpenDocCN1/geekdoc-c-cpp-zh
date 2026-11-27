The roots are \(r=0, r=-1\), and \(r=-2\) corresponding to the solutions

```
1, \quad e^{-t}, \quad e^{-2t}
```

These functions are linearly independent by Theorem 2.10. From Theorem 2.9, the solution space is three-dimensional. Hence, the general solution to the differential equation is

```
y(x) = c_1 + c_2 e^{-t} + c_3 e^{-2t}
```

where the \(c_i\) are arbitrary constants.

As in Example 2.12, \(y = e^{rt}\) solves equation (2.17) if and only if \(p(r) = 0\), where

```
p(r) = a_n r^n + a_{n-1} r^{n-1} + \dots + a_0 = 0 \quad (2.18)
```

The polynomial \(p(r)\) is called the **characteristic polynomial** for the equation.

# EXAMPLE 2.13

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
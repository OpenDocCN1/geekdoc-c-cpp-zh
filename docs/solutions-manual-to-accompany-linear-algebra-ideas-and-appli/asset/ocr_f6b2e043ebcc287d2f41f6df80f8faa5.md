The matrix Q is [U, U3] where U3 = X3/|X3|. Hence,

```
Q = \frac{1}{\sqrt{6}} \begin{bmatrix} \sqrt{3} & \sqrt{2} & 1 \\ 0 & \sqrt{2} & -2 \\ \sqrt{3} & -\sqrt{2} & -1 \end{bmatrix}
```

Thus, the singular value decomposition is

```
A = Q'[D, 0]Q'
= \frac{1}{\sqrt{12}} \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 4 & 0 & 0 \\ 0 & \sqrt{6} & 0 \end{bmatrix} \begin{bmatrix} \sqrt{3} & \sqrt{2} & 1 \\ 0 & \sqrt{2} & -2 \\ \sqrt{3} & -\sqrt{2} & -1 \end{bmatrix}'
```

# Application of the SVD to Least-Squares Problems

In Section 6.5 we discussed the least squares technique, which is a way of finding the "best possible" solution to an inconsistent system AX = B. We simply replace this system with A'AX = A'B. Remarkably, as shown in Section 6.5, this new system is consistent and any solution X has the property that |AX - B| is as small as possible. The unique X that is also orthogonal to the nullspace of A is "the" least-squares solution to the system." (Other solutions are referred to as "a least-squares solution to the system.")

The least-squares solution X is easily computed using the RSVD of A. Specifically, let

```
A = VDU'
```

as in formula (6.89). Then the least-squares solution is determined by

```
A'AX = A'B
UDV'VDU'X = UDV'B
UD^2U'X = UDV'B
```

The last equation is valid if

```
DU'X = V'B
```

This equation, in turn, is valid if

```
X = A^+B
```

where

```
A^+ = UD^{-1}V' (6.95)
```
where the prime indicates $\overline{\mathcal{B}}$ coordinates. It follows that

$L(X)' = M(X')$

where

$M = [L(X_1)', L(X_2)', ..., L(X_n)']$ (3.40)

Thus, the $i$th column of $M$ is the $\overline{\mathcal{B}}$ coordinate vector of $L(X)$.

# EXAMPLE 3.22

Compute the matrix $M$ that represents the linear transformation $L$ in Example 3.20 using the ordered basis $\mathcal{B} = \{1, (x-1), (x-1)^2\}$ for the domain and $\overline{\mathcal{B}} = \{1, (x-2), (x-2)^2\}$ for the target space.

Solution. The columns of $M$ are the $\overline{\mathcal{B}}$ coordinates for the images of the elements of $\mathcal{B}$. We compute

+   $L(1) = 1$
+   $= 1 + 0(x-2) + 0(x-2)^2$
+   $L(x-1) = x^2(x-1)'' - (x-1)' + (x-1) = x-2$
+   $= 0 + (x-2) + 0(x-2)^2$
+   $L((x-1)^2) = x^2((x-1)^2)'' - ((x-1)^2)' + (x-1)^2 = 3x^2 - 4x - 3$
+   $= 3((x-2) + 2)^2 - 4((x-2) + 2) - 3$
+   $= 7 + 8(x-2) + 3(x-2)^2$

Hence,

+   $L(1)' = [1, 0, 0]'$
+   $L(x-1)' = [0, 1, 0]'$
+   $L((x-1)^2)' = [7, 8, 3]'$

Thus,

$M = $
| 1 | 0 | 7 |
|---|---|---|
| 0 | 1 | 8 |
| 0 | 0 | 3 |

The coordinate transformation on a vector space $\mathcal{V}$ provides what is called an "isomorphism" of $\mathcal{V}$ with $\mathbb{R}^n$, which simply means a way of converting elements of $\mathcal{V}$ into elements of $\mathbb{R}^n$ and vice versa.
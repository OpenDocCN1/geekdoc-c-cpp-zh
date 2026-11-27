Assume that $B$ was reported, inaccurately, to be $B + \Delta B$, where $\Delta B \neq \mathbf{0}$. The computed value of $X$ is then

\( X' = A^{-1}(B + \Delta B) \n= X + \Delta X, \quad \Delta X = A^{-1} \Delta B \)

and, using Proposition 8.1, the error is

\( |\Delta X|_1 = |A^{-1} \Delta B|_1 \le \|A^{-1}\| \|\Delta B\|_1 \) (8.9)

On the other hand, from Proposition 8.1 again,

\( |B|_1 = |AX|_1 \le \|A\| \|X\|_1 \) (8.10)

which implies that

\( \frac{1}{|X|_1} \le \frac{\|A\|}{|B|_1} \) (8.11)

Thus (8.9) and (8.11) together imply

\( \frac{|\Delta X|_1}{|X|_1} \le \|A^{-1}\| \|A\| \frac{\|\Delta B\|_1}{|B|_1} \) (8.12)

The fraction on the right is the fractional error in the reported value of $B$ and the fraction on the left is the fractional error in the computed value of $X$. Thus, the percentage error can increase by a factor of at most $\|A^{-1}\| \|A\|$.

Exercise 8.7 shows that there exist choices of $B$ and $\Delta B$ for which inequality (8.12) becomes an equality, and hence magnification of the percentage of error by a factor of $\|A^{-1}\| \|A\|$ will be observed for some choice of $B$ and $\Delta B$. Note that if $A$ is as in Example 8.1, $\|A^{-1}\| \|A\| = 400$, implying the potential of a 400-fold increase in the percentage of error, which we observed.

**Definition 8.3** If $A$ is an \( n \times n \) invertible matrix, then \(\text{cond}(A) = \|A^{-1}\| \|A\|\) is the **condition number** for $A$ in the one-norm.

As the above discussion shows, systems having coefficient matrices with large condition numbers require special care.

**Proposition 8.2** For all \( n \times n \) matrices $A$ and $B$, \(\|AB\| \le \|A\| \|B\|\). In particular, if $A$ is invertible, \( 1 \le \text{cond}(A) \).
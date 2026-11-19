
- 4. Repeat the previous exercise with the following homogeneous linear system:

\(\begin{cases} x_1 + x_2 + x_3 + x_4 &= 0 \\ -2x_1 - x_2 + x_3 + 3x_4 &= 0 \\ 3x_1 + 4x_2 + 6x_3 + 8x_4 &= 0 \end{cases}\)

- 5. Repeat the previous exercise with the following homogeneous linear system:

\(\begin{cases} x_1 + x_2 + 2x_3 - x_4 &= 0 \\ -x_1 - x_2 - x_3 + x_4 &= 0 \\ 2x_1 + 2x_2 + 4x_3 - 2x_4 &= 0 \end{cases}\)

- 6. Prove Lemma 3.8.

- 7. Complete the proof of Lemma 3.9.

- 8. Prove Lemma 3.11.

- 9. Prove Corollary 3.3.

- 10. Prove Corollary 3.4.

## 3.7 APPLICATION: DIMENSION THEOREMS

In this section, we illustrate a technique called a counting argument. These counting arguments will be a consequence of the two dimension theorems proved in this section. The first dimension theorem is a result we would expect to be true if dimension is indeed measuring size in some sense. First, we need a lemma.

### **Lemma 3.12** For \(v_1, ..., v_n \in V\) a vector space, the following are equivalent:

- i. The vectors \(v_1, ..., v_n\) represent a maximal number of linearly independent vectors in \(V\).

- ii. \(v_1, ..., v_n\) form a basis for \(V\).

**Proof 3.21** To show that i. implies ii. We need to show that \(v_1, ..., v_n\) span \(V\). Suppose to the contrary that they don't span \(V\). This means there exists a \(v \in V\) not in the span of \(v_1, ..., v_n\). By Lemma 3.7, \(v_1, ..., v_n, v\) are linearly independent. But this contradicts the fact that \(v_1, ..., v_n\) is a largest number of linearly independent vectors in \(V\). Hence, it must be the case that \(v_1, ..., v_n\) form a basis for \(V\). The reverse implication is left as an exercise.

### **Theorem 3.13 (Subspace Dimension Theorem)** Let \(V\) be a vector space with finite dimension and \(U\) be a subspace of \(V\). Then

- i. \(\dim U \le \dim V\).

- ii. \(\dim U = \dim V\) iff \(U = V\)

**Proof 3.22** Let \(v_1, \dots, v_n\) be a basis for \(V\) (so \(\dim V = n\)). To prove \(i\), if \(U = \{0\}\) then certainly \(\dim U = 0 \le \dim V\), so we can assume that \(U \neq \{0\}\). Consider all collections \(u_1, \dots, u_k \in U\) which are linearly independent. Such collections exist since, for instance, a single \(0 \neq u \in U\) is linearly independent. By Lemma 3.6, for every such collection we have \(k \le n\) (i.e. there is a bound on how large \(k\) can be). Hence, there is a collection \(u_1, \dots, u_k\) linearly independent with \(k\) largest. By Lemma 3.12, this largest collection forms a basis for \(U\). Thus, \(\dim U = k \le n = \dim V\).

To prove \(ii\), one direction is trivial: If \(U = V\) then certainly \(\dim U = \dim V\). Now let's assume that \(\dim U = \dim V\). Choose \(u_1, \dots, u_n\) a basis for \(U\). Since \(u_1, \dots, u_n\) are linearly independent in \(V\), by Lemma 3.10, \(u_1, \dots, u_n\) is a basis for \(V\), and so they span \(V\). Thus,

```
\(V = \text{span}(u_1, \dots, u_n) = U.\)
```

### Example 3.60 We will see important applications of the above dimension theorem as the material develops. Here is trivial example to illustrate its application. We have seen that \([1, 0, 0], [1, 1, 0], [1, 1, 1]\) are linearly independent in \(\mathbb{R}^3\). Define the subspace \(U = \text{span}([1, 0, 0], [1, 1, 0], [1, 1, 1])\). Certainly, \([1, 0, 0], [1, 1, 0], [1, 1, 1]\) form a basis for \(U\). Hence, \(\dim U = 3 = \dim \mathbb{R}^3\). By Theorem 3.13.ii, it follows that \(U = \mathbb{R}^3\).

We give some intuition for the second dimension theorem. Consider two sets \(X\) and \(Y\). Define \(|X|\) to be the number of elements in the set \(X\). A formula which counts the number of elements in the union of \(X\) and \(Y\) is

```
\(|X \cup Y| = |X| + |Y| - |X \cap Y|,\)
```

since \(|X| + |Y|\) counts \(|X \cap Y|\) twice. An analogous result holds for subspaces and their dimensions. Let \(U\) and \(W\) be subspaces of a vector space \(V\). Recall from previous exercises that \(U \cup W\) is not necessarily a subspace, but that \(U + W\) and \(U \cap W\) are subspaces. Thus, our above will be phrased slightly differently from the set theoretic result we stated above.

### Theorem 3.14 (Sum Dimension Theorem) Let \(U\) and \(W\) be subspaces of a finite dimensional vector space \(V\). Then

```
\(\dim(U + W) = \dim U + \dim W - \dim(U \cap W).\)
```

**Proof 3.23** If \(U\) or \(W\) equals \(\{0\}\) the result follows easily (check). Now let's consider the case when \(U \cap W = \{0\}\). Select any bases \(u_1, \dots, u_k\) for \(U\) and \(w_1, \dots, w_\ell\) for \(W\). We will show that \(u_1, \dots, u_k, w_1, \dots, w_\ell\) forms a basis for \(U + W\). Having shown this, we can arrive at the desired conclusion that

```
\(\dim(U + W) = k + \ell = k + \ell - 0 = \dim U + \dim W - \dim(U \cap W).\)
```

First, we show \(u_1, \dots, u_k, w_1, \dots, w_\ell\) span \(U + W\). Take any \(u + w \in U + W\) where \(u \in U\) and \(w \in W\). Since \(u_1, \dots, u_k\) is a basis for \(U\), there exist scalars \(a_1, \dots, a_k\) such that \(u = a_1u_1 + \dots + a_ku_k\). Similarly, there exist scalars \(b_1, \dots, b_\ell\) such that \(w = b_1w_1 + \dots + b_\ell w_\ell\). But then

\(u + w = a_1u_1 + \dots + a_ku_k + b_1w_1 + \dots + b_\ell w_\ell\).

Now we show \(u_1, \dots, u_k, w_1, \dots, w_\ell\) are linearly independent. Suppose that \(a_1u_1 + \dots + a_ku_k + b_1w_1 + \dots + b_\ell w_\ell = 0\). Rewrite this equation as

\(a_1u_1 + \dots + a_ku_k = (-b_1)w_1 + \dots + (-b_\ell)w_\ell\).

Set

\(v = a_1u_1 + \dots + a_ku_k = (-b_1)w_1 + \dots + (-b_\ell)w_\ell\).

Notice that this equation implies that \(v \in U\) and \(v \in W\), hence \(v \in U \cap W\). Since \(U \cap W = \{0\}\), this implies \(v = 0\) which yields the equations

\(a_1u_1 + \dots + a_ku_k = 0\) and \((-b_1)w_1 + \dots + (-b_\ell)w_\ell = 0\).

Since \(u_1, \dots, u_k\) and \(w_1, \dots, w_\ell\) are each linearly independent, we have \(a_1 = \dots = a_k = 0\) and \(b_1 = \dots = b_\ell = 0\). Hence, \(u_1, \dots, u_k, w_1, \dots, w_\ell\) are linearly independent and so a basis for \(U + W\).

Finally, we consider the case when \(U \cap W \neq \{0\}\). This case will be similar to the previous case with an additional twist. Choose a basis \(v_1, \dots, v_m\) for \(U \cap W\). By Lemma 3.7, we can extend these vectors to \(v_1, \dots, v_m, u_{m+1}, \dots, u_k\) a basis for \(U\). For the same reason we can also extend them to \(v_1, \dots, v_m, w_{m+1}, \dots, w_\ell\) a basis for \(W\). We will show that \(v_1, \dots, v_m, u_{m+1}, \dots, u_k, w_{m+1}, \dots, w_\ell\) form a basis for \(U + W\). Having shown this, we can arrive at the desired conclusion that

```
\(\dim(U + W) = k + \ell - m = \dim U + \dim W - \dim(U \cap W).\)
```

First, we show \(v_1, \dots, v_m, u_{m+1}, \dots, u_k, w_{m+1}, \dots, w_\ell\) span \(U + W\). Take any \(u + w \in U + W\) where \(u \in U\) and \(w \in W\). Since \(v_1, \dots, v_m, u_{m+1}, \dots, u_k\) is a basis for \(U\), there exist scalars \(a_1, \dots, a_k\) such that \(u = a_1v_1 + \dots + a_mv_m + a_{m+1}u_{m+1} + \dots + a_ku_k\). Similarly, there exist scalars \(b_1, \dots, b_\ell\) such that \(w = b_1v_1 + \dots + b_mv_m + b_{m+1}w_{m+1} + \dots + b_\ell w_\ell\). But then

\(u + w = (a_1 + b_1)v_1 + \dots + (a_m + b_m)v_m + a_{m+1}u_{m+1} + \dots + a_ku_k + b_{m+1}w_{m+1} + \dots + b_\ell w_\ell\).

Now we show \(v_1, \dots, v_m, u_{m+1}, \dots, u_k, w_{m+1}, \dots, w_\ell\) are linearly independent. Suppose that

```
\(a_1v_1 + \cdots + a_m v_m + a_{m+1} u_{m+1} + \cdots + a_k u_k + b_{m+1} w_{m+1} + \cdots + b_\ell w_\ell = 0.\)
```

Let's refer to the equation above as (*). Rewrite equation (*) as

```
\(a_1v_1 + \cdots + a_m v_m + a_{m+1} u_{m+1} + \cdots + a_k u_k = (-b_{m+1}) w_{m+1} + \cdots + (-b_\ell) w_\ell.\)
```

Set

```
\(v = a_1 v_1 + \cdots + a_m v_m + a_{m+1} u_{m+1} + \cdots + a_k u_k = (-b_{m+1}) w_{m+1} + \cdots + (-b_\ell) w_\ell.\)
```

Notice that this equation implies that \(v \in U\) and \(v \in W\), hence \(v \in U \cap W\). Since \(v_1, \dots, v_m\) is a basis for \(U \cap W\), there exist scalars \(c_1, \dots, c_m\) such that \(v = c_1 v_1 + \cdots + c_m v_m\). In particular,

```
\(c_1 v_1 + \cdots + c_m v_m = (-b_{m+1}) w_{m+1} + \cdots + (-b_\ell) w_\ell,\)
```

which implies that

```
\(c_1 v_1 + \cdots + c_m v_m + b_{m+1} w_{m+1} + \cdots + b_\ell w_\ell = 0.\)
```

Since \(v_1, \dots, v_m, w_{m+1}, \dots, w_\ell\) are linearly independent, this implies that \(b_{m+1} = \cdots = b_\ell = 0\) (as well as \(c_1 = \cdots = c_m = 0\)). Returning to our original equation (*), it becomes

```
\(a_1 v_1 + \cdots + a_m v_m + a_{m+1} u_{m+1} + \cdots + a_k u_k = 0.\)
```

Since \(v_1, \dots, v_m, u_{m+1}, \dots, u_k\) are linearly independent, this implies that \(a_1 = \cdots = a_k = 0\).

Hence, \(v_1, \dots, v_m, u_{m+1}, \dots, u_k, w_{m+1}, \dots, w_\ell\) are linearly independent and so a basis for \(U + W\).

### Example 3.61 Let \(V = P_3\) and consider the following subspaces:

```
\(U = \{a + bx - ax^2 + cx^3 \mid a, b, c \in \mathbb{R}\}\)
```

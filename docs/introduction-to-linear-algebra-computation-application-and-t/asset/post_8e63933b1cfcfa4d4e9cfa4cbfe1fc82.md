
To prove vi, either \(a = 0\) (and we have reached one of the conclusions) or \(a \neq 0\). In this latter case we need to show that \(u = 0\). Since \(a \neq 0\), we can multiply both sides of the equation by \(1/a\) to get \((1/a)(av) = (1/a)0\). Using properties of a vector space and part iii, this equation simplifies to \(u = 0\) and we are done.

## EXERCISES

- 1. Let \(V\) have the same vectors as \(\mathbb{R}^2\) and define

  \([a_1, a_2] + [b_1, b_2] = [a_1 + b_1, 0],\)

  \(a[a_1, a_2] = [aa_1, 1].\)

  Determine which of the nine properties of a vector space fail for this structure.

- 2. Let \(V\) have the same vectors as \(\mathbb{R}^2\) and define

  \([a_1, a_2] + [b_1, b_2] = \left[ \sqrt[3]{a_1^3 + b_1^3}, \sqrt[3]{a_2^3 + b_2^3} \right],\)

  \(a [a_1, a_2] = \left[ \sqrt[3]{aa_1}, \sqrt[3]{aa_2} \right].\)

  Decide whether or not \(V\) together with these operations forms a vector space.

- 3. Let \(V = \{(a, b) \mid a, b \geq 0\}\) and define

  \([a_1, a_2] + [b_1, b_2] = \left[ \sqrt{a_1^2 + b_1^2}, \sqrt{a_2^2 + b_2^2} \right],\)

  \(a [a_1, a_2] = \left[ \sqrt[3]{aa_1}, \sqrt{aa_2} \right].\)

  Decide whether or not \(V\) together with these operations forms a vector space.

- 4. Let \(V\) be the collection of \(n \times n\) matrices. Define vector addition by \(A + B = AB\) (matrix multiplication) and the usual scalar multiplication. Decide whether or not \(V\) together with these operations forms a vector space.

- 5. Let \(V\) be the collection of \(n \times n\) invertible matrices. Define vector addition by \(A + B = AB\) (matrix multiplication) and the usual scalar multiplication. Decide whether or not \(V\) together with these operations forms a vector space.

- 6. Let \( V \) be the collection of \( n \times n \) matrices with determinant 1. Define vector addition by \( A + B = AB \) (matrix multiplication) and the usual scalar multiplication. Decide whether or not \( V \) together with these operations forms a vector space.

- 7. Let \( V \) be the collection of \( n \times n \) matrices. Define vector addition by \( A + B = AB \) (matrix multiplication) and scalar multiplication by \( aA = \frac{1}{a}A \) (the right-hand side represents the usual scalar multiplication). Determine which of the nine properties of a vector space fail in this setting.

- 8. Let \( V \) be the collection of polynomials. Define vector addition as follows:
  \((a_0 + a_1 x + \cdots + a_n x^n) + (b_0 + b_1 x + \cdots + b_n x^n) = (a_0 b_0) + (a_1 b_1) x + \cdots + (a_n b_n) x^n\)
  Define scalar multiplication as follows:
  \(c(a_0 + a_1 x + \cdots + a_n x^n) = (c a_0) + (c a_1) x + \cdots + (c a_n) x^n\)
  Decide which of the axioms of a vector space fail and when they do provide a counterexample.

- 9. Let \( V \) be the collection of real-valued functions. Define vector addition by composition of functions, i.e. \((f + g)(x) = f(g(x))\) and scalar multiplication as the usual one for \(\mathcal{F}\). Decide which of the axioms of a vector space fail and when they do provide a counterexample.

- 10. Let \( V \) be real numbers (i.e. scalars) with vector addition being scalar addition and scalar multiplication being multiplication of scalars. Show that \( V \) together with these operations forms a vector space.

- 11. Let \( V \) be real numbers with vector addition defined by \( a + b = ab \) (multiplication of real numbers) and \( a \cdot b = a^b \) (the usual exponentiation). Which properties of a vector space are satisfied under this definition?

- 12. Let \( V_1, \dots, V_n \) be vector spaces with respective operations \( +_1, \dots, +_n \) and \( \cdot_1, \dots, \cdot_n \). Define \( V = \{(v_1, \dots, v_n) \mid v_1 \in V_1, \dots, v_n \in V_n\} \). with addition defined by
  \((v_1, \dots, v_n) + (u_1, \dots, u_n) = (v_1 +_1 u_1, \dots, v_n +_n u_n)\)
  and scalar multiplication defined by
  \(a(v_1, \dots, v_n) = (a \cdot_1 v_1, \dots, a \cdot_n v_n)\).
  Prove that $V$ is a vector space with these defined operations.

- 13. This exercise will shed some light as to how our non-classical vector space was formulated.
  - a. Let \((V, +, \cdot)\) be a vector space and \(f : V \longrightarrow V\) be a bijection (i.e. \(f\) is one-to-one and maps onto \(V\)). Define the following two new operations \(\oplus\) and \(\odot\):

    For \(u, v \in V, u \oplus v = f^{-1}(f(u) + f(v))\).

    For \(a \in \mathbb{R}\) and \(v \in V, a \odot v = f^{-1}(a \cdot f(v))\).

    Show that \((V, \oplus, \odot)\) forms a vector space.
  - b. Referring to part a, find the bijection \(f\) which yields our non-classical vector space in the section.

## 3.2 SUBSPACE

Every algebraic structure has a notion of a sub-algebraic structure and vector spaces are no exception.

Definition 3.2 A non-empty subset $U$ of a vector space $V$ is a subspace if $U$ together with the operations defined for $V$ is a vector space in its own right.

Before giving any examples we first prove a fact that will make it easier to verify whether or not a given subset of a vector space is a subspace. It states that one doesn't need to check all nine properties of a vector space to ensure that $U$ is a subspace, but rather only one of the properties. This is certainly a time saver.

Lemma 3.1 A non-empty subset $U$ of a vector space $V$ is a subspace iff $U$ satisfies Property 0 of a vector space, namely

- a. If $u_1, u_2 \in U$, then $u_1 + u_2 \in U$. (Closure under Addition)
- b. If $a \in \mathbb{R}$ and $u \in U$, then $au \in U$. (Closure under Scalar Multiplication)

Proof 3.5 One direction of the “if” is immediate (assuming $U$ is a subspace). Now assume that $U$ satisfies Property 0. We need to show Properties 1 through 8 hold as well, and so we will be done.

First note that Properties 1, 2, 5-8 are what we call inherited from the vector space $V$. For instance, since all the vectors in $V$ commute (Property 1) certainly the vectors in the subset $U$ also commute.

To prove Property 4, let $u \in U$. We need to show that $u$ has an additive inverse also in $U$. In $V$ we know $-u$ exists. But since $U$ satisfies Property 0, $-u = (-1)u \in U$.

To prove Property 3, we know there is a $0$ in $V$. We show this same $0$ is in $U$ as well. Take any $u \in U$ (here we use the fact that $U$ is non-empty). From what we just proved we know there exists $-u \in U$. Now by Property 0, $0 = u + (-u) \in U$.

We give several examples of subspaces of the classical vector spaces presented in the previous section.

### Example 3.11 Consider the following subset of $\mathbb{R}^2$:

\[
U = \{[a, b] \in \mathbb{R}^2 \mid a + b = 0\}.
\]

Sometimes it is useful to put in words the property which defines U. In this case, a vector from $\mathbb{R}^2$ is in U if the sum of its coordinates is equal to zero. Using Lemma 3.1 above we show U satisfies Property 0 and thus is a subspace of $\mathbb{R}^2$. Recall that there are two parts of Property 0 that need to be verified.

First, take $[a_1, b_1]$ and $[a_2, b_2]$ in U (so we know that $a_1 + b_1 = 0$ and $a_2 + b_2 = 0$). We need to show that $[a_1, b_1] + [a_2, b_2] = [a_1 + a_2, b_1 + b_2]$ is in U as well. To this end we show that the sum of its coordinates equals zero.

\[
(a_1 + a_2) + (b_1 + b_2) = (a_1 + b_1) + (a_2 + b_2) = 0 + 0 = 0.
\]

Second, take a scalar c and $[a, b] \in U$ (so we know that $a + b = 0$). We need to show that $c[a, b] = [ca, cb]$ is in U as well. Again, we show that the sum of its coordinates equals zero.

\[
ca + cb = c(a + b) = c0 = 0.
\]

Geometrically speaking, U describes the set of all vectors in $\mathbb{R}^2$ whose terminal points lie on the line x + y = 0 or y = -x.

### Example 3.12 We show that \(n \times n\) skew-symmetric matrices (i.e. $A^T = -A$) are a subspace of $M_{nn}$.

First, take two skew-symmetric matrices A and B (so we know that $A^T = -A$ and $B^T = -B$). We need to show that A + B is also skew-symmetric which we do directly using properties of transpose.

\[
(A + B)^T = A^T + B^T = (-A) + (-B) = -(A + B).
\]

Second, take a scalar a and A skew-symmetric (so we know that $A^T = -A$). We need to show that aA is also skew-symmetric.

\[
(aA)^T = aA^T = a(-A) = -(aA).
\]

### Example 3.13 Consider the following subset of $\mathcal{F}$:

\[
U = \{f \in \mathcal{F} \mid f(1) = 0\}.
\]

First, we take f, g in U (so f(1) = 0 and g(1) = 0) and show f + g in U (i.e. we show (f + g)(1) = 0).

\[
(f + g)(1) = f(1) + g(1) = 0 + 0 = 0.
\]

When a substitution goes under a \(\lambda\)-abstraction, as in \([1 \mapsto s](\lambda.2)\) (i.e., \([x \mapsto s](\lambda.y.x)\), assuming that 1 is the index of x in the outer context), the context in which the substitution is taking place becomes one variable longer than the original; we need to increment the indices of the free variables in s so that they keep referring to the same names in the new context as they did before. But we need to do this carefully: we can't just shift every variable index in s up by one, because this could also shift bound variables within s. For example, if s = 2 (\(\lambda.0\) (i.e., s = z (\(\lambda.w.w\)), assuming 2 is the index of z in the outer context), we need to shift the 2 but not the 0. The shifting function below takes a "cutoff" parameter c that controls which variables should be shifted. It starts off at 0 (meaning all variables should be shifted) and gets incremented by one every time the shifting function goes through a binder. So, when calculating \(\uparrow_c^d(t)\), we know that the term t comes from inside c-many binders in the original argument to \(\uparrow^d\). Therefore all identifiers k < c in t are bound in the original argument and should not be shifted, while identifiers k \(\ge\) c in t are free and should be shifted.

# 6.2.1 DEFINITION [SHIFTING]: The d-place shift of a term t above cutoff c, written \(\uparrow_c^d(t)\), is defined as follows:

```
\uparrow_c^d(k) = \begin{cases} k & \text{if } k < c \\ k + d & \text{if } k \ge c \end{cases}
\uparrow_c^d(\lambda.t_1) = \lambda.\uparrow_{c+1}^d(t_1)
\uparrow_c^d(t_1 \, t_2) = \uparrow_c^d(t_1) \, \uparrow_c^d(t_2)
```

We write \(\uparrow^d(t)\) for \(\uparrow_0^d(t)\).

# 6.2.2 EXERCISE [*]:

+   1. What is \(\uparrow^2(\lambda.\lambda.1(0 \, 2))\)?
+   2. What is \(\uparrow^2(\lambda.0 \, 1(\lambda.0 \, 1 \, 2))\)?

# 6.2.3 EXERCISE [**] -: Show that if t is an n-term, then \(\uparrow_c^d(t)\) is an (n+d)-term.

Now we are ready to define the substitution operator [j -> s]t. When we use substitution, we will usually be interested in substituting for the last variable in the context (i.e., j = 0), since that is the case we need in order to define the operation of beta-reduction. However, to substitute for variable 0 in a term that happens to be a \(\lambda\)-abstraction, we need to be able to substitute for the variable number numbered 1 in its body. Thus, the definition of substitution must work on an arbitrary variable.
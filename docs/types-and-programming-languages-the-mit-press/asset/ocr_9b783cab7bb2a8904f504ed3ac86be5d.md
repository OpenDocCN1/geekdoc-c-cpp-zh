Intuitively, lfp works by starting with a set X and using the support relation to reduce it until it becomes empty. Prove that this algorithm is partially correct, in the sense that

+   1. If lfp<sub>F</sub>(X) = true, then X ⊆ μF.

+   2. If lfp<sub>F</sub>(X) = false, then X ⊈ μF.

Can you find a class of generating functions for which lfp<sub>F</sub> is guaranteed to terminate on all finite inputs? □

# 21.6 More Efficient Algorithms

Although the gfp algorithm is correct, it is not very efficient, since it has to recompute the support of the whole set X every time it makes a recursive call. For example, in the following trace of gfp on the function E from Figure 21-2,

```
gfp({a})
= gfp({a, b, c})
= gfp({a, b, c, e, f, g})
= gfp({a, b, c, e, f, g, d})
= true.
```

Note that support(a) is recomputed four times. We can refine the algorithm to eliminate this redundant recomputation by maintaining a set A of assumptions whose support sets have already been considered and a set X of goals whose support has not yet been considered.

# 21.6.1 DEFINITION: Suppose F is an invertible generating function. Define the function gfp<sub>F</sub><sup>a</sup> (or just gfp<sup>a</sup>) as follows (the superscript “a” is for “assumptions”):

```
gfp<sup>a</sup>(A, X) = if support(X) = 1, then false
             else if X = ∅, then true
             else gfp<sup>a</sup>(A ∪ X, support(X) \ (A ∪ X)).
```

In order to check x ∈ vF, compute gfp<sup>a</sup>(∅, {x}). □

This algorithm (like the two following algorithms in this section) computes the support of each element at most once. A trace for the above example looks like this:

```
gfp<sup>a</sup>(∅, {a})
= gfp<sup>a</sup>({a}, {b, c})
= gfp<sup>a</sup>({a, b, c}, {e, f, g})
= gfp<sup>a</sup>({a, b, c, e, f, g}, {d})
= gfp<sup>a</sup>({a, b, c, e, f, g, d}, ∅)
= true.
```
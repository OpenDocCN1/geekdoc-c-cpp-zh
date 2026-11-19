2. Vector Addition, in which two vectors are added together. We will denote vector addition of vectors u and v by u + v.

V together with its two operations, must also satisfy the following axioms in order to be a vector space:

+   0. For all u, v ∈ V and scalar a, we have u + v, au ∈ V.
+   1. For all u, v ∈ V, u + v = v + u.
+   2. For all u, v, w ∈ V, (u + v) + w = u + (v + w).
+   3. There exists 0 ∈ V, such that for all u ∈ V, u + 0 = u.
+   4. For each u ∈ V, there is a v ∈ V, such that u + v = 0.
+   5. For all u, v ∈ V and scalar a, a(u + v) = au + av.
+   6. For all u ∈ V and scalars a, b, (a + b)u = au + bu.
+   7. For all u ∈ V and scalars a, b, (ab)u = a(bu).
+   8. For all u ∈ V, 1u = u.

The 0 in Property 3 is called the **zero vector** and the v in Property 4 is called the **additive inverse** of u and is denoted symbolically as -u (the use of the definite article the in front of 0 and v will be justified at the end of this section).

We now give the four classical examples of a vector space which will appear over and over again in the remainder of the text. For this reason the reader should be sure to have a comfortable familiarity with these four examples. The first two examples should already be quite familiar. For each example, in order for the example to be complete, it is necessary to define what the set of vectors are as well as the two operations of scalar multiplication and vector addition.

# **Example 1 is Tuples**: Define the vectors to be

```
\(\mathbb{R}^n = \{(a_1, \dots, a_n) : a_1, \dots, a_n \in \mathbb{R}\}.\)
```

Define vector addition by

```
\([a_1, \dots, a_n] + [b_1, \dots, b_n] = [a_1 + b_1, \dots, a_n + b_n].\)
```

For each scalar a, define scalar multiplication by

```
\(a[a_1, \dots, a_n] = [aa_1, \dots, aa_n].\)
```

Theorem 1.1 verified that \(\mathbb{R}^n\) satisfies the axioms of a vector space. Hence, \(\mathbb{R}^n\) together with these two operations forms a vector space.
boundary-value problems using finite differences and steady-state solutions of the one-dimensional problem with the finite-element approach (Chap. 31).

# ## 27.2 EIGENVALUE PROBLEMS

Eigenvalue, or characteristic-value, problems are a special class of boundary-value problems that are common in engineering problem contexts involving vibrations, elasticity, and other oscillating systems. In addition, they are used in a wide variety of engineering contexts beyond boundary-value problems. Before describing numerical methods for solving these problems, we will present some general background information. This includes discussion of both the mathematics and the engineering significance of eigenvalues.

# ### 27.2.1 Mathematical Background

Part Three dealt with methods for solving sets of linear algebraic equations of the general form

```
[A]{X} = {B}
```

Such systems are called nonhomogeneous because of the presence of the vector {B} on the right-hand side of the equality. If the equations comprising such a system are linearly independent (that is, have a nonzero determinant), they will have a unique solution. In other words, there is one set of x values that will make the equations balance.

In contrast, a homogeneous linear algebraic system has the general form

```
[A]{X} = 0
```

Although nontrivial solutions (that is, solutions other than all x's = 0) of such systems are possible, they are generally not unique. Rather, the simultaneous equations establish relationships among the x's that can be satisfied by various combinations of values.

Eigenvalue problems associated with engineering are typically of the general form

```
(a11 - λ)x1 + a12x2 + ... + a1nxn = 0
 a21x1 + (a22 - λ)x2 + ... + a2nxn = 0
  .                     .           .
  .                     .           .
  .                     .           .
an1x1 + an2x2 + ... + (ann - λ)xn = 0
```

where λ is an unknown parameter called the eigenvalue, or characteristic value. A solution {X} for such a system is referred to as an eigenvector. The above set of equations may also be expressed concisely as

```
[(A) - λ[I]]{X} = 0 (27.4)
```

The solution of Eq. (27.4) hinges on determining λ. One way to accomplish this is based on the fact that the determinant of the matrix [(A) - λ[I]] must equal zero for nontrivial solutions to be possible. Expanding the determinant yields a polynomial in λ. The roots of this polynomial are the solutions for the eigenvalues. An example of this approach will be provided in the next section.
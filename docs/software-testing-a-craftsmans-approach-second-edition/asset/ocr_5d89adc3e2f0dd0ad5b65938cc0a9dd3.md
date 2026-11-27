range corresponds to exactly one element of the domain. When this happens, it is always possible to find an inverse function (see the YesterDate problem in Chapter 2) that is one-to-one from the range back to the domain.

All this is important for testing. The into versus onto distinction has implications for domain- and range-based functional testing, and one-to-one functions require much more testing than many-to-one functions.

# ## 3.2.3 Function Composition

Suppose we have sets and functions such that the range of one is the domain of the next:

```
f : A → B
g : B → C
h : C → D
```

When this occurs, we can compose the functions. To do this, let us refer to specific elements of the domain and range sets a ∈ A, b ∈ B, c ∈ C, d ∈ D, and suppose that f(a) = b, g(b) = c, and h(c) = d. Now the composition of functions g and f is:

```
h ◦ g ◦ f(a) = h(g(f(a)))
= h(g(b))
= h(c)
= d
```

Function composition is a very common practice in software development; it is inherent in the process of defining procedures and subroutines. We have an example of it in the commission program, in which:

```
f₁(locks, stocks, barrels) = sales
f₂(sales) = commission
```

Composed chains of functions can be problematic for testers, particularly when the range of one function is a proper subset of the domain of the “next” function in the chain. Figure 3.4 shows how this can happen in a program defined by a dataflow diagram.

In the causal flow, the composition g · f(a) (which we know to be g(b), which yields c) is a rather assemblyline-like process. In the noncausal flow, the possibility of more than one source of b values for the datastore B raises two problems for testers. Multiple sources of b values might raise problems of domain/range compatibility; and even if this is not a problem, there might be timing anomalies with respect to b values. (What if g used an “old” b value?)

A special case of composition can be used, which helps testers in a curious way. Recall we discussed how one-to-one onto functions always have an inverse function. It turns out that this inverse function is unique and is guaranteed to exist (again, the math folks would prove this). If f is a one-to-one function from A onto
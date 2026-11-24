6. The core join calculus specified in section 5.3.1, does not consider polyadic messages as part of its syntax. How would you encode the behavior of the following full join calculus expression in the core join calculus:

```
def f s{x,y} > t{x,y} in s{u,v}.
```

7. The core join calculus specified in section 5.3.1, does not consider multiple definitions as part of its syntax. How would you encode the nondeterministic behavior of the following full join calculus expression in the core join calculus:

```
def f s{} <> x{} ^ s{} <> y{} in s{} .
```

8. Using the operational semantics of the core join calculus described in section 5.3.2, prove:

```
def ready(printer) | job(file) > printer(file) in ready(laser) | job(f1)
|-> def ready(printer) | job(file) > printer(file) in laser(f1).
```

9. In the operational semantics of the core join calculus described in section 5.3.2, why is the side condition fv(D) ∩ dv(δ) = ∅ significant in the operational semantics rule:

```
def D in P -> def D in P' if fv(D) ∩ dv(δ) = ∅.
```

Give an example, where a reduction would be incorrect if the side condition were not enforced.

10. Example 5.8 assumes that reductions of an arbitrary process P with no free names (in the λ calculus, termed combinators) cannot possibly create a new expression with free names. Prove this assumption. That is, prove:

```
fv(P) = ∅ ^ P -->* P' ==> fv(P') = ∅
```

11. Reduce the join calculus expression 5.3, where

```
P = def c{g,s} > s{w1,k} in mckell{w0,c}.
```

12. The dining philosophers example given in join calculus expression 5.6 cannot end up in deadlock, since a philosopher atomically chooses both chopsticks or none. Modify the example to allow the potential for deadlock to arise.

# Note

1. We use the product notation for parallel process composition, i.e., Π_{0<=i<n} P_i = P_0 | P_1 | ... | P_{n-1}.
# **20.2.1 SOLUTION:** Here are some of the more interesting examples in iso-recursive form:

```
Hungry = μA. Nat – A;
f = fix (λf: Nat–Hungry. λn:Nat. fold [Hungry] f);
ff = fold [Hungry] f;
ff1 = (unfold [Hungry] ff) 0;
ff2 = (unfold [Hungry] ff1) 2;
```

```
fixr = 
λf:T–T.
(λx:(μA.A–T). f ((unfold [μA.A–T] x) x))
(fold [μA.A–T] (λx:(μA.A–T). f ((unfold [μA.A–T] x) x)));
```

```
D = μX. X–X;
lam = λf:D–D. fold [D] f;
ap = λf:D. λa:D. (unfold [D] f) a;
```

```
Counter = μC. {get:Nat, inc:Unit–C};
c = let create = fix (λcr: {x:Nat}–Counter. λs: {x:Nat}.
fold [Counter]
{get = s.x,
inc = λ_:Unit. cr {x≠succ(s.x)}})
in create {x=0};
c1 = (unfold [Counter] c).inc unit;
(unfold [Counter] c1).get;
```

# **21.1.7 SOLUTION:**

| E2(Ø) = {a} | E2({a,b}) = {a,c} |
| E2({a}) = {a} | E2({a,c}) = {a,b} |
| E2({b}) = {a} | E2({b,c}) = {a,b} |
| E2({c}) = {a,b} | E2({a,b,c}) = {a,b,c} |

The E2-closed sets are {a} and {a,b,c}. The E2-consistent sets are Ø, {a}, and {a,b,c}. The least fixed point of E2 is {a}. The greatest fixed point is {a,b,c}.

# **21.1.9 SOLUTION:** To prove the principle of ordinary induction on natural numbers, we proceed as follows. Define the generating function F ∈ P(N) → P(N) by

```
F(X) = {0} ∪ {i + 1 | i ∈ X}.
```

Now, suppose we have a predicate (i.e., a set of numbers) P such that P(0) and such that P(i) implies P(i+1). Then, from the definition of F, it is easy to
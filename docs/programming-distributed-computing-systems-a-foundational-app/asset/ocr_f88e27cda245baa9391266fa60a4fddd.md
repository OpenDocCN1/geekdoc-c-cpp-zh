```
def a(x) > b(x) in a(y) | def a(x) > c(x) in a(z)
```

ensures that this expression can evolve only as

```
def a(x) > b(x) in b(y) | def a(x) > c(x) in c(z).
```

Observing the full deduction following the join calculus structural congruence and operational semantics rules in figure 5.4:

```
emptyset |- def a(x) > b(x) in a(y) | def a(x) > c(x) in a(z)
=> a'(x) > b(x) | a'(y) | def a(x) > c(x) in a(z)       (7.2)
=> a'(x) > b(x) /\ a''(x) > c(x) |- a'(y) | a''(z)      (7.3)
-> a'(x) > b(x) /\ a''(x) > c(x) |- b(y) | a''(z)
-> a'(x) > b(x) /\ a''(x) > c(x) |- b(y) | c(z)
=> a'(x) > b(x) |- b(y) | def a(x) > c(x) in c(z)
<= emptyset |- def a(x) > b(x) in b(y) | def a(x) > c(x) in c(z),
```

we see that the substitutions \sigma_{x'} = {a'/a} used to get expression 7.2 and \sigma_{x''} = {a''/a} used to get expression 7.3 are critical to prevent unintended interactions that would produce atoms b(z) or c(y). Static scoping provides a means to control undesired interference but similarly to the \pi calculus, the scope of a defined name can be extruded to enable interaction with other molecules. For example, consider the following expression:

```
def c(x) > P in def a() > b() in c(a),
```

which, assuming a # fn(P), can evolve to

```
def c(x) > P in def a() > b() in P(a/x),
```

where the scope of defined port a has been extruded to expression P. Let us consider the reduction process:

```
emptyset |- def c(x) > P in def a() > b() in c(a)
=> c(x) > P |- def a() > b() in c(a)
=> c(x) > P /\ a() > b() |- c(a)                      (7.4)
-> c(x) > P /\ a() > b() |- P(a/x)
=> c(x) > P |- def a() > b() in P(a/x)
<= emptyset |- def c(x) > P in def a() > b() in P(a/x),
```
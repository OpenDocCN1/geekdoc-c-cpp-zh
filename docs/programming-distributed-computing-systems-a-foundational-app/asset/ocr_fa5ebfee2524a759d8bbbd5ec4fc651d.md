# Token-passing continuations

```
a1 <- m1() @ a2 <- m2(token);
≡ token t1 = a1 <- m1(); token t2 = a2 <- m2(t1);
```

```
a1 <- m1() @ a2 <- m2();
≡ token t1 = a1 <- m1(); token t2 = a2 <- m2() ; waitfor(t1);
```

# First-class continuations

```
a <- m1() @ currentContinuation;
≡ token t = a <- m1(); return t;
```

# Join blocks

```
join {a1 <- m1(); a2 <- m2(); ...; an <- mn();} @ a <- m(token);
≡ new JoinDirector([a1,...,an], [m1,...,mn], a.m) <- act();
```

Figure 9.15 SALSA linguistic abstractions and FS translations.

FS syntax for actor creation becomes syntactic sugar for MFS universal anonymous actor creation in the same location as the creator:

```
new B(v) ≡ new B(v) at (nn, here).
```

# 9.2.5.2 MFS Operational Semantics

We extend the actor configurations’ actor map \(\alpha\) from section 9.2.3 (figure 9.9), to include a name and a location for each actor as follows:

\(\alpha = \mathcal{D} \xrightarrow{f} S@(\mathcal{U}, \mathcal{L}),\)

where \(\alpha(a) = e@(n, s)\), if and only if \(e\) is actor \(a\)’s current state and \(n\) and \(s\) represent the actor \(a\)’s universal actor name and current site or location.

As a consequence of modifying the language expressions, we also need to modify the reducible expressions and reduction contexts from figure 9.10 as shown in figure 9.17.

Finally, we specify the operational semantics of MFS as shown in figure 9.18. There are five rules, all of which apply to an actor \(a\) named \(n\) at location \(s\), which as previously we call *in focus*. The first rule subsumes \(\xrightarrow{f}\) concurrent (but not distributed or mobile) computation from FS (denoted by \(\kappa_1 \xrightarrow{f} \kappa_2\)), and applies to internal
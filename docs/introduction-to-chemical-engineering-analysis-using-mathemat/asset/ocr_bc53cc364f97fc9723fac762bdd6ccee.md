```
Together[%]
```

```
{
    Caf q / (q + k V/4),
    Caf q^2 / (q + k V/4)^2,
    Caf q^3 / (q + k V/4)^3,
    Caf q^4 / (q + k V/4)^4
}
{
    4 Caf q / (4 q + k Vo),
    16 Caf q^2 / (4 q + k Vo)^2,
    64 Caf q^3 / (4 q + k Vo)^3,
    256 Caf q^4 / (4 q + k Vo)^4
}
```

This is a simple and, yet, very powerful use of Mathematica's set-delay utility : =. The right-hand side is the whole recursive equation with an equal sign, but by placing this after the set-delay, : =, it becomes a pattern that will not be evaluated until n is specified. When n is specified, then it begins with the seed and evaluates the function until it gets to the value of n. When we set n = 4, we get the concentration expression for the exit of the fourth CSTR. If we place the function in a Table, and set n = 4 we obtain the exit concentrations for all four of the CSTRs. We follow the same procedure for cb[ n ] as shown below:

```
Clear[cb, Caf, K, V, q]

V =;

cb[1] = Caf k V / (q + k V);

cb[n_]:=cb[n] = (k Caf[n-1] + cb[n - 1])

s = 4;

cb[s]
```

```
Together[%]
```

```
4 Caf k q^3 Vo / (q + k V/4)^4 + Caf k q^2 Vo / (q + k V/4)^3 + Caf k q Vo / (q + k V/4)^2 + Caf k Vo / (q + k V/4)

Caf k Vo (256 q^3 + 96 k q^2 Vo + 16 k^2 q Vo^2 + k^3 Vo^3) / (4 q + k V)^4
```

Again, the solution for Cb at the exit of CSTR number 4 matches that previously derived. Note also that this solution for B was explicit in the parameters because we had already defined ca [ n ] !. If we had not done this, then what follows is what we would have seen:
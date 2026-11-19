```
Simplify [β,cs[l1][V[r]]] == nis - cs[l1[r]qsoln]
```

```
Simplify [β,c1l[l1][V[r]]] == ρql - c1l[l1[r]qsoln]
```

```
True
```

```
True
```

Another case is one in which the outlet flow rate is given by Torricelli's Law, i.e. qsoln = b Ao√(2gh[t]):

```
\frac{dV}{dt} = q_l + \frac{m_s}{\rho} - b A_o \sqrt{2gh[t]}
```

```
\frac{dh[t]}{dt} = \frac{q_l}{A} + \frac{m_s}{\rho A} - \frac{b A_o}{A} \sqrt{2gh[t]}
```

For this case, because Torricelli's Law is non-linear, we solve the equations using NDSolve and the results are given as interpolating functions:

```
Remove[a2, ρ, ql, A, ms, ρ, b, Ao, g, ho, tmax, Vo, V, r];
```

```
ql = 10;
A = 10;
mis = 5;
ρ = 1;
b = 1;
Ao = 0.1A; (* These are parameter values *)
g = 9.8;
ho = 10;
tmax = 100;
Vo = 100;
```

```
(* The differential equations to be solved *)
```

```
a2 = NDSolve[{
```
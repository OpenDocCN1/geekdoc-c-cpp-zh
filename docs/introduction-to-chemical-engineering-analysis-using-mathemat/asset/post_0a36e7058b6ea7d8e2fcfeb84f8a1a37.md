
```mathematica
Clear["Global`*"]
Caf = 1;
Vo = 100;
q = 10;
k1 = .1;
zmax = 10;
A = Vo/zmax;
vz = q/A;
pfr = NDSolve[
{vz Ca'[z] == -k1 Ca[z],
 vz Cb'[z] == +k1 Ca[z],
 Ca[0] == Caf, Cb[0] == 0},
 {Ca[z], Cb[z]},
 {z, 0, zmax}];
CA[z_] := Evaluate[Ca[z] /. pfr];
CB[z_] := Evaluate[Cb[z] /. pfr];
{CA[zmax], CB[zmax]} // Timing
```

```
{{0.000017, {{0.367879}, {0.632121}}}}
```

Here we see that the limiting values of Ca and Cb are 0.37 and 0.63, respectively, exit concentrations which are nearly identical to those obtained with the large number of CSTRs (> 100) and closely approached by even 10 CSTRs. The important point we learn from this is that even with two or three CSTRs in series, the math moves toward the PFR limit.

Let's return to the recursive programming part of this problem because it is a prototypical type problem that we can expect to encounter often in chemical engineering analysis and computations. We can now try functional programming to derive the solutions that we seek. We know the solution for Ca at the exit of the first CSTR and we have recursive relationship for the exit concentrations emerging from the next n-CSTRs. So we can put these two together into a functional program as follows:

```mathematica
Clear[ca, V, q, Caf, Vo, k]
```

$$ca[1] == \frac{q \text{ Caf}}{q + k V}$$

```mathematica
ca[n_] := ca[n] == \frac{q ca[n - 1]}{q + k V}
```

We can see how this works. We defined the seed for ca [ 1 ] first, then we created the function for any ca [ n ] as follows:

```mathematica
ca[n_] := ca[n] = \frac{q ca[n - 1]}{q + k V}
```

Taking n = 4 we find:

```mathematica
ca[4]
```

$$\frac{\text{Caf} q^4}{(q + k V)^4}$$

Recall that in this recursion relation the symbol V = \frac{V_0}{4}, therefore we can redo the computation to derive:

```mathematica
V = V0/4;
```

```mathematica
ca[4]
```

```mathematica
Together[%]
```

$$\frac{\text{Caf} q^4}{(q + \frac{k V_0}{4})^4}$$

$$\frac{256 \text{Caf} q^4}{(4 q + k V_0)^4}$$

Referring back to the earlier solution that we derived for n = 4, we see the two agree perfectly. The function for ca [ n ] may be used in the Table function to derive the first four solutions symbolically:

```mathematica
n = 4;
```

```mathematica
Table[ca[x], {x, 1, n}]
```

```mathematica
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

This is a simple and, yet, very powerful use of Mathematica's set-delay utility :=. The right-hand side is the whole recursive equation with an equal sign, but by placing this after the set-delay, :=, it becomes a pattern that will not be evaluated until n is specified. When n is specified, then it begins with the seed and evaluates the function until it gets to the value of n. When we set n = 4, we get the concentration expression for the exit of the fourth CSTR. If we place the function in a Table, and set n = 4 we obtain the exit concentrations for all four of the CSTRs. We follow the same procedure for cb[ n ] as shown below:

```mathematica
Clear[cb, Caf, k, V, q]

V = V0/4;

cb[1] = Caf k V / (q + k V);

cb[n_] := cb[n] = k V ca[n - 1] / (q + k V) + cb[n - 1]

s = 4;

cb[s]
```

```mathematica
Together[%]
```

```
4 Caf k q^3 Vo / (q + k V/4)^4 + Caf k q^2 Vo / (q + k V/4)^3 + Caf k q Vo / (q + k V/4)^2 + Caf k Vo / (q + k V/4)

Caf k Vo (256 q^3 + 96 k q^2 Vo + 16 k^2 q Vo^2 + k^3 Vo^3) / (4 q + k V)^4
```

Again, the solution for Cb at the exit of CSTR number 4 matches that previously derived. Note also that this solution for B was explicit in the parameters because we had already defined ca [ n ] !. If we had not done this, then what follows is what we would have seen:

```mathematica
Clear["Global`*"]
V = Vo/s;
cb[1] = Caf k V / (q + k V);
cb[n_] := cb[n] = k V ca[n - 1] / (q + k V) + cb[n - 1]
s = 4
cb[s]
Together[%]
```

$$
\frac{Caf k Vo}{4(q + k Vo/4)} + \frac{k Vo ca[1]}{4(q + k Vo/4)} + \frac{k Vo ca[2]}{4(q + k Vo/4)} + \frac{k Vo ca[3]}{4(q + k Vo/4)}
$$

$$
\frac{Caf k Vo + k Vo ca[1] + k Vo ca[2] + k Vo ca[3]}{4q + k Vo}
$$

To avoid any such problems, we simply place the two sets of functions together into one working cell as follows:

```mathematica
Clear["Global`*"]
V = Vo / s;
ca[1] = q Caf / (q + k V);
ca[n_] := ca[n] = q ca[n - 1] / (q + k V)
cb[1] = k Caf V / (q + k V);
cb[n_] := cb[n] = k V ca[n - 1] / (q + k V) + cb[n - 1]
```

Testing the result we obtain:

```mathematica
s = 4;
```

```mathematica
{Together[ca[s]], Together[cb[s]]}
```

```
{
 256 Caf q^4 / (4 q + k Vo)^4,
 Caf k Vo (256 q^3 + 96 k q^2 Vo + 16 k^2 q Vo^2 + k^3 Vo^3) / (4 q + k Vo)^4
}
```

We can apply values to the parameters and the values n. We use s to define the number of CSTRs rather than n per se in order to avoid a name clash that leads to an infinite loop. Before we try this, however, we shall set the $RecursionLimit to 1000. The default value of 256 is not sufficient for us to go out to numbers as large as n = 1000 CSTRs.

```mathematica
Clear["Global`*"]

$RecursionLimit = 2000;

V = Vo / s;

ca[1] = q Caf / (q + k V);

ca[n_] := ca[n] = q ca[n - 1] / (q + k V)

cb[1] = Caf k V / (q + k V);

cb[n_] := cb[n] = k V ca[n - 1] / (q + k V) + cb[n - 1]

Caf = 1;

k = 1;

q = 10;

Vo = 100;

s = 1000

{ca[s], cb[s]} // Timing
```

```
1000

{0.00866, {0.368063, 0.631937}}
```

We can see that this is huge speed up from the original code that we wrote in which first rewrote all the equations and then did the computations. The latter took 19.06 seconds of CPU time to reach 1000 CSTRs. This new program required only 2.91 seconds to do the same.

Solving this recursion problem can be done more traditionally using a procedural approach. The recursion in this case is within a "Do" loop, which is the classic structure in the procedural programming paradigm. The "Do" loop is placed within a Module function to keep all the variable names localized:

```mathematica
Clear["Global`*"]

ca1[n_] :=
Module[{m, ca},
    V = Vo/n;
    Do[ca[1] = q*Caf/(q + k*V);
    ca[m] = q*ca[m - 1]/(q + k*V), {m, 0, n}];
    ca[n]
]
```

```mathematica
ca1[4]
Together[%]
(Caf q^4)/(q + k Vo/4)^4
(256 Caf q^4)/(4 q + k Vo)^4
```

Within the Do loop, we have the same recursion that we had implemented by rules – we specify the seed as ca[ 1 ] and then the recursion relation as ca[ m ]. The set-delayed function argument of ca[ 1 ][ n_ ] supplies n, as the limit of the iterative sequence. The last statement just outside the Do loop, writes the value of ca[ n ] and then, it stops. We implement the same approach for species B:

```mathematica
Clear[ca1]
cb1[n_] :=
```

```mathematica
Module[{m, cb},
V = Vo/n;
Do[cb[1] = Caf*k*V/(q + k*V);
cb[m] = ca[m - 1]*k*V/(q + k*V) + cb[m - 1], {m, 0, n}];
cb[n]
]
```

```mathematica
cb1[4]
```

```mathematica
Together[%]
```

$$
\frac{Caf*k*Vo}{4(q + k Vo/4)} + \frac{k*V*ca[1]}{4(q + k Vo/4)} + \frac{k*V*ca[2]}{4(q + k Vo/4)} + \frac{k*V*ca[3]}{4(q + k Vo/4)}
$$

$$
\frac{Caf*k*Vo + k*V*ca[1] + k*V*ca[2] + k*V*ca[3]}{4 q + k Vo}
$$

To evaluate the expression fully, in terms of the parameters, we need the expression for ca[n ] to have been evaluated. We do the two in one cell to make this happens:

```mathematica
cach[n_] :=
Module[{m, ca, cb},
V = Vo/n;
Do[{ca[0] = Caf, ca[1] = q*Caf/(q + k*V), cb[0] = 0,
cb[1] = Caf*k*V/(q + k*V)};
{ca[m] = q*ca[m - 1]/(q + k*V),
cb[m] = ca[m - 1]*k*V/(q + k*V) + cb[m - 1]},
{m, 1, n}];
{{Together[ca[n]], Together[cb[n]]}}
]
```

```mathematica
cach[4]
```

$$
\left\{ \frac{256 Caf q^4}{(4 q + k Vo)^4}, \frac{Caf k Vo (256 q^3 + 96 k q^2 Vo + 16 k^2 q Vo^2 + k^3 Vo^3)}{(4 q + k Vo)^4} \right\}
$$

This works very nicely indeed. Applying numerical values to these solutions, we solve for the concentration and also obtain the timing for a comparison to the rule-based case:

```mathematica
Caf = 1;
k = .1;
q = 10;
n = 10;
Vo = 100;
cach[1000] // Timing
```

```
{0.011277, {0.368063, 0.631937}}
```

We see here that the solution is identical to the asymptotic solutions obtained earlier and the time to do n = 1000 is only 1.98 seconds of CPU, which is much faster than the first program and a little slower than the rule-based implementation. Once again the function cach that we have created is _listable_ so we can Map it down the vector of n values that we had used before in the rule-based computations and we can compare timings:

```mathematica
n = {1, 2, 3, 10, 20, 100, 1000};
cach /@ n // Timing
```

```
{0.012809, {{0.5, 0.5}, {0.444444, 0.555556}, {0.421875, 0.578125}, {0.385543, 0.614457}, {0.376889, 0.623111}, {0.369711, 0.630289}, {0.368063, 0.631937}}}
```

When we did this via brute force using all the equations and no recursion, we utilized 17.54 seconds of CPU time, the procedural program requires just 1.26 seconds.

```mathematica
n = {1, 2, 3, 5, 10, 20, 30, 50, 60, 90, 100, 150};
```

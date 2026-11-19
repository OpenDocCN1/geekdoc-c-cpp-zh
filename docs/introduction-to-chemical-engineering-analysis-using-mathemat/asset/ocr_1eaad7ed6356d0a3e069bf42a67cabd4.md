```
(* Set the LHS equal to the RHS, set f[x1] to fo, and x1 to zero,
then Solve. *)
```

```
Solve[-Log[f[x1]] + Log[f[x2]]== - C1(-x1 + x2),
f[x2]]/.{f[x1] -> fo, x1 -> 0}
```

```
{{{f[x2] -> ConditionalExpression[e^(-C1 x2] fo, -π < Im[-C1 x2 + Log[fo]] ≤ π]}}}
```

So f [ x 2 ] = fo e^-C1x2. We can test this solution by placing it back in the differential equation on the left-hand side to see if the derivative will equal the right-hand side. To do this verification, we define the function for f [x] and then take its derivative and test if the derivative of the solution is the same as the original right-hand side of the equation. We do this last operation by placing the derivative and the right-hand side of the equation astride of the double equal sign and all of this is placed within the Simplify command. If the two elements on either side of "==" are in fact the same, then Mathematica returns a "True" statement.

```
f[x_]:=e^-C1x fo (* Specifies the function *)
```

```
Simplify[∂x f[x] == - C1 f[x]]
```

```
(* Tests the validity of the solution *)
```

True

We have learned several important new concepts from this example.

+   - many differential equations are separable and require nothing more than the integration of the left-hand and right-hand sides
+   - we can use Integrate or the palette equivalent to carry out this operation on the separated form of the equation
+   - the solution we obtain can be made specific for the initial conditions by adding them at the end of the appropriate Solve statement
+   - solutions can typically be simplified
+   - the solution must be verified by testing its validity in the original differential equation.

The last point may not seem important, but it is, especially, when we derive analytical solutions that are far more complex. A slightly more complex form of a separable equation is one
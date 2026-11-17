The second term on the l.h.s. of (6.451a) is subject to another integration by parts (6.452a) and another application of the divergence theorem (III.5.163a-c):

```
\(\int_C \left\{ \nabla \left[ D \left( \nabla^2 \zeta \right) \right] . \nabla \left( \delta \zeta \right) \right\} dS = \int_C \nabla . \left\{ D \left[ \nabla \left( \nabla^2 \zeta \right) \right] \delta \zeta \right\} dS\)
\(- \int_C \nabla . \left[ \nabla \left[ D \left( \nabla^2 \zeta \right) \right] \right] d\zeta \, dS = \int_{\partial C} \partial_n \left[ D \left( \nabla^2 \zeta \right) \right] \delta \zeta \, ds \quad (6.452a, b)\)
\(- \int_C \nabla^2 \left[ D \left( \nabla^2 \zeta \right) \right] \delta \zeta \, dS,\)
```

leading in succession to (6.452a) and (6.452b). Substitution of (6.452b) in (6.451b) leads to:

```
\(\int_C \left\{ f - \nabla^2 \left[ D \left( \nabla^2 \zeta \right) \right] \right\} \delta \zeta + I . \nabla \left[ D(1-\sigma) \right] \} dS\)
\(= \int_{\partial C} \left\{ D \left( \nabla^2 \zeta \right) \partial_n (\delta \zeta) - \partial_n \left[ D \left( \nabla^2 \zeta \right) \right] \delta \zeta + D(1-\sigma) I_n \right\} ds = 0; \quad (6.453a, b)\)
```

the equality of the boundary (surface) in the r.h.s. (L.h.s.) of (6.453a) implies that both must vanish (6.453b). The vanishing of the surface integral on the r.h.s. of (6.453b) is valid for arbitrary \(\delta\zeta\) specifying (problem 256) the *balance equation* for the transverse deflection of a plate under weak linear bending (6.454b) \(\equiv\) (6.454c) by a transverse force \(f\) per unit area:

```
\(D(1-\sigma) = const: \quad f(x,y) = \nabla^2(D\nabla^2\zeta) = (\partial_{xx} + \partial_{yy})[D(\partial_{xx} + \partial_{yy})\zeta]. \quad (6.454a-c)\)
```

that holds for non-uniform bending stiffness (6.413c, d) provided that (6.454a) is satisfied involving the Poisson ratio \(\sigma\). If, in addition to (6.454a) \(\equiv\) (6.455a), the bending stiffness is also constant (6.431a) \(\equiv\) (6.455b) then (6.454b, c) simplifies to (6.431b-d) \(\equiv\) (6.455c):

```
\(\sigma, D = const: \quad f(x,y) = D(\partial_{xxxx}\zeta + \partial_{yyyy}\zeta + 2\partial_{xxyy}\zeta). \quad (6.455a-c)\)
```

The constancy of the Poisson ratio (6.455a) \(\equiv\) (6.456a) and (6.455b) \(\equiv\) (6.456b) or (6.456c):

```
\(\sigma, D = const: \quad D(1-\sigma) = \frac{Eh^3}{12(1-\sigma^2)} = const, \quad Eh^3 = const, \quad (6.456a-d)\)
```
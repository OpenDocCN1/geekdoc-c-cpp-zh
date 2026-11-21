LAX 60, OLE 57], consists of seeing problem [3.43] as the limit when \(\epsilon \to 0\) of the equations

```
\(\partial_t \rho_\epsilon + \partial_x f(\rho_\epsilon) = \epsilon \partial_{xx}^2 \rho_\epsilon.\)
```

The introduction of the "viscous" term \(\epsilon \partial_{xx}^2 \rho_\epsilon\) can be motivated either with analogy to the derivation, at least formally, of the Euler equations starting from the Navier-Stokes equations when the viscosity becomes small (this is the concept which motivates the name "approximation by vanishing viscosity"), or from considerations of the numerical order: as we saw in the linear case, the "good" numerical schemes inherently introduce such a diffusion term, with a parameter \(\epsilon\) dependent on the discretization parameters (see [3.25]). The approach for the analysis of [3.43] can thus be outlined as follows:

+   - Solve the parabolic nonlinear problem [3.51] with \(\epsilon > 0\). The equation remains nonlinear, we expect that the diffusion term will allow us to work with more regular solutions (but and, thus, if we think in terms of sequences of solutions, to work with better compactness properties), which will lead to the establishment of a fixed-point strategy⁴.
+   - Establish *uniform* estimates with respect to the parameter \(\epsilon > 0\).
+   - Deduce from these the compactness properties.
+   - Take the limit \(\epsilon \to 0\). At this stage, the difficulty lies in dealing with the nonlinear term \(f(\rho_\epsilon)\), which necessitates strong convergence properties of \(\rho_\epsilon\).
+   - Establish the entropic criterion and the uniqueness of entropic solutions.

These different points are based on extremely subtle analysis techniques which will not be explained in detail here; for more information, see [GOD 91, SER 96a]. However, we can explain from this point of view the origin of the entropic criterion. Indeed, the solutions \(\rho_\epsilon\) of [3.51] being regular, we have

```
\(\partial_t \eta(\rho_\epsilon) + \partial_x q(\rho_\epsilon) = \epsilon \eta'(\rho_\epsilon) \partial_{xx}^2 \rho_\epsilon\)
\(= \epsilon \partial_x (\eta'(\rho_\epsilon) \partial_x \rho_\epsilon) - \epsilon \eta''(\rho_\epsilon) |\partial_x \rho_\epsilon|^2.\)
```
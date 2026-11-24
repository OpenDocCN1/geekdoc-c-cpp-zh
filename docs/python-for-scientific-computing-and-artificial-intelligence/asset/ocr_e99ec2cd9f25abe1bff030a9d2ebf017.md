In order to solve these, and other PDEs, one may construct an FDM toolkit from Taylor series expansions in the following way. Now for the spatial variable \(x\):

\(U(t, x_i + \Delta x) = U(t, x_i) + \Delta x U_x(t, x_i) + \frac{\Delta x^2}{2!} U_{xx}(t, x_i) + \mathcal{O}(\Delta x^n),\)

where \(U_x = \frac{\partial U}{\partial x}\) and \(U_{xx} = \frac{\partial^2 U}{\partial x^2}\). Suppose that \(t = t_n\), taking the first two terms on the right and rearranging the equation gives

\(U_x(t_n, x_i) = \frac{U(t_n, x_{i+1}) - U(t_n, x_i)}{\Delta x},\)

where \(x_{i+1} = x_i + \Delta x\), and introducing the notation:

\(U_i^n = U(t_n, x_i),\)

leads to the first order forward finite difference approximation (FDA):

\(U_x \approx \frac{U_{i+1}^n - U_i^n}{\Delta x}.\)

The other FDAs in Table 13.1, may be derived in a similar fashion and can be used to create finite difference schemes to obtain approximate solutions to many PDEs.

**Example 13.3.1.** The heat diffusion along an insulated metal bar of length, \(L\) say, can be modeled with the PDE

\(U_t - \alpha U_{xx} = 0, \quad (13.9)\)

where \(\alpha\) is thermal diffusivity, given by

\(\alpha = \frac{k}{\rho c_p},\)

where \(k\) is thermal conductivity, \(\rho\) is density and \(c_p\) is specific heat capacity. Given that \(L=1\), \(\alpha=0.1\). \(U(t,0)=0\), \(U(t,L)=0\), and the initial temperature in the rod is \(U(0,x) = \sin(\frac{\pi x}{L})\), use suitable FDAs and Python to plot solution curves for \(0 \le t \le 1\). From Table 13.1, using a forward difference in time FDA and a symmetric difference in space FDA, equation (13.9) becomes

\(\frac{U_i^{n+1} - U_i^n}{\Delta t} - \alpha \left( \frac{U_{i+1}^n - 2U_i^n + U_{i-1}^n}{\Delta x^2} \right) = 0,\)

and rearranging:

\(U_i^{n+1} = U_i^n + \frac{\alpha \Delta t}{\Delta x^2} (U_{i+1}^n - 2U_i^n + U_{i-1}^n). \quad (13.10)\)

A so-called, von Neumann stability analysis, shows that the scheme is stable as long as \(\Delta t \le \frac{\Delta x^2}{2\alpha}\).

**Solution.** Program.13c.py uses equation (13.10) to give Figure 13.3(b). The reader is encouraged to change the parameters \(\Delta x\) and \(\alpha\) and see how it affects stability. The program lists both the non-vectorized (using loops) and the vectorized commands.
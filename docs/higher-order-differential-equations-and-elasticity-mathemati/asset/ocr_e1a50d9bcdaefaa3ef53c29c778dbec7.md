with forcing by the external transverse force per unit are f (without forcing). The strains and stresses are considered next (subsection 6.9.2) to prove (6.657) including the non-linear terms coupling to (6.656). The extension of (6.656; 6.657) from isotropic to pseudo-isotropic orthotropic elastic plate is considered in the Example E10.15.

# 6.9.2 Linear and Non-Linear Terms in the Strain Tensor

The total displacement in the strong non-linear bending of a plate consists (6.659b) of a transverse displacement \(\zeta\) plus an in-plane displacement vector \(u\):

\(\alpha, \beta = x, y: \quad U - e_z(\xi(x, y) = u(x, y) = e_z u_x(x, y) + e_y u_y(x, y). \quad (6.659a, b)\)

The arc length in the undeflected plane (6.318b) \(\equiv\) (6.660a) is increased in a bent plate by the in-plane displacement vector \(du\) and transverse displacement (6.659a, b), leading to (6.660b):

\((ds)^2 = (dx)^2 + (dy)^2, \quad (dL)^2 = (dx + du_x)^2 + (dy + du_y)^2 + (d\zeta)^2. \quad (6.660a, b)\)

The difference of square arc lengths (6.660a, b) is a quadratic form (6.661) whose coefficients specify the Cartesian components of the exact strain tensor:

\(\frac{(dL)^2 - (ds)^2}{2} = S_{xx}(dx)^2 + S_{yy}(dy)^2 + 2S_{xy}dx dy. \quad (6.661)\)

From (6.660a, b) follows:

\((dL)^2 - (ds)^2 = [(1 + \partial_x u_x)dx + (\partial_y u_x)dy]^2 - (dx)^2 + [(\partial_x u_y)dx + (1 + \partial_y u_y)dy]^2 - (dx)^2 + [(\partial_x \zeta)dx + (\partial_y \zeta)dy]^2. \quad (6.662)\)

Thus, equating the coefficients of \((dx)^2\), \((dy)^2\), and \(dx dy\) in (6.662) and (6.661) leads respectively to (6.663a-c):

\(2S_{xx} = (\partial_x \zeta)^2 + 2\partial_x u_x + (\partial_x u_x)^2 + (\partial_x u_y)^2, \quad (6.663a)\)

\(2S_{yy} = (\partial_y \zeta)^2 + 2\partial_y u_y + (\partial_y u_x)^2 + (\partial_y u_y)^2, \quad (6.663b)\)

\(2S_{xy} = 2(\partial_x \zeta)(\partial_y \zeta) + (\partial_x u_y + \partial_y u_x) + [(\partial_x u_x)(\partial_x u_y) + (\partial_x u_y)(\partial_y u_y)]. \quad (6.663c)\)
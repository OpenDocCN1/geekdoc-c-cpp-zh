And for the mean curvature, the following result:

$H = (1 + f_{X_1}^2 + f_{X_2}^2)^{-3/2} \times \{(1 + f_{X_2}^2)f_{X_1 X_1} - 2 f_{X_1} f_{X_2} f_{X_1 X_2} + (1 + f_{X_1}^2)f_{X_2 X_2}\}$ (2.22-b)

It is worth recall that in the important case of a surface $S$ embedded in $R^3$ (useful in Surface's Statistical Physics), but with the general parametrization:

$X^1 = X^1(\xi_1, \xi_2); X^2 = X^2(\xi_1, \xi_2); X^3 = X^3(\xi_1, \xi_2);$

the expression for the area functional and the surface extrinsic functional can be given explicitly by (exercise for our diligent readers!)

$A(S) = \int_\Omega (\sqrt{EG - F^2}) (d)^2\xi$ (2.23-a) 
 $\mathcal{F}_{ext}(S) = \int_\Omega H^2 (d)^2\xi$ (2.23-b)

where the surface objects are given by:

$E = (\frac{\partial X^\mu}{\partial \xi_1}, (\frac{\partial X^\mu}{\partial \xi_1}); F = (\frac{\partial X^\mu}{\partial \xi_1}, (\frac{\partial X_\mu}{\partial \xi_2}); G = (\frac{\partial X^\mu}{\partial \xi_2}, (\frac{\partial X_\mu}{\partial \xi_2}); H = \frac{1}{(EG - F^2)} (ED'' - 2D'F + DG); D = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_1 \xi_1} & X^2_{\xi_1 \xi_1} & X^3_{\xi_1 \xi_1} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix} D' = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_1 \xi_2} & X^2_{\xi_1 \xi_2} & X^3_{\xi_1 \xi_2} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix} D'' = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_2 \xi_2} & X^2_{\xi_2 \xi_2} & X^3_{\xi_2 \xi_2} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix}$ (2.23-c)

Finally we remark that one could easily generalize all the above written results to the general case of the initial ambient space $R^D$ being new a general Riemann Manifold $(M, G_{\mu\nu}(X^i))$. In this case, the "induced" surface metric tensor $h_{ab}(X(\xi)) = \partial_a X^\mu(\xi) \partial_b X_\nu(\xi)$ will be replaced by the new "induced" tensor

$h_{ab}(X(\xi), [G_{\mu\nu}]) = \partial_a X^\mu(\xi) G_{\mu\nu}(X^\gamma(\xi)) \partial_b X^\nu(\xi)$

on the exposed formulae. The full classical and quantum theory of there surfaces $\sigma$-models can be found in [1].
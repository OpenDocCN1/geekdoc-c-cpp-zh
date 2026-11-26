![](bbox=[0.19, 0.188, 0.77, 0.285])

Figure 9.43. The Imageworks sheen specular term added to a red diffuse term. From left to right, the sheen roughness values are \(\alpha = 0.15, 0.25, 0.40, 0.65,\) and \(1.0\). (Figure courtesy of Alex Conty [442].)

velvet NDF is

```
\(D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi(1 + k_{\text{amp}}\alpha^2)} \left( 1 + \frac{k_{\text{amp}} \exp\left( \frac{(\mathbf{n} \cdot \mathbf{m})^2}{\alpha^2((\mathbf{n} \cdot \mathbf{m})^2 - 1)} \right)}{(1 - (\mathbf{n} \cdot \mathbf{m})^2)^2} \right), \quad (9.73)\)
```

where \(\alpha\) controls the width of the inverted Gaussian and \(k_{\text{amp}}\) controls its amplitude. The full cloth BRDF is

```
\(f(\mathbf{l}, \mathbf{v}) = (1 - F(\mathbf{h}, \mathbf{l})) \frac{\rho_{\text{ss}}}{\pi} + \frac{F(\mathbf{h}, \mathbf{l})D(\mathbf{h})}{4(\mathbf{n} \cdot \mathbf{l} + \mathbf{n} \cdot \mathbf{v} - (\mathbf{n} \cdot \mathbf{l})(\mathbf{n} \cdot \mathbf{v}))}. \quad (9.74)\)
```

A variation of this BRDF was used in the game *Uncharted 4* [825] for rough fabrics such as wool and cotton.

Imageworks [947] use a different inverted NDF for a sheen term that can be added to any BRDF:

```
\(D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})(2 + \frac{1}{\alpha})(1 - (\mathbf{n} \cdot \mathbf{m})^2)^{\frac{1}{2\alpha}}}{2\pi}. \quad (9.75)\)
```

Although there is no closed-form solution to the Smith masking-shadowing function for this NDF, Imageworks were able to approximate the numerical solution with an analytical function. Details on the masking-shadowing function and on energy conservation between the sheen term and the rest of the BRDF are discussed by Estevez and Kulla [422]. See Figure 9.43 for some examples rendered using the Imageworks sheen term.

Each of the cloth models we have seen so far are limited to specific types of fabric. The models discussed in the next section attempt to model cloth in a more general way.

# 9.10.3 Micro-Cylinder Cloth Models

The micro-cylinder models used for cloth are quite similar to those used for hair, so the discussion of hair models in Section 14.7.2 can provide additional context. The idea
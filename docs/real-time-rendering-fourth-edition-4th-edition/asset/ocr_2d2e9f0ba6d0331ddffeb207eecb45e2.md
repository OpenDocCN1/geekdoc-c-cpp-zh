When computing the reflectance equation, the hemisphere is often parameterized using spherical coordinates \(\phi\) and \(\theta\). For this parameterization, the differential solid angle \(d\mathbf{l}\) is equal to \(\sin \theta_i d\theta_i d\phi_i\). Using this parameterization, a double-integral form of Equation 9.4 can be derived, which uses spherical coordinates (recall that \((\mathbf{n} \cdot \mathbf{l}) = \cos \theta\)):

```
\(L_o(\theta_o, \phi_o) = \int_{\phi_i=0}^{2\pi} \int_{\theta_i=0}^{\pi/2} f(\theta_i, \phi_i, \theta_o, \phi_o) L(\theta_i, \phi_i) \cos \theta_i \sin \theta_i d\theta_i d\phi_i. \quad (9.5)\)
```

The angles \(\theta_i\), \(\phi_i\), \(\theta_o\), and \(\phi_o\) are shown in Figure 9.17.

In some cases it is convenient to use a slightly different parameterization, with the cosines of the elevation angles \(\mu_i = \cos \theta_i\) and \(\mu_o = \cos \theta_o\) as variables rather than the angles \(\theta_i\) and \(\theta_o\) themselves. For this parameterization, the differential solid angle \(d\mathbf{l}\) is equal to \(d\mu_i d\phi_i\). Using the \((\mu, \phi)\) parameterization yields the following integral form:

```
\(L_o(\mu_o, \phi_o) = \int_{\phi_i=0}^{2\pi} \int_{\mu_i=0}^{1} f(\mu_i, \phi_i, \mu_o, \phi_o) L(\mu_i, \phi_i) d\mu_i d\phi_i. \quad (9.6)\)
```

The BRDF is defined only in cases where both the light and view directions are above the surface. The case where the light direction is under the surface can be avoided by either multiplying the BRDF by zero or not evaluating the BRDF for such directions in the first place. But what about view directions under the surface, in other words where the dot product \(\mathbf{n} \cdot \mathbf{v}\) is negative? Theoretically this case should never occur. The surface would be facing away from the camera and would thus be invisible. However, interpolated vertex normals and normal mapping, both common in real-time applications, can create such situations in practice. Evaluation of the BRDF for view directions under the surface can be avoided by clamping \(\mathbf{n} \cdot \mathbf{v}\) to 0 or using its absolute value, but both approaches can result in artifacts. The Frostbite engine uses the absolute value of \(\mathbf{n} \cdot \mathbf{v}\) plus a small number (0.00001) to avoid divides by zero [960]. Another possible approach is a “soft clamp,” which gradually goes to zero as the angle between \(\mathbf{n}\) and \(\mathbf{v}\) increases past \(90^\circ\).

The laws of physics impose two constraints on any BRDF. The first constraint is *Helmholtz reciprocity*, which means that the input and output angles can be switched and the function value will be the same:

```
\(f(l, \mathbf{v}) = f(\mathbf{v}, l). \quad (9.7)\)
```

In practice, BRDFs used in rendering often violate Helmholtz reciprocity without noticeable artifacts, except for offline rendering algorithms that specifically require reciprocity, such as bidirectional path tracing. However, it is a useful tool to use when determining if a BRDF is physically plausible.

The second constraint is conservation of energy—the outgoing energy cannot be greater than the incoming energy (not counting glowing surfaces that emit light, which are handled as a special case). Offline rendering algorithms such as path tracing require
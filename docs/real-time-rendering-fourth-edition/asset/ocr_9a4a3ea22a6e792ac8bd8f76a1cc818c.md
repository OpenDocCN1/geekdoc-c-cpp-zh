![](bbox=[0.15, 0.1, 0.8, 0.3])

Figure 14.4. Transmittance as a function of depth, with \(\sigma_t = (0.5, 1.0, 2.0)\). As expected, a lower extinction coefficient for the red component leads to more red color being transmitted.

# 14.1.2 Transmittance

The transmittance \(T_r\) represents the ratio of light that is able to get through a medium over a certain distance according to

```
\(T_r(\mathbf{x}_o, \mathbf{x}_t) = e^{-\tau}, \text{ where } \tau = \int_{\mathbf{x}=\mathbf{x}_o}^{\mathbf{x}_t} \sigma_t(\mathbf{x}) \|\mathrm{d}\mathbf{x}\|.\) (14.13)
```

This relationship is also known as the Beer-Lambert Law. The optical depth \(\tau\) is unitless and represents the amount of light attenuation. The higher the extinction or distance traversed, the larger the optical depth will be and, in turn, the less light will travel through the medium. An optical depth \(\tau = 1\) will remove approximately 60% of the light. For instance, if \(\sigma_t = (0.5, 1.2)\) in RGB, then the light coming through depth \(d = 1\) meter will be \(T_r = e^{-\tau d} \approx (0.61, 0.37, 0.14)\). This behavior is presented in Figure 14.4. Transmittance needs to be applied on (i) the radiance \(L_o(\mathbf{p}, \mathbf{v})\) from opaque surfaces, (ii) the radiance \(L_{scat}(\mathbf{x}, \mathbf{v})\) from participating media, and (iii) each path from a scattering event to the light source. Visually, (i) will result in some fog-like occlusion of surfaces, (ii) will result in occlusion of scattered light, giving another visual cue about the media thickness (see Figure 14.6), and (iii) will result in volumetric self-shadowing by the participating media (see Figure 14.5). Since \(\sigma_t = \sigma_a + \sigma_s\), it is expected that the transmittance is influenced by both the absorption and out-scattering components.

# 14.1.3 Scattering Events

Integrating in-scattering from punctual light sources in a scene for a given position \(\mathbf{x}\) and from direction \(\mathbf{v}\) can be done as follows:

```
\(L_{scat}(\mathbf{x}, \mathbf{v}) = \sigma \int_{i=1}^n p(\mathbf{v}, \mathbf{L}_i) T_r(\mathbf{x}, \mathbf{Light}_i) c_{light}(\|\mathbf{x} - \mathbf{Light}_i\|),\) (14.4)
```
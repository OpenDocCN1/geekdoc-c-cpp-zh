![](bbox=[0.35, 0.18, 0.68, 0.38])

Figure 14.36. Refracted and transmitted radiance as a function of incident angle \(\theta_i\) and transmission angle \(\theta_t\).

of glass. For other transparent media, the index of refraction plays an important role. Snell's law, which describes how light changes direction when a mesh's surface is encountered, is described in Section 9.5.

Due to conservation of energy, any light not reflected is transmitted, so the proportion of transmitted flux to incoming flux is \(1 - f\), where \(f\) is the amount of reflected light. The proportion of transmitted-to-incident radiance, however, is different. Due to differences in projected area and solid angle between the incident and transmitted rays, the radiance relationship is

```
\(L_t = (1 - F(\theta_i)) \frac{\sin^2 \theta_i}{\sin^2 \theta_t} L_i.\) (14.26)
```

This behavior is illustrated in Figure 14.36. Snell's law combined with Equation 14.26 yields a different form for transmitted radiance:

```
\(L_t = (1 - F(\theta_i)) \frac{n_2^2}{n_1^2} L_i.\) (14.27)
```

Bec [123] presents an efficient method to compute the refraction vector. For readability (because \(n\) is traditionally used for the index of refraction in Snell's equation), we define \(\mathbf{N}\) as the surface normal and \(\mathbf{l}\) as the direction to the light:

```
\(\mathbf{t} = (w - k)\mathbf{N} - n\mathbf{l},\) (14.28)
```

where \(n = n_1/n_2\) is the relative index of refraction, and

```
\(w = n(1 \cdot \mathbf{N}),\)
\(k = \sqrt{1 + (w - n)(w + n)}.\) (14.29)
```
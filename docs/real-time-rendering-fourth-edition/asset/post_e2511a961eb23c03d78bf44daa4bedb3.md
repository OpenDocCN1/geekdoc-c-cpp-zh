
![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_619_0.png)

Figure 14.7. Illustration of a phase function (in red) and its influence on scattered light (in green) as a function of \(\theta\).

Describing the probability and distribution of scattering directions at a macro level is achieved using a phase function when evaluating in-scattering, as shown in Equation 14.4. This is illustrated in Figure 14.7. The phase function in red is expressed using the parameter \(\theta\) as the angle between the light’s forward travel path in blue and toward direction \(\mathbf{v}\) in green. Notice the two main lobes in this phase function example: a small backward-scattering lobe in the opposite direction of the light path, and a large forward-scattering lobe. Camera B is in the direction of the large forward-scattering lobe, so it will receive much more scattered radiance as compared to camera A. To be energy-conserving and -preserving, i.e., no energy gain or loss, the integration of a phase function over the unit sphere must be 1.

A phase function will change the in-scattering at a point according to the directional radiance information reaching to that point. The simplest function is isotropic: Light will be scattered uniformly in all directions. This perfect but unrealistic behavior is presented as

```
\(p(\theta) = \frac{1}{4\pi},\) (14.6)
```

where \(\theta\) is the angle between the incoming light and out-scattering directions, and \(4\pi\) is the area of the unit sphere.

Physically based phase functions depend on the relative size \(s_p\) of a particle according to

```
\(s_p = \frac{2\pi r}{\lambda},\) (14.7)
```

where \(r\) is the particle radius and \(\lambda\) is the considered wavelength [743]:

- When \(s_p \ll 1\), there is Rayleigh scattering (e.g., air).
- When \(s_p \approx 1\), there is Mie scattering.
- When \(s_p \gg 1\), there is geometric scattering.

## Rayleigh Scattering

Lord Rayleigh (1842–1919) derived terms for the scattering of light from molecules in the air. These expressions are used, among other applications, to describe light scattering in the earth’s atmosphere. This phase function has two lobes, as shown

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_620_0.png)

Figure 14.8. Polar plot of the Rayleigh phase as a function of \(\theta\). The light is coming horizontally from the left, and the relative intensity is shown for angle \(\theta\), measured counterclockwise from the \(x\)-axis. The chance of forward and backward scattering is the same.

in Figure 14.8. referred to as *backward and forward scattering*, relative to the light direction. This function is evaluated at \(\theta\): the angle between the incoming light and out-scattering directions. The function is

\(p(\theta) = \frac{3}{16\pi} \cdot (1 + \cos^2 \theta)\). (14.8)

Rayleigh scattering is highly wavelength-dependent. When viewed as a function of the light wavelength \(\lambda\), the scattering coefficient \(\sigma_s\) for Rayleigh scattering is proportional to the inverse fourth power of the wavelength:

\(\sigma_s(\lambda) \propto \frac{1}{\lambda^4}\). (14.9)

This relationship means that short-wavelength blue or violet light is scattered much more than long-wavelength red light. The spectral distribution from Equation 14.9 can be converted to RGB using spectral color-matching functions (Section 8.1.3): \(\sigma_s = (0.490 \cdot 1.017 \cdot 2.339)\). This value is normalized to a luminance of 1, and should be scaled according to the desired scattering intensity. The visual effects resulting from blue light being scattered more in the atmosphere are explained in Section 14.4.1.

## Mie Scattering

Mie scattering [76] is a model that can be used when the size of particles is about the same as the light’s wavelength. This type of scattering is not wavelength-dependent. The MiePlot software is useful for simulating this phenomenon [996]. The Mie phase

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_621_0.png)

Figure 14.9. Phase plot of the Henyey-Greenstein (in blue) and Schlick approximation (in red) phase function of \(\theta\). The light is coming horizontally from the left. Parameter \(g\) increases from 0 to 0.3 and 0.6, resulting in a strong lobe to the right, meaning that light will be scattered more along its forward path, from the left to the right.

function for a specific particle size is typically a complex distribution with strong and sharp directional lobes, i.e., representing a high probability to scatter photons in specific directions relative to the photon travel direction. Computing such phase functions for volume shading is computationally expensive, but fortunately it is rarely needed. Media typically has a continuous distribution of particle sizes. Averaging the Mie phase functions for all these different sizes results in a smooth average phase function for the overall medium. For this reason, relatively smooth phase functions can be used to represent Mie scattering.

One phase function commonly used for this purpose is the Henyey-Greenstein (HG) phase function, which was originally proposed to simulate light scattering in interstellar dust [721]. This function cannot capture the complexity of every real-world scattering behavior, but it can be a good match to represent one of the phase function lobes [1967], i.e., toward the main scatter direction. It can be used to represent any smoke, fog, or dust-like participating media. Such media can exhibit strong backward or forward scattering, resulting in large visual lobes around light sources. Examples include the fog in log and the strong silver-lining effect at the edges of clouds in the sun’s direction.

The HG phase function can represent more complex behavior than Rayleigh scattering and is evaluated using

```
\(p_{HG}(\theta, g) = \frac{1-g^2}{4\pi(1+g^2-2g\cos\theta)^{1.5}}\). (14.10)
```

It can result in varied shapes, as shown in Figure 14.9. The \(g\) parameter can be used to represent backward (\(g < 0\)), isotropic (\(g = 0\)), or forward (\(g > 0\)) scattering, with \(g\) in \([-1, 1]\). Examples of scattering results using the HG phase function are shown in Figure 14.10.

A faster way to obtain similar results to the Henyey-Greenstein phase function is to use an approximation proposed by Blasi et al. [157], which is usually named for the

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_622_0.png)

Figure 14.10. Participating-media Stanford bunny showing HG phase function influence, with g ranging from isotropic to strong forward scattering. From left to right: g = 0.0, 0.5, 0.9, 0.99, and 0.999. The bottom row uses a ten-times denser participating media. (Model courtesy of the Stanford Computer Graphics Laboratory.)

third author as the Schlick phase function:

```
$$p(\theta, k) = \frac{1-k^2}{4\pi(1+k \cos \theta)^2}, \text{ where } k \approx 1.55g - 0.55g^3.$$ (14.11)
```

It does not include any complex power function but instead only a square, which is much faster to evaluate. In order to map this function onto the original HG phase function, the k parameter needs to be computed from g. This has to be done only once for participating media having a constant g value. In practical terms, the Schlick phase function is an excellent energy-conserving approximation, as shown in Figure 14.9.

It is also possible to blend multiple HG or Schlick phase functions in order to represent a more complex range of general phase functions [743]. This allows us to represent a phase function having strong forward- and backward-scattering lobes at the same time, similar to how clouds behave, as described and illustrated in Section 14.4.2.

## Geometric Scattering

Geometric scattering happens with particles significantly larger than the light's wavelength. In this case, light can refract and reflect within each particle. This behavior can require a complex scattering phase function to simulate it on a macro level. Light polarization can also affect this type of scattering. For instance, a real-life example is the visual rainbow effect. It is caused by internal reflection of light inside water particles in the air, dispersing the sun's light into a visible spectrum over a small visual angle (~ 3 degrees) of the resulting backward scattering. Such complex phase functions can be simulated using the MiePlot software [996]. An example of such a phase function is described in Section 14.4.2.

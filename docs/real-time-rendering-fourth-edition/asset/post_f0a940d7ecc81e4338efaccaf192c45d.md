
## Further Reading and Resources

Image-based rendering, light fields, computational photography, and many other topics are discussed in Szeliski's Computer Vision: Algorithms and Applications [1729]. See our website realtimerendering.com for a link to the free electronic version of this worthwhile volume. A wide range of acceleration techniques taking advantage of limitations in our visual perception system is discussed by Weier et al. [1864] in their state-of-the-art report. Dietrich et al. [352] provide an overview of image-based techniques in the sidebars of their report on massive model rendering.

We have touched upon only a few of the ways images, particles, and other non-polygonal methods are used to create natural phenomena. See the referenced articles for more implementation details. A few texts discuss a wide range of techniques. The survey of crowd rendering techniques by Beaccari et al. [122] discusses many variations on impostors, level of detail methods, and much else. Gjel and Svendsen's presentation [539] gives image-based sampling and filtering techniques for a wide range of effects, including bloom, lens flares, water effects, reflections, fog, fire, and smoke.

## Chapter 14
Volumetric and Translucency Rendering

> "Those you wish should look farthest away you must make proportionately blur; thus, if one is to be five times as distant, make it five times blur."
> —Leonardo Da Vinci

Participating media is the term used to describe volumes filled with particles. As we can tell by the name, they are media that participate in light transport, in other words they affect light that passes through them via scattering or absorption. When rendering virtual worlds, we usually focus on the solid surfaces, simple yet complex. These surfaces appear opaque because they are defined by light bouncing at a single dense participating media, e.g., a dielectric or metal typically modeled using a BRDF. Less dense well-known media are water, fog, steam, or even clouds of smoke. Dense media like water are opaque because they interact differently with light traveling through it and bouncing off its particles, an event typically referred to as light scattering. The density of particles can be homogeneous (uniform), as in the case of air or water. Or it could be heterogeneous (nonuniform, varying with location in space), as in the case of clouds or steam. Some dense materials often rendered as solid surfaces exhibit high levels of light scattering, such as skin or candle wax. As shown in Section 9.1, diffuse surface shading models are the result of light scattering on a microscopic level. Everything is shading.

### 14.1 Light Scattering Theory

In this section, we will describe the simulation and rendering of light in participating media. This is a quantitative treatment of the physical phenomena, scattering and absorption, which were discussed in Sections 9.11 and 9.12. The radiative transfer equation is described by numerous authors [479, 743, 818, 1413] in the context of path tracing with multiple scattering. Here we will focus on single scattering and build a good intuition about how it works. Single scattering considers only one bounce of light.

| Symbol | Description | Unit |
| :--- | :--- | :--- |
| \(\sigma_a\) | Absorption coefficient | \(m^{-1}\) |
| \(\sigma_s\) | Scattering coefficient | \(m^{-1}\) |
| \(\sigma_t\) | Extinction coefficient | \(m^{-1}\) |
| \(\rho\) | Albedo | unitless |
| \(p\) | Phase function | \(sr^{-1}\) |

Table 14.1. Notation used for scattering and participating media. Each of these parameters can depend on the wavelength (i.e., RGB) to achieve colored light absorption or scattering. The units of the phase function are inverse steradians (Section 8.1.1).

on the particles that constitute the participating media. Multiple scattering tracks many bounces per light path and so is much more complex [243, 479]. Results with and without multiple scattering can be seen in Figure 14.51 on page 646. Symbols and units used to represent the participating media properties in scattering equations are presented in Table 14.1. Note that many of the quantities in this chapter, such as \(\sigma_a\), \(\sigma_s\), \(\sigma_t\), \(\rho\), \(v\), and \(T_r\) are wavelength-dependent, which in practice means that they are RGB quantities.

### 14.1.1 Participating Media Material

There are four types of events that can affect the amount of radiance propagating along a ray through a medium. These are illustrated in Figure 14.1 and summarized as:

- **Absorption** (function of \(\sigma_a\))—Photons are absorbed by the medium’s matter and transformed into heat or other forms of energy.
- **Out-scattering** (function of \(\sigma_s\))—Photons are scattered away by bouncing off particles in the medium matter. This will happen according to the phase function \(p\) describing the distribution of light bounce directions.
- **Emission**—Light can be emitted when media reaches a high heat, e.g., a fire’s black-body radiation. For more details about emission, please refer to the course notes by Fong et al. [479].
- **In-scattering** (function of \(\sigma_s\))—Photons from any direction can scatter into the current light path after bouncing off particles and contribute to the final radiance. The amount of light in-scattered from a given direction also depends on the phase function \(p\) for that light direction.

To sum up, adding photons to a path is a function of in-scattering \(\sigma_s\) and emission. Removing photons is a function of extinction \(\sigma_t = \sigma_a + \sigma_s\), representing both absorption and out-scattering. As explained by the radiative transfer equation, the

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_614_0.png)

set of coefficients represents the derivative of radiance at position x and toward direction v relative to L(x, v). That is why these coefficients' values are all in the range [0, +\infty). See the notes by Fong et al. [479] for details. The scattering and absorption coefficients determine the medium's albedo \(\rho\), defined as

```
\(\rho = \frac{\sigma_a}{\sigma_t + \sigma_a} = \frac{\sigma_s}{\sigma_t}, \quad (14.1)\)
```

which represents the importance of scattering relative to absorption in a medium for each visible spectrum range considered, i.e., the overall reflectiveness of the medium. The value of \(\rho\) is within the range [0, 1]. A value close to 0 indicates that most of the light is absorbed, resulting in a murky medium, such as dark exhaust smoke. A value close to 1 indicates that most of the light is scattered instead of being absorbed, resulting in a bright medium, such as air, clouds, or the earth's atmosphere.

As discussed in Section 9.1.2, the appearance of a medium depends on its scattering and absorption properties. Coefficients values for real-world participating media have been measured and published [1258]. For instance, milk has high scattering values, producing a cloudy and opaque appearance. Milk also appears white thanks to a high albedo \(\rho > 0.999\). On the other hand, red wine features almost no scattering but instead high absorption, giving it a translucent and colored appearance. See the rendered liquids in Figure 14.2, and compare to the photographed liquids in Figure 9.8 on page 301.

Each of these properties and events are wavelength-dependent. This dependence means that in a given medium, different light frequencies may be absorbed or scattered with differing probabilities. In theory, to account for this we should use spectral values in rendering. For the sake of efficiency, in real-time rendering (and with a few exceptions [660] in offline rendering as well) we use RGB values instead. Where possible, the RGB values of quantities such as \(\sigma_t\) and \(\sigma_s\) should be precomputed from spectral data using color-matching functions (Section 8.1.3).

In earlier chapters, due to the absence of participating media, we could assume that the radiance entering the camera was the same as the radiance leaving the closest surface. More precisely, we assumed (on page 310) that \(L(c, -v) = L_0(p, v)\), where c is the camera position, p is the intersection point of the closest surface with the view ray, and v is the unit view vector pointing from p to c.

Once participating media are introduced, this assumption no longer holds and we need to account for the change in radiance along the view ray. As an example, we will

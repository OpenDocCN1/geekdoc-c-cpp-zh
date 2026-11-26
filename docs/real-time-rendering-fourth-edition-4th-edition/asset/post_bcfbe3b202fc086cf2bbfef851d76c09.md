
correlated Smith masking-shadowing function. The first model, by Gotanda [574], is the result of numerically integrating the general microfacet equation (Equation 9.26), using as the micro-BRDF the specular coupled diffuse term in Equation 9.64. An analytic function was then fitted to the numerically integrated data. Gotanda's BRDF does not account for interreflections between facets, and the fitted function is relatively complex.

Using the same NDF, masking-shadowing function, and micro-BRDF as Gotanda, Hammons [657] simulates the BRDF numerically, including interreflections. He shows that interreflections are important for this microfacet configuration, representing as much as half of the total reflectance for rougher surfaces. However, the second bounce contains almost all of the missing energy, so Hammons uses data from a two-bounce simulation. Also, likely because the addition of interreflections smoothed out the data, Hammons was able to fit a fairly simple function to the simulation results:

```
$f_{diff}(\mathbf{l}, \mathbf{v}) = \chi^+(\mathbf{n} \cdot \mathbf{l})\chi^+(\mathbf{n} \cdot \mathbf{v}) \frac{\rho_{ss}}{\pi} \left( (1 - \alpha_g) f_{smooth} + \alpha_g f_{rough} + \rho_{ss} f_{multi} \right), \quad (9.68)$
```

```
where

$$f_{smooth} = \frac{21}{20}(1 - F_0) \left( 1 - (1 - \mathbf{n} \cdot \mathbf{l})^5 \right) \left( 1 - (1 - \mathbf{n} \cdot \mathbf{v})^5 \right),$$$$f_{rough} = k_{facing}(0.9 - 0.4 k_{facing}) \left( \frac{0.5 + \mathbf{n} \cdot \mathbf{h}}{\mathbf{n} \cdot \mathbf{h}} \right),$$$$k_{facing} = 0.5 + 0.5 (\mathbf{l} \cdot \mathbf{v}),$$$$f_{multi} = 0.3641 \alpha_g, \quad (9.69)$$
```

and $\alpha_g$ is the GGX specular roughness. For clarity, the terms here have been factored slightly differently than in Hammons's presentation. Note that $f_{smooth}$ is the coupled diffuse BRDF from Equation 9.64 without the $\rho_{ss}/\pi$ factor, since this is multiplied in Equation 9.68. Hammons discusses “hybrid” BRDFs that substitute other smooth-surface diffuse BRDFs for $f_{smooth}$, to increase performance or improve compatibility with assets authored under older models.

Overall, Hammons's diffuse BRDF is inexpensive and is based on sound theoretical principles, although he did not show comparisons with measured data. One caveat is that the assumption that surface irregularities are larger than scattering distances is fundamental to the derivation of the BRDF, which may limit the types of materials it can accurately model. See Figure 9.40.

The simple Lambertian term shown in Equation 9.61 is still implemented by many real-time rendering applications. Besides the Lambertian term's low computational cost, it is easier to use with indirect and baked lighting than other diffuse models, and the visual differences between it and more sophisticated models are often subtle [251, 861]. Nevertheless, the continuing quest for photorealism is driving an increase in the use of more accurate models.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_376_0.png)

Figure 9.42. A material using the cloth system built for the game Uncharted 4. The upper left sphere has a standard BRDF with a GGX microfacet specular and Lambertian diffuse. The upper middle sphere uses the cloth BRDF. Each of the other spheres adds a different type of per-pixel variation, going from left to right and top to bottom: fabric weave details, fabric aging, imperfection details, and small wrinkles. (UNCHARTED 4 A Thief's End ©/™ 2016 SIE. Created & developed by Naughty Dog LLC.)

## 9.10 BRDF Models for Cloth

Cloth tends to have microgeometry that is different from other types of materials. Depending on the fabric type, it may have highly repetitive woven microstructures, cylinders (threads) protruding vertically from the surface, or both. As a result, cloth surfaces have characteristic appearances that typically require specialized shading models, such as anisotropic specular highlights, asperity scattering [919] (bright edge effects caused by light scattering through protruding, translucent fibers), and even color shifts with view direction (caused by threads of different colors running through the fabric).

Aside from the BRDF, most fabrics have high-frequency spatial variation that is also key to creating a convincing cloth appearance [825]. See Figure 9.42.

Cloth BRDF models fall into three main categories: empirical models created from observation, models based on microfacet theory, and micro-cylinder models. We will go over some notable examples from each category.

### 9.10.1 Empirical Cloth Models

In the game *Uncharted 2* [631], cloth surfaces use the following diffuse BRDF term:

\( f_{\text{diff}}(\mathbf{l}, \mathbf{v}) = \frac{\rho_{ss}}{\pi} \left( k_{\text{lim}} \left( (\mathbf{v} \cdot \mathbf{n})^+ \right)^{\alpha_{\text{rim}}} + k_{\text{inner}} \left( 1 - (\mathbf{v} \cdot \mathbf{n})^+ \right)^{\alpha_{\text{inner}}} + k_{\text{diff}} \right), \quad (9.70) \)

where \( k_{\text{lim}} \), \( k_{\text{inner}} \), and \( k_{\text{diff}} \) are user-controlled scaling factors for a rim lighting term, a term to brighten forward-facing (inner) surfaces, and a Lambertian term, respectively. Also, \( \alpha_{\text{rim}} \) and \( \alpha_{\text{inner}} \) control the falloff of the rim and inner terms. This behavior is non-physical, since there are several view-dependent effects but none that depend on the light direction.

In contrast, the cloth in *Uncharted 4* [825] uses either a microfacet or micro-cylinder model, depending on cloth type (as detailed in the following two sections) for the specular term and a “wrap lighting” empirical subsurface scattering approximation for the diffuse term:

\( f_{\text{diff}}(\mathbf{l}, \mathbf{v})(\mathbf{n} \cdot \mathbf{l})^+ \Rightarrow \frac{\rho_{ss}}{\pi} \left( \mathbf{e}_{\text{scatter}} + (\mathbf{n} \cdot \mathbf{l})^+ \right)^{\mp} \frac{(\mathbf{n} \cdot \mathbf{l} + w)^{\mp}}{1 + w}. \quad (9.71) \)

Here we use the \( (x)^{\mp} \) notation introduced in Section 1.2, which indicates a clamp between 0 and 1. The odd notation \( f_{\text{diff}}(\mathbf{l}, \mathbf{v})(\mathbf{n} \cdot \mathbf{l})^+ \Rightarrow \dots \) indicates that this model affects the lighting as well as the BRDF. The term on the right side of the arrow replaces the term on the left side. The user-specified parameter \( \mathbf{e}_{\text{scatter}} \) is a scattering color, and the value \( w \), with range [0, 1], controls the wrap lighting width.

For modeling cloth, Disney use their diffuse BRDF term [214] (Section 9.9.4) with a sheen term added to model asperity scattering:

\( f_{\text{sheen}}(\mathbf{l}, \mathbf{v}) = k_{\text{sheen}} \mathbf{c}_{\text{sheen}} (1 - (\mathbf{h} \cdot \mathbf{l})^+)^5, \quad (9.72) \)

where \( k_{\text{sheen}} \) is a user parameter that modulates the strength of the sheen term. The sheen color \( \mathbf{c}_{\text{sheen}} \) is a blend (controlled by another user parameter) between white and the luminance-normalized value of \( \rho_{ss} \). In other words, \( \rho_{ss} \) is divided by its luminance to isolate its hue and saturation.

### 9.10.2 Microfacet Cloth Models

Ashikhmin et al. [78] proposed using an inverted Gaussian NDF to model velvet. This NDF was slightly modified in subsequent work [81], which also proposed a variant form of the microfacet BRDF for modeling materials in general, with no masking-shadowing term and a modified denominator.

The cloth BRDF used in the game *The Order: 1886* [1266] combines the modified microfacet BRDF and a generalized form of the velvet NDF from Ashikhmin and Premože’s later report [81] with the diffuse term from Equation 9.63. The generalized velvet NDF is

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

### 9.10.3 Micro-Cylinder Cloth Models

The micro-cylinder models used for cloth are quite similar to those used for hair, so the discussion of hair models in Section 14.7.2 can provide additional context. The idea

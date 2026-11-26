
The Blinn-Phong NDF was derived by Blinn [159] as a modification of the (non-physically based) Phong shading model [1414]:

$$D(\mathbf{m}) = \chi^+(\mathbf{n} \cdot \mathbf{m}) \frac{\alpha_p + 2}{2\pi} (\mathbf{n} \cdot \mathbf{m})^{\alpha_p}.$$ (9.40)

The power \(\alpha_p\) is the roughness parameter of the Phong NDF. High values represent smooth surfaces and low values represent rough ones. The values of \(\alpha_p\) can go arbitrarily high for extremely smooth surfaces—a perfect mirror would require \(\alpha_p = \infty\). A maximally random surface (uniform NDF) can be achieved by setting \(\alpha_p\) to 0. The \(\alpha_p\) parameter is not convenient to manipulate directly since its visual impact is highly nonuniform. Small numerical changes have large visual effects for small \(\alpha_p\) values, but large values can be changed significantly without much visual impact. For this reason, \(\alpha_p\) is typically derived from a user-manipulated parameter via a nonlinear mapping. For example, \(\alpha_p = m^s\), where \(s\) is a parameter value between 0 and 1 and \(m\) is an upper bound for \(\alpha_p\) in a given application. This mapping was used by several games, including *Call of Duty: Black Ops*, where \(m\) was set to a value of 8192 [988].

Such “interface mappings” are generally useful when the behavior of a BRDF parameter is not perceptually uniform. These mappings are used to interpret parameters set via sliders or painted in textures.

Equivalent values for the Beckmann and Blinn-Phong roughness parameters can be found using the relation \(\alpha_p \approx 2\alpha_b^{-2} - 2\) [1833]. When the parameters are matched in this way, the distributions are quite close, especially for relatively smooth surfaces, as can be seen in the upper left of Figure 9.36.

The Blinn-Phong NDF is not shape-invariant, and an analytic form does not exist for its \(\Lambda\) function. Walter et al. [1833] suggest using the Beckmann \(\Lambda\) function in conjunction with the \(\alpha_p = 2\alpha_b^{-2} - 2\) parameter equivalence.

In the same 1977 paper [159] in which Blinn adapted the Phong shading function into a microfacet NDF, he proposed two other NDFs. Of these three distributions, Blinn recommended one derived by Trowbridge and Reitz [1788]. This recommendation was not widely heeded, but 30 years later the Trowbridge-Reitz distribution was independently rediscovered by Walter et al. [1833], who named it the *GGX distribution*. This time, the seed took root. Within a few years, adoption of the GGX distribution started spreading across the film [214, 1133] and game [861, 960] industries, and today it is likely the most-often-used distribution in both. Blinn’s recommendation appears to have been 30 years ahead of its time. Although “Trowbridge-Reitz distribution” is technically the correct name, we use the GGX name in this book since it is firmly established.

The GGX distribution is

$$D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})\alpha_g^2}{\pi(1+(\mathbf{n} \cdot \mathbf{m})^2(\alpha_g^2-1))^2}.$$ (9.41)

The roughness control provided by the \(\alpha_p\) parameter is similar to that provided by the Beckmann \(\alpha_b\) parameter. In the Disney principled shading model, Burley [214] exposes the roughness control to users as \(\alpha_g = r^2\), where _r_ is the user-interface roughness parameter value between 0 and 1. Exposing _r_ as a slider value means that the effect changes in a more linear fashion. This mapping has been adopted by most applications that use the GGX distribution.

The GGX distribution is shape-invariant, and its \(\Lambda\) function is relatively simple:

$$\Lambda(a) = \frac{-1 + \sqrt{1 + \frac{1}{a^2}}}{2},$$ (9.42)

The fact that the variable _a_ appears in Equation 9.42 only as _a_<sup>2</sup> is convenient, since the square root in Equation 9.37 can be avoided.

Due to the popularity of the GGX distribution and the Smith masking-shadowing function, there has been a focused effort to optimize the combination of the two. Lagarde observes [506] that the height-correlated Smith _G_<sub>2</sub> for GGX (Equation 9.31) has terms that cancel out when combined with the denominator of the specular microfacet BRDF (Equation 9.34). The combined term can be simplified thusly:

$$\frac{G_2(\mathbf{l}, \mathbf{v})}{4|\mathbf{n} \cdot \mathbf{l}| |\mathbf{n} \cdot \mathbf{v}|} \Rightarrow \frac{0.5}{\mu_o \mathbf{v} \sqrt{\alpha^2 + \mu_i(\mu_i - \alpha^2 \mu_i)} + \mu_i \sqrt{\alpha^2 + \mu_o(\mu_o - \alpha^2 \mu_o)}}.$$ (9.43)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_364_0.png)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_364_1.png)

Figure 9.26. On the upper left, a comparison of Blinn-Phong (dashed blue) and Beckmann (green) distributions for values of \(\alpha_g\) ranging from 0.025 to 0.2 (using the parameter relation \(\alpha_g = 2\alpha^2 - 2\)). On the upper right, a comparison of GGX (red) and Beckmann (green) distributions. The values of \(\alpha_g\) are the same as in the left plot. The values of \(\alpha\) have been adjusted by eye to match highlight size. These same values have been used in the spheres rendered on the bottom image. The top row uses the Beckmann NDF and the bottom row uses GGX.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_365_0.png)

Figure 9.37. NDF fit to measured chrome from the MERL database. On the left, we have plots of the specular peak against \(\theta_h\) for chrome (black), GGX (red; \(\alpha_0 = 0.006\)), Beckmann (green; \(\alpha_0 = 0.013\)), and Blinn-Phong (blue dashes; \(n = 12000\)). Rendered highlights are shown on the right for chrome, GGX, and Beckmann. _[Figure courtesy of Brent Burley [214].]_

The equation uses the variable replacement \(\mu_i = (\mathbf{n} \cdot \mathbf{l})^+\) and \(\mu_o = (\mathbf{n} \cdot \mathbf{v})^+\) for brevity. Karis [861] proposes an approximated form of the Smith \(G_1\) function for GGX:

$$G_1(s) \approx \frac{2(\mathbf{n} \cdot \mathbf{s})}{(\mathbf{n} \cdot \mathbf{s})(2 - \alpha) + \alpha},$$ (9.44)

where \(\mathbf{s}\) can be replaced with either \(\mathbf{l}\) or \(\mathbf{v}\). Hammon [657] shows that this approximated form of \(G_1\) leads to an efficient approximation for the combined term composed of the height-correlated Smith \(G_2\) function and the specular microfacet BRDF denominator:

$$\frac{G_2(\mathbf{l}, \mathbf{v})}{4|\mathbf{n} \cdot \mathbf{l}||\mathbf{n} \cdot \mathbf{v}|} \approx \frac{0.5}{\text{lerp}(2|\mathbf{n} \cdot \mathbf{l}||\mathbf{n} \cdot \mathbf{v}|, |\mathbf{n} \cdot \mathbf{l}| + |\mathbf{n} \cdot \mathbf{v}|, \alpha)},$$ (9.45)

which uses the linear interpolation operator, \(\text{lerp}(x, y, s) = x(1 - s) + ys\). When comparing the GGX and Beckmann distributions in Figure 9.36, it is apparent that the two have fundamentally different shapes. GGX is narrower than Beckmann, as well as longer “tails” surrounding those peaks. In the rendered images at the bottom of the figure, we can see that GGX’s longer tails create the appearance of a haze or glow around the core of the highlight.

Many real-world materials show similar hazy highlights, with tails that are typically longer even than those of the GGX distribution [214]. See Figure 9.37. This realization has been a strong contributor to the growing popularity of the GGX distribution, as well as the continuing search for new distributions that would fit measured materials even more accurately.

Burley [214] proposed the _generalized Trowbridge-Reitz_ (GTR) NDF with a goal of allowing for more control over the NDF’s shape, specifically the tails of the distribution:

$$D(\mathbf{m}) = \frac{\alpha(\gamma)^2}{\pi(1 + (\mathbf{n} \cdot \mathbf{m})^2(\gamma^2 - 1))^\gamma}.$$ (9.46)

The \(\gamma\) argument controls the tail shape. When \(\gamma = 2\), GTR is the same as GGX. As the value of \(\gamma\) decreases, tails of the distribution become longer, and as it increases, they become shorter. At high values of \(\gamma\), the GTR distribution resembles Beckmann. The \(k(\alpha, \gamma)\) term is the normalization factor, which we give in a separate equation, since it is more complicated than those of other NDFs:

$$k(\alpha, \gamma) = \begin{cases} \frac{(\gamma-1)(\alpha^2-1)}{(1-\alpha^2)^{1-1/\gamma}} & \text{where } \gamma \neq 1 \text{ and } \alpha \neq 1, \\ \frac{(\alpha^2-1)}{\ln(\alpha^2)} & \text{where } \gamma = 1 \text{ and } \alpha \neq 1, \\ \ln \alpha & \text{where } \alpha = 1. \end{cases}$$ (9.47)

The GTR distribution is not shape-invariant, which complicates finding its Smith \(G_2\) masking-shadowing function. It took three years after publication of the NDF for a solution for \(G_2\) to be published [355]. This \(G_2\) solution is quite complex, with a table of analytical solutions for certain values of \(\gamma\) (for intermediate values, interpolation must be used). Another issue with GTR is that the parameters \(\alpha\) and \(\gamma\) affect the perceived roughness and "glow" in a non-intuitive manner.

Student's \(t\)-distribution (STD) [1491] and *exponential power distribution* (EPD) [763] NDFs include shape control parameters. In contrast to GTR, these functions are shape-invariant with respect to their roughness parameters. At the time of writing, these are newly published, so it is not clear whether they will find use in applications.

Instead of increasing the complexity of the NDF, an alternative solution to better match measured materials is to use multiple specular lobes. This idea was suggested by Cook and Torrance [285, 286]. It was experimentally tested by Ngan [1271], who found that for many materials adding a second lobe did improve the fit significantly. Pixar's *PxrSurface* material [732] has a "roughspecular" lobe that is intended to be used (in conjunction with the main specular lobe) for this purpose. The additional lobe is a full specular microfacet BRDF with all the associated parameters and terms. Imageworks employs a more surgical approach [947], using a mix of two GGX NDFs that are exposed to the user as an extended NDF, rather than an entire separate specular BRDF term. In this case, the only additional parameters needed are a second roughness value and a blend amount.

## Anisotropic Normal Distribution Functions

While most materials have isotropic surface statistics, some have significant anisotropy in their microstructure that noticeably affects their appearance, e.g., Figure 9.26 on page 329. To accurately render such materials, we need BRDFs, especially NDFs that are anisotropic as well.

Unlike isotropic NDFs, anisotropic NDFs cannot be evaluated with just the angle \(\theta_h\). Additional orientation information is needed. In the general case, the microfacet normal \(\mathbf{m}\) needs to be transformed into the *local frame* or *tangent space* defined by the normal, tangent, and bitangent vectors, respectively, \(\mathbf{n}\), \(\mathbf{t}\), and \(\mathbf{b}\). See Figure 6.92 on page 410. In practice, this transformation is typically expressed as three separate dot products: \(\mathbf{m} \cdot \mathbf{n}\), \(\mathbf{m} \cdot \mathbf{t}\), and \(\mathbf{m} \cdot \mathbf{b}\).

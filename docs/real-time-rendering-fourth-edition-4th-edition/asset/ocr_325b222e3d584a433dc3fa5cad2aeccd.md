The Blinn-Phong NDF was derived by Blinn [159] as a modification of the (non-physically based) Phong shading model [1414]:

\(D(\mathbf{m}) = \chi^+(\mathbf{n} \cdot \mathbf{m}) \frac{\alpha_p + 2}{2\pi} (\mathbf{n} \cdot \mathbf{m})^{\alpha_p}.\) (9.40)

The power \(\alpha_p\) is the roughness parameter of the Phong NDF. High values represent smooth surfaces and low values represent rough ones. The values of \(\alpha_p\) can go arbitrarily high for extremely smooth surfaces—a perfect mirror would require \(\alpha_p = \infty\). A maximally random surface (uniform NDF) can be achieved by setting \(\alpha_p\) to 0. The \(\alpha_p\) parameter is not convenient to manipulate directly since its visual impact is highly nonuniform. Small numerical changes have large visual effects for small \(\alpha_p\) values, but large values can be changed significantly without much visual impact. For this reason, \(\alpha_p\) is typically derived from a user-manipulated parameter via a nonlinear mapping. For example, \(\alpha_p = m^s\), where \(s\) is a parameter value between 0 and 1 and \(m\) is an upper bound for \(\alpha_p\) in a given application. This mapping was used by several games, including *Call of Duty: Black Ops*, where \(m\) was set to a value of 8192 [998].

Such “interface mappings” are generally useful when the behavior of a BRDF parameter is not perceptually uniform. These mappings are used to interpret parameters set via sliders or painted in textures.

Equivalent values for the Beckmann and Blinn-Phong roughness parameters can be found using the relation \(\alpha_p = 2\alpha_b^{-2} - 2\) [1833]. When the parameters are matched in this way, the two distributions are quite close, especially for relatively smooth surfaces, as can be seen in the upper left of Figure 9.36.

The Blinn-Phong NDF is not shape-invariant, and an analytic form does not exist for its \(\Lambda\) function. Walter et al. [1833] suggest using the Beckmann \(\Lambda\) function in conjunction with the \(\alpha_p = 2\alpha_b^{-2} - 2\) parameter equivalence.

In the same 1977 paper [159] in which Blinn adapted the Phong shading function into a microfacet NDF, he proposed two other NDFs. Of these three distributions, Blinn recommended one derived by Trowbridge and Reitz [1788]. This recommendation was not widely heeded, but 30 years later the Trowbridge-Reitz distribution was independently rediscovered by Walter et al. [1833], who named it the GGX distribution. This time, the seed took root. Within a few years, adoption of the GGX distribution started spreading across the film [214, 1133] and game [861, 960] industries, and today it likely is the most often-used distribution in both. Blinn’s recommendation appears to have been 30 years ahead of its time. Although “Trowbridge-Reitz distribution” is technically the correct name, we use the GGX name in this book since it is firmly established.

The GGX distribution is

\(D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})\alpha_g^2}{\pi (1 + (\mathbf{n} \cdot \mathbf{m})^2 (\alpha_g^2 - 1))^2}.\) (9.41)

The roughness control provided by the \(\alpha_g\) parameter is similar to that provided by the Beckmann \(\alpha_b\) parameter. In the Disney principled shading model, Burley [214] exposes


Heitz 还描述了一种结合方向和高度相关性的 Smith $G_2$ 形式：

$$G_2(l, v, m) = \frac{\chi^+(m \cdot v)\chi^+(m \cdot l)}{1 + \max(\Lambda(v), \Lambda(l)) + \lambda(v, l) \min(\Lambda(v), \Lambda(l))}, \quad (9.32)$$

where the function $\lambda(v)$ could be an empirical function such as the ones in Equations 9.29 and 9.30, or one derived specifically for a given NDF [707].

Out of these alternatives, Heitz [708] recommends the height-correlated form of the Smith function (Equation 9.31) since it has a similar cost to the uncorrelated form and better accuracy. This form is the most widely used in practice [861, 947, 960], though some practitioners use the separable form (Equation 9.27) [214, 1937].

The general microfacet BRDF (Equation 9.26) is not used directly for rendering. It is used to derive a closed-form solution (exact or approximate) given a specific choice of micro-BRDF $f_\mu$. The first example of this type of derivation will be shown in the next section.

## 9.8 表面反射的 BRDF 模型

With few exceptions, the specular BRDF terms used in physically based rendering are derived from microfacet theory. In the case of specular surface reflection, each microfacet is a perfectly smooth Fresnel mirror. Recall that such mirrors reflect each incoming ray of light in a single reflected direction. This means that the micro-BRDF $f_\mu(l, v, m)$ for each facet is equal to zero unless $v$ is parallel to the reflection of $l$. For given $l$ and $v$ vectors, this configuration is equivalent to the case where the microfacet normal $m$ is aligned with a vector pointing exactly halfway between $l$ and $v$. This vector is the *half vector* $\mathbf{h}$. See Figure 9.33. It is computed by adding $v$ and $l$ and normalizing the result:

$$\mathbf{h} = \frac{l + v}{\|l + v\|}. \quad (9.33)$$

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_359_0.png)

Figure 9.33. The half vector $\mathbf{h}$ forms equal angles (shown in red) with the light and view vectors.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_360_0.png)

Figure 9.34. Surface composed of microfacets. Only the red microfacets, which have their surface normal aligned with the half vector h, participate in the reflection of light from the incoming light vector l to the view vector v.

When deriving a specular microfacet model from Equation 9.26, the fact that the Fresnel mirror micro-BRDF $f_r(l_i, v; m)$ is equal to zero for all $m \neq h$ is convenient, since it collapses the integral into an evaluation of the integrated function at $m = h$. Doing so yields the specular BRDF term

$$f_{spec}(l, v) = \frac{F(h, l)G_2(l, v, h)D(h)}{4|n \cdot l||n \cdot v|}. \quad (9.34)$$

Details on the derivation can be found in publications by Walter et al. [1833], Heitz [708], and Hammon [657]. Hammon also shows a method to optimize the BRDF implementation by calculating n · h and l · h without calculating the vector h itself.

We use the notation $f_{spec}$ for the BRDF term in Equation 9.34 to denote that it models only surface (specular) reflection. In a full BRDF, it will likely be paired with an additional term that models subsurface (diffuse) shading. To provide some intuition on Equation 9.34, consider that only those microfacets that happen to have normals aligned with the half vector h (i.e. the microfacets that reflect light from light from l into v. See Figure 9.34. Thus, the amount of reflected light depends on the concentration of microfacets with normals equal to h. This value is given by D(h), the fraction of those microfacets that are visible from both the light and view directions, which is equal to $G_2(l, v; h)$, and the portion of light reflected by each of those microfacets, which is specified by $F(h, l)$. In the evaluation of the Fresnel function, the vector h substitutes for the surface normal, e.g., when evaluating the Schlick approximation in Equation 9.16 on page 320.

The use of the half vector in the masking-shadowing function allows for a minor simplification. Since the angles involved can never be greater than 90°, the $\chi^+$ terms in Equations 9.24, 9.31, and 9.32 can be removed.

### 9.8.1 法线分布函数

The normal distribution function has a significant effect on the appearance of the rendered surface. The shape of the NDF, as plotted on the sphere of microfacet normals, determines the width and shape of the cone of reflected rays (the specular

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_361_0.png)

Figure 9.35. The images on the left are rendered with the non-physical Phong reflection model. This model’s specular lobe is rotationally symmetric around the reflection vector. Such BRDFs were originally designed to model glossy surfaces such as plastic and metal. The images on the right were rendered using a physically based microfacet BRDF. The top left and center show a planar surface at a glancing angle. The top left shows an incorrect round highlight, while the center displays the characteristic highlight elongation on the microfacet BRDF. This center view matches reality, as shown in the photograph at top right. The bottom row shows a sphere rendered with the same models. Note that the highlight shape in the lower two rendered images, since in this case the surface curvature is the dominating factor for the highlight shape. _(Photographs courtesy of Elan Ruskin.)_

lobe), which in turn determines the size and shape of specular highlights. The NDF affects the overall perception of surface roughness, as well as more subtle visual aspects such as whether highlights have a distinct edge or are surrounded by haze.

However, the specular lobe is not a simple copy of the NDF shape. It, and thus the highlight shape, is distorted to a greater or lesser degree depending on surface curvature and view angle. This distortion is especially strong for flat surfaces viewed at glancing angles, as shown in Figure 9.35. Ngan et al. [1271] present an analysis of the reason behind this distortion.

### 各向同性法线分布函数

Most NDFs used in rendering are isotropic—rotationally symmetrical about the macroscopic surface normal **n**. In this case, the NDF is a function of just one variable, the angle \(\theta_h\) between **n** and the microfacet normal **m**. Ideally, the NDF can be written as expressions of \(\cos \theta_h\) that can be computed efficiently as the dot product of **n** and **m**.

The Beckmann NDF [124] was the normal distribution used in the first microfacet models developed by the optics community. It is still widely used in that community today. It is also the NDF chosen for the Cook-Torrance BRDF [285, 286]. The normalized Beckmann distribution has the following form:

$$D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\pi \alpha_x^2 (\mathbf{n} \cdot \mathbf{m})^4} \exp \left( \frac{(\mathbf{n} \cdot \mathbf{m})^2 - 1}{\alpha_x^2 (\mathbf{n} \cdot \mathbf{m})^2} \right). \tag{9.35}$$

The term \(\chi^+(\mathbf{n} \cdot \mathbf{m})\) ensures that the value of the NDF is 0 for all microfacet normals that point under the macroscale. This property tells us that this NDF, like all the other NDFs we will discuss in this section, describes a heightfield microfacet. The \(\alpha_s\) parameter controls the surface roughness. It is proportional to the root mean square (RMS) slope of the microgeometry surface, so \(\alpha_s = 0\) represents a perfectly smooth surface.

To derive the Smith \(G_2\) function for the Beckmann NDF, we need the corresponding \(\Lambda\) function, to plug into Equation 9.24 (if using the separable form of \(G_2\)): 9.31 (for the height correlated form), or 9.32 (for the direction and height correlated form).

The Beckmann NDF is *shape-invariant*, which simplifies the derivation of \(\Lambda\). As defined by Heitz [708], an isotropic NDF is shape-invariant if the effect of its roughness parameter is equivalent to scaling (stretching) the microfacet NDFs. Shape-invariant NDFs can be written in the following form:

\(D(\mathbf{m}) = \frac{\chi^+(\mathbf{n} \cdot \mathbf{m})}{\alpha^2(\mathbf{n} \cdot \mathbf{m})^4} g\left(\frac{\sqrt{1 - (\mathbf{n} \cdot \mathbf{m})^2}}{\alpha(\mathbf{n} \cdot \mathbf{m})}\right),\) (9.36)

where \(g\) represents an arbitrary univariate function. For an arbitrary isotropic NDF, the \(\Lambda\) function depends on two variables. The first is the roughness \(\alpha\), and the second is the incidence angle of the vector (\(\mathbf{v}\) or \(\mathbf{l}\)) for which \(\Lambda\) is computed. However, for a shape-invariant NDF, the \(\Lambda\) function depends only on the variable \(a\):

\(a = \frac{\mathbf{n} \cdot \mathbf{s}}{\alpha\sqrt{1 - (\mathbf{n} \cdot \mathbf{s})^2}},\) (9.37)

where \(\mathbf{s}\) is a vector representing either \(\mathbf{v}\) or \(\mathbf{l}\). The fact that \(\Lambda\) depends on only one variable in this case is convenient for implementation. Univariate functions can be more easily fitted with approximating curves, and can be tabulated in one-dimensional arrays.

The \(\Lambda\) function for the Beckmann NDF is

\(\Lambda(a) = \frac{\text{erf}(a) - 1}{2} + \frac{1}{2a\sqrt{\pi}} \exp(-a^2).\) (9.38)

Equation 9.38 is expensive to evaluate since it includes erf, the error function. For this reason, an approximation [1833] is typically used instead:

\(\Lambda(a) \approx \begin{cases} \frac{1 - 1.259a + 0.396a^2}{3.555a + 2.181a^2}, & \text{where } a < 1.6, \\ 0, & \text{where } a \ge 1.6. \end{cases}\) (9.39)

The next NDF we will discuss is the Blinn-Phong NDF. It was widely used in computer graphics in the past, though in recent times it has been largely superseded by other distributions. The Blinn-Phong NDF is still used in cases where computation is at a premium (e.g., on mobile hardware) because it is less expensive to compute than the other NDFs discussed in this section.


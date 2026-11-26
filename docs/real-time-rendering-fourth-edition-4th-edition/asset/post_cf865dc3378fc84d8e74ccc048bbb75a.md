
such materials. If the diffuse and specular terms are coupled, which is the case for some of the models in this section, then surface roughness may affect diffuse shading indirectly.

As mentioned in Section 9.3, real-time rendering applications often model local subsurface scattering with a Lambertian term. In this case the BRDF diffuse term is \(\rho_{as}\) over \(\pi\):

\(f_{diff}(\mathbf{l}, \mathbf{v}) = \frac{\rho_{as}}{\pi}.\) (9.61)

The Lambertian model does not account for the fact that light reflected at the surface is not available for subsurface scattering. To improve this model, there should be an energy trade-off between the surface (specular) and subsurface (diffuse) reflectance terms. The Fresnel effect implies that this surface-subsurface energy trade-off changes with incident light angle \(\theta_i\). With increasingly glancing incidence angles, the diffuse reflectance decreases as the specular reflectance increases. A basic way to account for this balance is to multiply the diffuse term by one minus the Fresnel part of the specular term [1626]. If the specular term is that of a flat mirror, the resulting diffuse term is

\(f_{diff}(\mathbf{l}, \mathbf{v}) = (1 - F(\mathbf{n}, \mathbf{l})) \frac{\rho_{as}}{\pi}.\) (9.62)

If the specular term is a microfacet BRDF term, then the resulting diffuse term is

\(f_{diff}(\mathbf{l}, \mathbf{v}) = (1 - F(\mathbf{h}, \mathbf{l})) \frac{\rho_{as}}{\pi}.\) (9.63)

Equations 9.62 and 9.63 result in a uniform distribution of outgoing light, because the BRDF value does not depend on the outgoing direction \(\mathbf{v}\). This behavior makes some sense, since light will typically undergo multiple scattering events before it is re-emitted, so its outgoing direction will be randomized. However, there are two reasons to suspect that the outgoing light is not distributed perfectly uniformly. First, since the diffuse BRDF term in Equation 9.62 varies by incoming direction, Helmholtz reciprocity implies that it must change by outgoing direction as well. Second, the light must undergo refraction on the way out, which will impose some directional preference on the outgoing light.

Shirley et al. proposed a coupled diffuse term for flat surfaces that addresses the Fresnel effect and the surface-subsurface reflectance trade-off, while supporting both energy conservation and Helmholtz reciprocity [1627]. The derivation assumes that the Schlick approximation [1568] (Equation 9.16) is used for Fresnel reflectance:

\(f_{diff}(\mathbf{l}, \mathbf{v}) = \frac{21}{20\pi}(1 - F_0)\rho_{as} \left(1 - \left(1 - (\mathbf{n} \cdot \mathbf{l})^+\right)^5\right) \left(1 - \left(1 - (\mathbf{n} \cdot \mathbf{v})^+\right)^5\right).\) (9.64)

Equation 9.64 applies only to surfaces where the specular reflectance is that of a perfect Fresnel mirror. A generalized version that can be used to compute a reciprocal, energy-conserving diffuse term to couple with any specular term was proposed by Ashikhmin and Shirley [77] and further refined by Kelemen and Szirmay-Kalos [878]:

\(f_{diff}(l, v) = \frac{(1 - R_{spec}(l))(1 - R_{spec}(v))}{\pi (1 - \overline{R_{spec}})}.\) (9.65)

Here, $R_{spec}$ is the directional albedo (Section 9.3) of the specular term, and $\overline{R_{spec}}$ is its cosine-weighted average over the hemisphere. The value $\overline{R_{spec}}$ can be precomputed using Equation 9.8 or 9.9 and stored in a lookup table. The average $\overline{R_{spec}}$ is computed the same way as a similar average we encountered earlier: $\overline{R_{F1}}$ (Equation 9.57).

The form in Equation 9.65 has some clear similarities to Equation 9.56, which is not surprising, since the Imageworks multiple-bounce specular term is derived from the Kelemen-Szirmay-Kalos coupled diffuse term. However, there is one important difference. Here, instead of $R_{F1}$ we use $R_{spec}$, the directional albedo of the full specular BRDF term including Fresnel, and with the multiple-bounce specular term $f_{ms}$ as well, if one is used. This difference increases the dimensionality of the lookup table for $R_{spec}$ since it depends not only on the roughness $\alpha$ and elevation angle $\theta$, but on the Fresnel reflectance as well.

In Imageworks' implementation of the Kelemen-Szirmay-Kalos coupled diffuse term, they use a three-dimensional lookup table, with the index of refraction as the third axis [947]. They found that the inclusion of the multiple-bounce term in the integral made $R_{spec}$ smoother than $R_{F1}$, so a $16 \times 16 \times 16$ table was sufficient. Figure 9.41 shows the result.

If the BRDF uses the Schlick Fresnel approximation and does not include a multiple-bounce specular term, then the value of $F_0$ can be factored out of the integral. Doing so allows us to use a two-dimensional table for $R_{spec}$, storing two quantities in each entry, instead of a three-dimensional table, as discussed by Karis [861]. Alternatively, Lazarov [999] presents an analytic function that is fitted to $R_{spec}$, similarly factoring $F_0$ out of the integral to simplify the fitted function.

Both Karis and Lazarov use the specular directional albedo $R_{spec}$ for a different purpose, related to image-based lighting. More details on that technique can be found in Section 10.5.2. If both techniques are implemented in the same application, then the same table lookups can be used for both, increasing efficiency.

These models were developed by considering the implications of energy conservation between the surface (specular) and subsurface (diffuse) terms. Other models have been developed from physical principles. Many of these models rely on the work of Subrahmanyan Chandrasekhar (1910–1995), who developed a BRDF model for a semi-infinite, isotropically scattering volume. As demonstrated by Kulla and Conty [947], if the mean free path is sufficiently short, this BRDF model is a perfect match for a scattering volume of arbitrary shape. The Chandrasekhar BRDF can be found in his book [253], though a more accessible form using familiar rendering notation can be found in Equations 30 and 31 of a paper by Dupuy et al. [397].

Since it does not include refraction, the Chandrasekhar BRDF can be used to model only index-matched surfaces. These are surfaces where the index of refraction is the same on both sides, as in Figure 9.11 on page 304. To model non-index-matched surfaces, the BRDF must be modified to account for refraction where the light enters and exits the surface. This modification is the focus of work by Hanrahan and Krueger [662] and Wolff [1898].

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_373_0.png)

Figure 9.41. The first and third rows show a specular term added to a Lambertian term. The second and fourth rows show the same specular term used with a Kelemen-Szirmay-Kalos coupled diffuse term. The top two rows have lower roughness values than the bottom two. Within each row, roughness increases from left to right. (Figure courtesy of Christopher Kulla [97].)

## 9.9.4 Rough-Surface Subsurface Models

As part of the Disney principled shading model, Burley [214] included a diffuse BRDF term designed to include roughness effects and match measured materials:

\(f_{diff}(\mathbf{l}, \mathbf{v}) = \chi^+(\mathbf{n} \cdot \mathbf{l})\chi^+(\mathbf{n} \cdot \mathbf{v}) \frac{\rho_{diff}}{\pi} ((1 - k_{ss})f_d + 1.25 k_{ss} f_{ss}),\) (9.66)

where
\( f_d = \left(1 + (F_{D90} - 1)(1 - \mathbf{n} \cdot \mathbf{l})^5\right) \left(1 + (F_{D90} - 1)(1 - \mathbf{n} \cdot \mathbf{v})^5\right) \),
\( F_{D90} = 0.5 + 2\sqrt{\alpha} (\mathbf{h} \cdot \mathbf{l})^2 \),
\( f_{ss} = \left( \frac{1}{(\mathbf{n} \cdot \mathbf{l})(\mathbf{n} \cdot \mathbf{v})} - 0.5 \right) F_{SS} + 0.5 \),
\( F_{SS} = \left(1 + (F_{SS90} - 1)(1 - \mathbf{n} \cdot \mathbf{l})^5\right) \left(1 + (F_{SS90} - 1)(1 - \mathbf{n} \cdot \mathbf{v})^5\right) \),
\( F_{SS90} = \sqrt{\alpha} (\mathbf{h} \cdot \mathbf{l})^2 \),

and \(\alpha\) is the specular roughness. In the case of anisotropy, an intermediate value between \(\alpha_x\) and \(\alpha_y\) is used. This equation is often referred to as the *Disney diffuse* model.

The subsurface term \(f_{ss}\) is inspired by the Hanrahan-Krueger BRDF [662] and intended as an inexpensive replacement for global subsurface scattering at distant objects. The diffuse model blends between \(f_{ss}\) and the \(f_d\) rough diffuse term based on the user-controlled parameter \(k_{ss}\).

The Disney diffuse model has been used for films [214], as well as games [960] (though without the subsurface term). The full Disney diffuse BRDF also includes a sheen term, which is intended primarily for modeling fabrics, but also helps compensate for the energy lost due to the lack of a multiple-bounce specular term. The Disney sheen term will be discussed in Section 9.10. Several years later, Burley presented [215] an updated model designed to integrate with global subsurface scattering rendering techniques.

Since the Disney diffuse model uses the same roughness as the specular BRDF term, it may have difficulties modeling certain materials. See Figure 9.40. However, it would be a trivial modification to use a separate diffuse roughness value.

Most other rough-surface diffuse BRDFs have been developed using microfacet theory, with various different choices for the NDF \(D\), micro-BRDF \(f_p\), and masking-shadowing function \(G_2\). The most well-known of these models was proposed by Oren and Nayar [1337]. The Oren-Nayar BRDF uses a Lambertian micro-BRDF, a spherical Gaussian NDF, and the Torrance-Sparrow “V-cavity” masking-shadowing function. The full form of the BRDF models one secondary bounce. Oren and Nayar also included a simplified “qualitative” model in their paper. Several improvements to the Oren-Nayar model have been proposed over the years, including optimizations [573], tweaks to make the “qualitative” model more closely resemble the full model without increasing its cost [504], and changing the micro-BRDF to a more accurate smooth-surface diffuse model [574, 1899].

The Oren-Nayar model assumes a microsurface with quite different normal distribution and masking-shadowing functions than those used in current specular models. Two diffuse microfacet models were derived using the isotropic GGX NDF and height-

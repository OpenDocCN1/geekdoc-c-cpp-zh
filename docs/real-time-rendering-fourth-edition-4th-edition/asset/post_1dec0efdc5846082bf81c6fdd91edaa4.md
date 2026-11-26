
computationally expensive than Schlick's. A simpler option is to modify Schlick's approximation to allow for raising the final term to powers other than 5 (as in Equation 9.18). This would change the "sharpness" of the transition to white at 90°, which could result in a closer match. Lagarde [959] summarizes the Fresnel equations and several approximations to them.

When using the Schlick approximation, $F_0$ is the only parameter that controls Fresnel reflectance. This is convenient since $F_0$ has a well-defined range of valid values in [0, 1], is easy to set with standard color-picking interfaces, and can be textured using texture formats designed for colors. In addition, reference values for $F_0$ are available for many real-world materials. The refractive index can also be used to compute $F_0$. It is typical to assume that $n_1 = 1$, a close approximation for the refractive index of air, and use $n$ instead of $n_2$ to represent the refractive index of the object. This simplification gives the following equation:

$$F_0 = \left( \frac{n-1}{n+1} \right)^2.$$ (9.17)

This equation works even with complex-valued refractive indices (such as those of metals) if the magnitude of the (complex) result is used. In cases where the refractive index varies significantly over the visible spectrum, computing an accurate RGB value for $F_0$ requires first computing $F_0$ at a dense sampling of wavelengths, and then converting the resulting spectral vector to RGB values using the methods described in Section 8.1.3.

In some applications [732, 947] a more general form of the Schlick approximation is used:

$$F(\mathbf{n}, \mathbf{l}) \approx F_0 + (F_{90} - F_0)(1 - (\mathbf{n} \cdot \mathbf{l})^+)^5.$$ (9.18)

This provides control over the color to which the Fresnel curve transitions at 90°, as well as the "sharpness" of the transition. The use of this more general form is typically motivated by a desire for increased artistic control, but it can also help match physical reality in some cases. As discussed above, modifying the power can lead to closer fits for certain materials. Also, setting $F_0$ to a color other than white can help match materials that are not described well by the Fresnel equations, such as surfaces covered in fine dust with grains the size of individual light wavelengths.

## 9.5.2 Typical Fresnel Reflectance Values

Substances are divided into three main groups with respect to their optical properties. There are dielectrics, which are insulators; metals, which are conductors; and semiconductors, which have properties somewhere in between dielectrics and metals.

### Fresnel Reflectance Values for Dielectrics

Most materials encountered in daily life are dielectrics—glass, skin, wood, hair, leather, plastic, stone, and concrete, to name a few. Water is also a dielectric. This last may be

| Dielectric | Linear | Texture | Color | Notes |
|---|---|---|---|---|
| Water | 0.02 | 39 | | |
| Living tissue | 0.02–0.04 | 39–56 | | Watery tissues are toward the lower bound, dry ones are higher |
| Skin | 0.028 | 47 | | |
| Eyes | 0.025 | 44 | | Dry cornea (tears have a similar value to water) |
| Hair | 0.046 | 61 | | |
| Teeth | 0.058 | 68 | | |
| Fabric | 0.04–0.056 | 56–67 | | Polyester highest, most others under 0.05 |
| Stone | 0.035–0.056 | 53–67 | | Values for the minerals most often found in stone |
| Plastics, glass | 0.04–0.05 | 56–63 | | Not including crystal glass |
| Crystal glass | 0.05–0.07 | 63–75 | | |
| Gems | 0.05–0.08 | 63–80 | | Not including diamonds and diamond simulants |
| Diamond-like | 0.13–0.2 | 101–124 | | Diamonds and diamond simulants (e.g., cubic zirconia, moissanite) |

Table 9.1. Values of F0 for external reflection from various dielectrics. Each value is given as a linear number, as a texture value (nonlinearly encoded 8-bit unsigned integer), and as a color swatch. If a range of values is given, then the color swatch is in the middle of the range. Recall that these are specular colors. For example, gems often have vivid colors, but those result from absorption inside the substance and are unrelated to their Fresnel reflectance.

surprising, since in daily life water is known to conduct electricity, but this conductivity is due to various impurities. Dielectrics have fairly low values for F0—usually 0.06 or lower. This low reflectance at normal incidence makes the Fresnel effect especially visible for dielectrics. The optical properties of dielectrics rarely vary much over the visible spectrum, resulting in colorless reflectance values. The F0 values for several common dielectrics are shown in Table 9.1. The values are scalar rather than RGB since the RGB channels do not differ significantly for these materials. For convenience, Table 9.1 includes linear values as well as 8-bit values encoded with the sRGB transfer function (the form that would typically be used in a texture-painting application).

The F0 values for other dielectrics can be inferred by looking at similar substances in the table. For unknown dielectrics, 0.04 is a reasonable default value, not too far off from most common materials.

| Metal | Linear | Texture | Color |
|---|---|---|---|
| Titanium | 0.542,0.497,0.449 | 194,187,179 | |
| Chromium | 0.549,0.556,0.554 | 196,197,196 | |
| Iron | 0.562,0.565,0.578 | 198,198,200 | |
| Nickel | 0.660,0.609,0.526 | 212,205,192 | |
| Platinum | 0.673,0.637,0.585 | 214,209,201 | |
| Copper | 0.955,0.638,0.538 | 250,209,194 | |
| Palladium | 0.733,0.697,0.652 | 222,217,211 | |
| Mercury | 0.781,0.780,0.778 | 229,228,228 | |
| Brass (C260) | 0.910,0.778,0.423 | 245,228,174 | |
| Zinc | 0.664,0.824,0.850 | 213,234,237 | |
| Gold | 1.000,0.782,0.344 | 255,229,158 | |
| Aluminum | 0.913,0.922,0.924 | 245,246,246 | |
| Silver | 0.972,0.960,0.915 | 252,250,245 | |

Table 9.2. Values of F0 for external reflection from various metals (and one alloy), sorted in order of increasing lightness. The actual red value for gold is slightly outside the sRGB gamut. The value shown is after clamping.

Once the light is transmitted into the dielectric, it may be further scattered or absorbed. Models for this process are discussed in more detail in Section 9.9. If the material is transparent, the light will continue until it hits an object surface “from the inside,” which is detailed in Section 9.5.3.

### Fresnel Reflectance Values for Metals

Metals have high values of F0—almost always 0.5 or above. Some metals have optical properties that vary over the visible spectrum, resulting in colored reflectance values. The F0 values for several metals are shown in Table 9.2.

Similarly to Table 9.1, Table 9.2 has linear values as well as 8-bit sRGB-encoded values for texturing. However, here we give RGB values since many metals have colored Fresnel reflectance. These RGB values are defined using the sRGB (and Rec. 709) primaries and white point. Gold has a somewhat unusual F0 value. It is the most strongly colored, with a red channel value slightly above 1 (it is just barely outside the sRGB/Rec. 709 gamut) and an especially low blue channel value (the only value in Table 9.2 significantly below 0.5). It is also one of the brightest metals, as can be seen by its position in the table, which is sorted in order of increasing lightness. Gold’s bright and strongly colored reflectance probably contributes to its unique cultural and economic significance throughout history.

Recall that metals immediately absorb any transmitted light, so they do not exhibit any subsurface scattering or transparency. All the visible color of a metal comes from F0.

| Substance | Linear | Texture | Color |
|---|---|---|---|
| Diamond | 0.171,0.172,0.176 | 115,115,116 | |
| Silicon | 0.345,0.369,0.426 | 159,164,174 | |
| Titanium | 0.542,0.497,0.449 | 194,187,179 | |

Table 9.3. The value of $F_0$ for a representative semiconductor (silicon in crystalline form) compared to a bright dielectric (diamond) and a dark metal (titanium).

### Fresnel Reflectance Values for Semiconductors

As one would expect, semiconductors have $F_0$ values in between the brightest dielectrics and the darkest metals, as shown in Table 9.3. It is rare to need to render such substances in practice, since most rendered scenes are not littered with blocks of crystalline silicon. For practical purposes the range of $F_0$ values between 0.2 and 0.45 should be avoided unless you are purposely trying to model an exotic or unrealistic material.

### Fresnel Reflectance Values in Water

In our discussion of external reflectance, we have assumed that the rendered surface is surrounded by air. If not, the reflectance will change, since it depends on the ratio between the refractive indices on both sides of the interface. If we can no longer assume that $n_1 = 1$, then we need to replace $n$ in Equation 9.17 with the relative index of refraction, $n_1/n_2$. This yields the following, more general equation:

\( F_0 = \left( \frac{n_1 - n_2}{n_1 + n_2} \right)^2 . \) (9.19)

Likely the most frequently encountered case where $n_1 \neq 1$ is when rendering underwater scenes. Since water’s refractive index is about 1.33 times higher than that of air, values of $F_0$ are different underwater. This effect is stronger for dielectrics than for metals, as can be seen in Table 9.4.

### Parameterizing Fresnel Values

An often-used parameterization combines the specular color $F_0$ and the diffuse color \(\rho_\text{ss}\) (the diffuse color will be discussed further in Section 9.9). This parameterization takes advantage of the observation that materials have no diffuse color and that dielectrics have a restricted set of possible values for $F_0$, and it includes an RGB surface color \(\mathbf{c}_\text{surf}\) and a scalar parameter \(m\), called “metallic” or “metalness”. If \(m = 1\), then $F_0$ is set to \(\mathbf{c}_\text{surf}\) and \(\rho_\text{ss}\) is set to black. If \(m = 0\), then $F_0$ is set to a dielectric value (either constant or controlled by an additional parameter) and \(\rho_\text{ss}\) is set to \(\mathbf{c}_\text{surf}\).

The “metalness” parameter first appeared as part of an early shading model used at Brown University [1713], and the parameterization in its current form was first used by Pixar for the film _Wall-E_ [1669]. For the _Disney principled_ shading model, used in Disney animation films from _Wreck-It Ralph_ onward, Burley added an additional

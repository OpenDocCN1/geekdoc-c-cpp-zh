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

# Fresnel Reflectance Values for Metals

Metals have high values of F0—almost always 0.5 or above. Some metals have optical properties that vary over the visible spectrum, resulting in colored reflectance values. The F0 values for several metals are shown in Table 9.2.

Similarly to Table 9.1, Table 9.2 has linear values as well as 8-bit sRGB-encoded values for texturing. However, here we give RGB values since many metals have colored Fresnel reflectance. These RGB values are defined using the sRGB (and Rec. 709) primaries and white point. Gold has a somewhat unusual F0 value. It is the most strongly colored, with a red channel value slightly above 1 (it is just barely outside the sRGB/Rec. 709 gamut) and an especially low blue channel value (the only value in Table 9.2 significantly below 0.5). It is also one of the brightest metals, as can be seen by its position in the table, which is sorted in order of increasing lightness. Gold’s bright and strongly colored reflectance probably contributes to its unique cultural and economic significance throughout history.

Recall that metals immediately absorb any transmitted light, so they do not exhibit any subsurface scattering or transparency. All the visible color of a metal comes from F0.
![](bbox=[0.263, 0.183, 0.806, 0.372])

Figure 8.5. The r, g, and b 2-degree color-matching curves, from Stiles and Burch [1703]. These color-matching curves are not to be confused with the spectral distributions of the light sources used in the color-matching experiment, which are pure wavelengths.

to set the colored lights to match the perceived color produced by the spectrum. Considerably different spectral distributions can resolve to the same three weights, i.e., they look the same to an observer. Spectral distributions that give matching weights are called metamers.

The three weighted r, g, and b lights cannot directly represent all visible colors, as their color-matching functions have negative weights for various wavelengths. The CIE proposed three different hypothetical light sources with color-matching functions that are positive for all visible wavelengths. These curves are linear combinations of the original r, g, and b color-matching functions. This requires their spectral power distributions of the light sources to be negative at some wavelengths, so these lights are unrealizable mathematical abstractions. Their color-matching functions are denoted \(\overline{x}(\lambda)\), \(\overline{y}(\lambda)\), and \(\overline{z}(\lambda)\), and are shown in Figure 8.6. The color-matching function \(\overline{y}(\lambda)\) is the same as the photometric curve (Figure 8.4), as radiance is converted to luminance with this curve.

As with the previous set of color-matching functions, \(\overline{x}(\lambda)\), \(\overline{y}(\lambda)\), and \(\overline{z}(\lambda)\) are used to reduce any SPD \(s(\lambda)\) to three numbers via multiplication and integration:

```
\(X = \int_{380}^{780} s(\lambda)\overline{x}(\lambda)d\lambda, \quad Y = \int_{380}^{780} s(\lambda)\overline{y}(\lambda)d\lambda, \quad Z = \int_{380}^{780} s(\lambda)\overline{z}(\lambda)d\lambda. \quad (8.1)\)
```

These X, Y, and Z tristimulus values are weights that define a color in CIE XYZ space. It is often convenient to separate colors into luminance (brightness) and chromaticity. Chromaticity is the character of a color independent of its brightness. For example, two shades of blue, one dark and one light, can have the same chromaticity despite differing in luminance.
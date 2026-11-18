![](bbox=[0.31, 0.12, 0.79, 0.31])

FIGURE 6.66 Hue-lightness-saturation color. (a) Using the RGB color cube. (b) Using a single cone.

color, we describe it not by three primaries but based on other properties, such as the name we give the color and how bright a shade we see. The hue-saturation-lightness (HLS) system is used by artists and some display manufacturers. The hue is the name we give to a color: red, yellow, gold. The lightness is how bright the color appears. Saturation is the color attribute that distinguishes a pure shade of a color from a shade of the same hue that has been mixed with white, forming a pastel shade. We can relate these attributes to a typical RGB color, as shown in Figure 6.66(a). Given a color in the color cube, the lightness is a measure of how far the point is from the origin (black). If we note that all the colors on the principal diagonal of the cube, going from black to white, are shades of gray and are totally unsaturated, then the saturation is a measure of how far the given color is from this diagonal. Finally, the hue is a measure of where the color vector is pointing. HLS colors are usually described in terms of a color cone, as shown in Figure 6.66(b), or a double cone that also converges at the top. From our perspective, we can look at the HLS system as providing a representation of an RGB color in polar coordinates.

# 6.13.2 The Color Matrix

RGB colors and RGBA colors can be manipulated as any other vector type. In particular, we can alter their components by multiplying by a matrix we call the color matrix. For example, if we use an RGBA color representation, the matrix multiplication converts a color, rgba, to a new color, r'g'b'a', by the matrix multiplication

```
[ r' ]   [ r ]
[ g' ] = C [ g ]
[ b' ]     [ b ]
[ a' ]     [ a ]
```

Thus, if we are dealing with opaque surfaces for which A = 1, the matrix
![](bbox=[0.08, 0.12, 0.35, 0.35])

FIGURE 6.63 Color cube.

# 6.13.1 Color Systems

Our basic assumption about color, supported by the three-color theory of human vision, is that the three color values that we determine for each pixel correspond to the tristimulus values that we introduced in Chapter 2. Thus, a given color is a point in a color cube, as in Figure 6.63, and can be written symbolically as

```
C = T_1 R + T_2 G + T_3 B.
```

However, there are significant differences across RGB systems. For example, suppose we have a yellow color that OpenGL has represented with the RGB triplet (0.8, 0.6, 0.0). If we use these values to drive both a CRT and a film-image recorder, we will see different colors, even though in both cases the red is 80 percent of maximum, the green is 60 percent of maximum, and there is no blue. The reason is that the film dyes and the CRT phosphors have different color distributions. Consequently, the range of displayable colors (or the color gamut) is different for each.

The emphasis in the graphics community has been on device-independent graphics; consequently, the real differences among display properties are not addressed by most APIs. Fortunately, the colorimetry literature contains the information we need. The standards for many of the common color systems exist. For example, CRTs are based on the National Television Systems Committee (NTSC) RGB system. We can look at differences in color systems as being equivalent to different coordinate systems for representing our tristimulus values. If C_1 = [R_1, G_1, B_1]^T and C_2 = [R_2, G_2, B_2]^T are the representations of the same color in two different systems, then there is a 3 x 3 color-conversion matrix M such that

```
C_2 = M C_1.
```

Whether we determine this matrix from the literature or by experimentation, it allows us to produce similar displays on different output devices.
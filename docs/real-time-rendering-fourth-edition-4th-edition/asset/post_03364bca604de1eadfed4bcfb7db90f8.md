
for inputs such as colors), then filtering the individual texture values is equivalent to filtering the final colors. However, many shader input values stored in textures, such as surface normals and roughness values, have a nonlinear relationship to the output. Standard texture filtering methods may not work well for these textures, resulting in aliasing. Improved methods for filtering such textures are discussed in Section 9.13.

## 6.2.1 Magnification

In Figure 6.8, a texture of size 48 × 48 texels is textured onto a square, and the square is viewed rather closely with respect to the texture size, so the underlying graphics system has to magnify the texture. The most common filtering techniques for magnification are *nearest neighbor* (the actual filter is called a box filter—see Section 5.4.1) and *bilinear interpolation*. There is also *cubic convolution*, which uses the weighted sum of a 4 × 4 or 5 × 5 array of texels. This enables much higher magnification quality. Although native hardware support for cubic convolution (also called *bicubic interpolation*) is currently not commonly available, it can be performed in a shader program.

In the left part of Figure 6.8, the nearest neighbor method is used. One characteristic of this magnification technique is that the individual texels may become apparent. This effect is called *pixelation* and occurs because the method takes the value of the nearest texel to each pixel center when magnifying, resulting in a blocky appearance. While the quality of this method is sometimes poor, it requires only one texel to be fetched per pixel.

In the middle image of the same figure, bilinear interpolation (sometimes called *linear interpolation*) is used. For each pixel, this kind of filtering finds the four neighboring texels and linearly interpolates in two dimensions to find a blended value for the pixel. The result is blurrier, and much of the jaggedness from using the nearest neighbor method has disappeared. As an experiment, try looking at the left image

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_198_0.png)

**Figure 6.8.** Texture magnification of a 48 × 48 image onto 320 × 320 pixels. Left: nearest neighbor filtering, where the nearest texel is chosen per pixel. Middle: bilinear filtering using a weighted average of the four nearest texels. Right: cubic filtering using a weighted average of the 5 × 5 nearest texels.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_199_0.png)

**Figure 6.9.** Bilinear interpolation. The four texels involved are illustrated by the four squares on the left, texel centers in blue. On the right is the coordinate system formed by the centers of the four texels.

while squinting, as this has approximately the same effect as a low-pass filter and reveals the face a bit more.

Returning to the brick texture example on page 170: Without dropping the fractions, we obtained \((p_u, p_v) = (81.92, 74.24)\). We use OpenGL's lower left origin texel coordinate system here, since it matches the standard Cartesian system. Our goal is to interpolate among the four closest texels, defining a texel-sized coordinate system using their texel centers. See Figure 6.9. To find the four nearest pixels, we subtract the pixel center fraction \((0.5, 0.5)\) from our sample location, giving \((81.42, 73.74)\). Dropping the fractions, the four closest pixels range from \((x, y)\) to \((x+1, y+1) = (82, 74)\). The fractional part, \((0.42, 0.74)\) for our example, is the location of the sample relative to the coordinate system formed by the four texel centers. We denote this location as \((u', v')\).

Define the texture access function as \(\mathbf{t}(x, y)\), where \(x\) and \(y\) are integers and the color of the texel is returned. The bilinearly interpolated color for any location \((u', v')\) can be computed as a two-step process. First, the bottom texels, \(\mathbf{t}(x, y)\) and \(\mathbf{t}(x+1, y)\), are interpolated horizontally (using \(u'\)), and similarly for the topmost two texels, \(\mathbf{t}(x, y+1)\) and \(\mathbf{t}(x+1, y+1)\). For the bottom texels, we obtain \((1-u')\mathbf{t}(x, y) + u'\mathbf{t}(x+1, y)\) (bottom green circle in Figure 6.9), and for the top, \((1-u')\mathbf{t}(x, y+1) + u'\mathbf{t}(x+1, y+1)\) (top green circle). These two values are then interpolated vertically (using \(v'\)), so the bilinearly interpolated color \(\mathbf{b}\) at \((p_u, p_v)\) is

```
\mathbf{b}(p_u, p_v) = (1-v')((1-u')\mathbf{t}(x, y) + u'\mathbf{t}(x+1, y))
+ v'((1-u')\mathbf{t}(x, y+1) + u'\mathbf{t}(x+1, y+1))
= (1-u')(1-v')\mathbf{t}(x, y) + u'(1-v')\mathbf{t}(x+1, y)
+ (1-u')v'\mathbf{t}(x, y+1) + u'v'\mathbf{t}(x+1, y+1).
(6.1)
```

Intuitively, a texel closer to our sample location will influence its final value more. This is indeed what we see in this equation. The upper right texel at \((x+1, y+1)\) has

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_200_0.png)

**Figure 6.10.** Nearest neighbor, bilinear interpolation, and part way in between by remapping, using the same 2 x 2 checkerboard texture. Note how nearest neighbor sampling gives slightly different square sizes, since the texture and the image grid do not match perfectly.

an influence of u'v'. Note the symmetry: The upper right's influence is equal to the area of the rectangle formed by the lower left corner and the sample point. Returning to our example, this means that the value retrieved from this texel will be multiplied by 0.42 x 0.74, specifically 0.3108. Clockwise from this texel the other multipliers are 0.42 x 0.26, 0.58 x 0.26, and 0.58 x 0.74, that all four of these weights summing to 1.0.

A common solution to the blurriness that accompanies magnification is to use detail textures. These are textures that represent fine surface details, from scratches on a cellphone to bushes on terrain. Such detail is overlaid onto the magnified texture as a separate texture, at a different scale. The high-frequency repetitive pattern of the detail texture, combined with the low-frequency magnified texture, has a visual effect similar to the use of a single high-resolution texture.

Bilinear interpolation interpolates linearly in two directions. However, a linear interpolation is not required. Say a texture consists of black and white pixels in a checkerboard pattern. Using bilinear interpolation gives varying grayscale samples all across the texture. By remapping so that, say, all grays lower than 0.4 are black, all grays higher than 0.6 are white, and those in between are stretched to fill the gap, the texture looks more like a checkerboard again, while also giving some blend between texels. See Figure 6.10.

Using a higher-resolution texture would have a similar effect. For example, imagine each checker square consists of 4 x 4 texels instead of being 1 x 1. Around the center of each checker, the interpolated color would be fully black or white.

To the right in Figure 6.8, a bicubic filter has been used, and the remaining blockiness is largely removed. It should be noted that bicubic filters are more expensive than bilinear filters. However, many higher-order filters can be expressed as repeated linear interpolations [1518] (see also Section 17.1.1). As a result, the GPU hardware for linear interpolation in the texture unit can be exploited with several lookups.

If bicubic filters are considered too expensive, Quilez [1451] proposes a simple technique using a smooth curve to interpolate in between a set of 2 x 2 texels. We first describe the curves and then the technique. Two commonly used curves are the

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_201_0.png)

**Figure 6.11.** The smoothstep curve $s(x)$ (left) and a quintic curve $q(x)$ (right).

smoothstep curve and the quintic curve [137]:

$$s(x)=x^2(3-2x) \qquad\text{and}\qquad q(x)=x^3(6x^2-15x+10). \tag{6.2}$$

These are useful for many other situations where you want to smoothly interpolate from one value to another. The smoothstep curve has the property that $s'(0)=s'(1)=0$, and it is smooth between 0 and 1. The quintic curve has the same properties, but also $q''(0)=q''(1)=0$, i.e., the second derivatives are also at the start and end of the curve. The two curves are shown in Figure 6.11.

The technique starts by computing $(u',v')$ (same as used in Equation 6.1 and in Figure 6.9) by first multiplying the sample texture dimensions and adding 0.5. The integer parts are kept for later, and the fractions are stored in $u'$ and $v'$, which are in the range of $[0,1]$. The $(u',v')$ are then transformed as $(t_u,t_v) = (q(u'),q(v'))$, still in the range of $[0,1]$. Finally, 0.5 is subtracted and the integer parts are added back in; the resulting u-coordinate is then divided by the texture width, and similarly for v. At this point, the new texture coordinates are used with the bilinear interpolation lookup provided by the GPU. Note that this method will give plateaus at each texel, which means that if the texels are located on a plane in RGB space, for example, then this type of interpolation will give a stair-stepped, but still staircased, look, which may not always be desired. See Figure 6.12.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_201_1.png)

**Figure 6.12.** Four different ways to magnify a one-dimensional texture. The orange circles indicate the centers of the texels as well as the texel values (height). From left to right: nearest neighbor, linear, using a quintic curve between each pair of neighboring texels, and using cubic interpolation.

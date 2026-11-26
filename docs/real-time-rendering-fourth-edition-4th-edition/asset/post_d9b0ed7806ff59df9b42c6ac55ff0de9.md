
![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_231_0.png)

Figure 6.33. On the left, a normal vector n is modified in the u- and v-directions by the (bu, bv) values taken from the bump texture, giving n' (which is unnormalized). On the right, a heightfield and its effect on shading normals is shown. These normals could instead be interpolated between heights for a smoother look.

### 6.7.1 Blinn's Methods

Blinn's original bump mapping method stores two signed values, bu and bv, at each texel in a texture. These two values correspond to the amount to vary the normal along the u and v image axes. That is, these texture values, which typically are bilinearly interpolated, are used to scale two vectors that are perpendicular to the normal. These two vectors are added to the normal to change its direction. The two values bu and bv describe which way the surface faces at the point. See Figure 6.33. This type of bump map texture is called an offset vector bump map or offset map.

Another way to represent bumps is to use a heightfield map to modify the surface normal's direction. Each monochrome texture value represents a height, so in the texture, white is a high area and black a low one (or vice versa). See Figure 6.34 for an example. This is a common format used when first creating or scanning a bump map, and it was also introduced by Blinn in 1978. The heightfield is used to derive u and v signed values similar to those used in the first method. This is done by taking the differences between neighboring columns to get the slopes for u, and between neighboring rows for v [1567]. A variant is to use a Sobel filter, which gives a greater weight to the directly adjacent neighbors [535].

### 6.7.2 Normal Mapping

A common method for bump mapping is to directly store a normal map. The algorithms and results are mathematically identical to Blinn's methods; only the storage format and pixel shader computations change.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_232_0.png)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_232_1.png)

Figure 6.34. A wavy heightfield bump image and its use on a sphere.

The normal map encodes $(x, y, z)$ mapped to $[-1,1]$, e.g., for an 8-bit texture the $x$-axis value 0 represents $-1.0$ and 255 represents 1.0. An example is shown in Figure 6.35. The color [128,128,255], a light blue, would represent a flat surface for the color mapping shown, i.e., a normal of $[0, 0, 1]$.

The normal map representation was originally introduced as a world-space normal map [274, 591], which is rarely used in practice. For that type of mapping, the perturbation is straightforward: At each pixel, retrieve the normal from the map and

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_232_2.png)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_232_3.png)

Figure 6.35. Bump mapping with a normal map. Each color channel is actually a surface normal coordinate. The red channel is the $x$ deviation; the more red, the more the normal points to the right. Green is the $y$ deviation, and blue is $z$. At the right is an image produced using the normal map. Note the flattened look on the top of the cube. (Images courtesy of Manuel M. Oliveira and Fabio Policarpo.)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_233_0.png)

Figure 6.36. An example of normal map bump mapping used in a game-like scene. Top left: the two normal maps to the right are not applied. Bottom left: normal maps applied. Right: the normal maps. *(3D model and normal maps courtesy of Dulce Isis Segarra López.)*

use it directly, along with a light’s direction, to compute the shade at that location on the surface. Normal maps can also be defined in object space, so that the model could be rotated and the normals would then still be valid. However, both world- and object-space representations bind the texture to specific geometry in a particular orientation, which limits texture reuse.

Instead, the perturbed normal is usually retrieved in tangent space, i.e., relative to the surface itself. This allows for deformation of the surface, as well as maximal reuse of the normal texture. Tangent-space normal maps also can compress nicely, since the sign of the z-component (the one aligned with the unperturbed surface normal) can usually be assumed to be positive.

Normal mapping can be used to good effect to increase realism—see Figure 6.36. Filtering normal maps is a difficult problem, compared with filtering color textures. In general, the relationship between the normal and the shaded color is not linear, so standard filtering methods may result in objectionable aliasing. Imagine looking at stairs made of blocks of shiny white marble. At some angles, the tops or sides of the stairs catch the light and reflect a bright specular highlight. However, the average normal for the stairs is at, say, a 45 degree angle; it will capture highlights from entirely different directions than the original stairs. When bump maps with sharp specular highlights are rendered without correct filtering, a distracting sparkle effect can occur as highlights wink in and out by the luck of where samples fall.

Lambertian surfaces are a special case where the normal map has an almost linear effect on shading. Lambertian shading is almost entirely a dot product, which is a linear operation. Averaging a group of normals and performing a dot product with the result is equivalent to averaging individual dot products with the normals:

$$\mathbf{l} \cdot \left(\frac{\sum_{j=1}^{n}\mathbf{n}_j}{n}\right) = \frac{\sum_{j=1}^{n}(\mathbf{l}\cdot\mathbf{n}_j)}{n}. \tag{6.14}$$

Note that the average vector is not normalized before use. [Equation 6.14](#) shows that standard filtering and mipmaps *almost* produce the right result for Lambertian surfaces. The result is not quite correct because the Lambertian shading equation is not a dot product; it is a *clamped* dot product—$\max(\mathbf{l}\cdot\mathbf{n}, 0)$. The clamping operation makes it nonlinear. This will overly darken the surface for glancing light directions, but in practice this is usually not objectionable [891]. One caveat is that some texture compression methods typically used for normal maps (such as reconstructing the $z$-component from the other two) do not support non-unit-length normals, so using non-normalized normal maps may pose compression difficulties.

In the case of non-Lambertian surfaces, it is possible to produce better results by filtering the inputs to the shading equation as a group, rather than filtering the normal map in isolation. Techniques for doing so are discussed in [Section 9.13](#).

Finally, it may be useful to derive a normal map from a height map, $h(x,y)$. This is done as follows [405]. First, approximations to derivatives in the $x$- and the $y$-directions are computed using centered differences as

$$h_x(x,y)=\frac{h(x+1,y)-h(x-1,y)}{2},\qquad h_y(x,y)=\frac{h(x,y+1)-h(x,y-1)}{2}. \tag{6.15}$$

The unnormalized normal at texel $(x,y)$ is then

$$\mathbf{n}(x,y)=(-h_x(x,y),-h_y(x,y),1). \tag{6.16}$$

Care has to be taken at the boundaries of the texture.

Horizon mapping [1027] can be used to further enhance normal maps by having the bumps be able to cast shadows onto their own surfaces. This is done by precomputing additional textures, with each texture associated with a direction along the surface’s plane, and storing the angle of the horizon in that direction, for each texel. See [Section 11.4](#) for more information.

## 6.8 Parallax Mapping

A problem with bump and normal mapping is that the bumps never shift location with the view angle, nor ever block each other. If you look along a real brick wall, for example, at some angle you will not see the mortar between the bricks. A bump

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_235_0.png)

map of the wall will never show this type of occlusion, as it merely varies the normal. It would be better to have the bumps actually affect which location on the surface is rendered at each pixel.

The idea of parallax mapping was introduced in 2001 by Kaneko [851] and refined and popularized by Welsh [1866]. Parallax refers to the idea that the positions of objects move relative to one another as the observer moves. As the viewer moves, the bumps should appear to have heights. The key idea of parallax mapping is to take an educated guess of what should be seen in a pixel by examining the height of what was found to be visible.

For parallax mapping, the bumps are stored in a heightfield texture. When viewing the surface at a given pixel, the heightfield value is retrieved at that location and used to shift the texture coordinates to retrieve a different part of the surface. The amount to shift is based on the height retrieved and the angle of the eye to the surface. See Figure 6.37. The heightfield values are either stored in a separate texture, or packed in an unused color or alpha channel of some other texture (care must be taken when packing unrelated textures together, since this can negatively impact compression quality). The heightfield values are scaled and biased before being used to shift the coordinates. The scale determines how high the heightfield is meant to extend above or below the surface, and the bias gives the "sea-level" height at which no shift takes place. Given a texture-coordinate location p, an adjusted heightfield height h, and a normalized view vector v with a height value v_z and horizontal component v_xy, the new parallax-adjusted texture coordinate p_adj is

$$p_{\text{adj}} = p + h \frac{v_{xy}}{v_z} \tag{6.17}$$

Note that unlike most shading equations, here the space in which the computation is performed matters—the view vector needs to be in tangent space.

Though a simple approximation, this shifting works fairly well in practice if the bump heights change relatively slowly [117]. Nearby neighboring texels then have about the same heights, so the idea of using the original location's height as an estimate

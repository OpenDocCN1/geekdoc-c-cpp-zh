Lambertian surfaces are a special case where the normal map has an almost linear effect on shading. Lambertian shading is almost entirely a dot product, which is a linear operation. Averaging a group of normals and performing a dot product with the result is equivalent to averaging individual dot products with the normals:

$$\mathbf{l} \cdot \left(\frac{\sum_{j=1}^{n}\mathbf{n}_j}{n}\right) = \frac{\sum_{j=1}^{n}(\mathbf{l}\cdot\mathbf{n}_j)}{n}. \tag{6.14}$$

Note that the average vector is not normalized before use. [Equation 6.14](#) shows that standard filtering and mipmaps *almost* produce the right result for Lambertian surfaces. The result is not quite correct because the Lambertian shading equation is not a dot product; it is a *clamped* dot product—$\max(\mathbf{l}\cdot\mathbf{n}, 0)$. The clamping operation makes it nonlinear. This will overly darken the surface for glancing light directions, but in practice this is usually not objectionable [891]. One caveat is that some texture compression methods typically used for normal maps (such as reconstructing the $z$-component from the other two) do not support non-unit-length normals, so using non-normalized normal maps may pose compression difficulties.

In the case of non-Lambertian surfaces, it is possible to produce better results by filtering the inputs to the shading equation as a group, rather than filtering the normal map in isolation. Techniques for doing so are discussed in [Section 9.13](#).

Finally, it may be useful to derive a normal map from a height map, $h(x,y)$. This is done as follows [405]. First, approximations to derivatives in the $x$- and the $y$-directions are computed using centered differences as

$$h_x(x,y)=\frac{h(x+1,y)-h(x-1,y)}{2},\qquad h_y(x,y)=\frac{h(x,y+1)-h(x,y-1)}{2}. \tag{6.15}$$

The unnormalized normal at texel $(x,y)$ is then

$$\mathbf{n}(x,y)=(-h_x(x,y),-h_x(x,y),1). \tag{6.16}$$

Care has to be taken at the boundaries of the texture.

Horizon mapping [1027] can be used to further enhance normal maps by having the bumps be able to cast shadows onto their own surfaces. This is done by precomputing additional textures, with each texture associated with a direction along the surface’s plane, and storing the angle of the horizon in that direction, for each texel. See [Section 11.4](#) for more information.

# 6.8  Parallax Mapping

A problem with bump and normal mapping is that the bumps never shift location with the view angle, nor ever block each other. If you look along a real brick wall, for example, at some angle you will not see the mortar between the bricks. A bump
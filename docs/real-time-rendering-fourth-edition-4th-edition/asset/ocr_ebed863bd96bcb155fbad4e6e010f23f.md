Wider filter areas used by rougher materials remove high frequencies and so require less resolution for adequate results, which maps perfectly to the mipmap structure. Moreover, by employing the GPU hardware's trilinear filtering, it is possible to sample in between prefiltered mip levels, simulating roughness values for which we do not have exact representations. When combined with a Fresnel term, such reflection maps work plausibly for glossy surfaces.

For performance and aliasing reasons, the selection of the mipmap level to use should take into consideration not only the material roughness at the shaded point, but also the change in normal and roughness over the surface area covered by the screen pixel footprint being shaded. Ashikhmin and Ghosh [80] point out that, for best results, the indices of the two candidate mipmap levels (the minification level computed by the texturing hardware and the level corresponding to the current filter width) should be compared, and the index of the lower-resolution mipmap level should be used. To be more accurate, the widening effect of the surface variance should be taken into account, and a new roughness level, corresponding to a BRDF lobe that best fits the average of lobes in the pixel footprint, should be employed. This problem is exactly the same as BRDF antialiasing (Section 9.13.1), and the same solutions apply.

The filtering scheme presented earlier assumes that all lobes for a given reflected view direction are the same shape and height. This assumption also means that the lobes have to be radially symmetric. Beyond the problem at the horizon, most BRDFs do not have uniform, radially symmetric lobes at all angles. For example, at grazing angles the lobes often become sharper and thinner. Also, the lengths of the lobes normally vary with elevation angle.

This effect is not usually perceptible for curved surfaces. However, for flat surfaces such as floors, radially symmetric filters can introduce noticeable errors. (See Figure 9.35 on page 338.)

# Convolving the Environment Map

Generating prefiltered environment maps means computing for every texel, corresponding to a direction **v**, the integral of the environment radiance with the specular lobe D:

```
\(\int_\Omega D(\mathbf{l}, \mathbf{v}) L_i(\mathbf{l}) \mathrm{d}l .\)
```

This integral is a spherical convolution, and in general cannot be performed analytically, as L_i for environment maps, is known only in tabular form. A popular numerical solution is to adopt Monte Carlo methods:

```
\(\int_\Omega D(\mathbf{l}, \mathbf{v}) L_i(\mathbf{l}) \mathrm{d}l \approx \lim_{N \to \infty} \frac{1}{N} \sum_{k=1}^N \frac{D(\mathbf{l}_k, \mathbf{v}) L_i(\mathbf{l}_k)}{p(\mathbf{l}_k, \mathbf{v})} , \quad (10.36)\)
```

where **l**_k_ for k = 1, 2, ..., N are discrete samples over the unit sphere (directions),
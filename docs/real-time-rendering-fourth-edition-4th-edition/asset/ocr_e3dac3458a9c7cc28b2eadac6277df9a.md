![](bbox=[0.23, 0.19, 0.81, 0.3])

Figure 10.4. From left to right, the material of the sphere increases in surface roughness, using the GGX BRDF. The rightmost image replicates the first in the series, flipped vertically. Notice how the highlight and shading caused by a large disk light on a low-roughness material can look similar to the highlight caused by a smaller light source on a much rougher material.

as it couples material properties with the particular lighting setup. Content created this way will not look right when the lighting scenario is altered.

For the special case of Lambertian surfaces, using a point light for an area light can be exact. For such surfaces, the outgoing radiance is proportional to the irradiance:

$L_o(\mathbf{v}) = \frac{\rho_{ss}}{\pi} E,$ (10.2)

where \(\rho_{ss}\) is the subsurface albedo, or diffuse color, of the surface (Section 9.9.1). This relationship lets us use the equivalent of Equation 10.1 for computing irradiance, which is much simpler:

$E = \int_{\in \Omega} L_i(\mathbf{n}^\perp)^+ d\mathbf{l} \approx \pi c_{\text{light}}(\mathbf{n} \cdot \mathbf{l}_c)^+.$ (10.3)

The concept of vector irradiance is useful to understand how irradiance behaves in the presence of area light sources. Vector irradiance was introduced by Gershun [526], who called it the *light vector*, and further extended by Arvo [73]. Using vector irradiance, an area light source of arbitrary size and shape can be accurately converted into a point or directional light source.

Imagine a distribution of radiance \(L_i\) coming into a point \(\mathbf{p}\) in space. See Figure 10.5. We will assume for now that \(L_i\) is wavelength-independent and thus can be represented as a scalar. For every infinitesimal solid angle \(d\mathbf{l}\) centered on an incoming direction \(\mathbf{l}\), a vector is constructed that is aligned with \(\mathbf{l}\) and has a length equal to the (scalar) radiance incoming from that direction times \(d\mathbf{l}\). Finally, all these vectors are summed to produce the vector irradiance \(\mathbf{e}\):

\(\mathbf{e}(\mathbf{p}) = \int_{\in \Theta} L_i(\mathbf{p}, \mathbf{l}) \mathbf{l} \, d\mathbf{l},\) (10.4)

where \(\Theta\) indicates that the integral is performed over the entire sphere of directions.
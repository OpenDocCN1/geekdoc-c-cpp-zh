
(though it is being supplanted by more accurate models, as discussed in Section 9.9). The directional-hemispherical reflectance of a Lambertian surface is also a constant. Evaluating Equation 9.8 for a constant value of $f(\mathbf{l}, \mathbf{v})$ yields the following value for the directional-hemispherical reflectance as a function of the BRDF:

$R(\mathbf{l}) = \pi f(\mathbf{l}, \mathbf{v})$

The constant reflectance value of a Lambertian BRDF is typically referred to as the *diffuse color* $\mathbf{c}_{\text{diff}}$ or the *albedo* $\rho$. In this chapter, to emphasize the connection with subsurface scattering, we will refer to this quantity as the *subsurface albedo* $\rho_{\text{ss}}$. The subsurface albedo is discussed in detail in Section 9.9.1. The BRDF from Equation 9.10 gives the following result:

$f(\mathbf{l}, \mathbf{v}) = \frac{\rho_{\text{ss}}}{\pi}$

The $1/\pi$ factor is caused by the fact that integrating a cosine factor over the hemisphere yields a value of $\pi$. Such factors are often seen in BRDFs.

One way to understand a BRDF is to visualize it with the input direction held constant. See Figure 9.18. For a given direction of incoming light, the BRDF's values

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_334_0.png)

Figure 9.18. Example BRDFs. The solid green line coming from the right of each figure is the incoming light direction, and the dashed green and white line is the ideal reflection direction. In the top row, the left figure shows a Lambertian BRDF (a simple hemisphere). The middle figure shows Blinn-Phong highlighting added to the Lambertian term. The right figure shows the Cook-Torrance BRDF [285, 177]. Note that the specular highlight is not symmetric in the specular direction in this case because of the Fresnel term—a close-up of Ward's model is shown in Figure 9.19. The effect is to tilt the specular lobe. The middle figure shows the Hapke/Lommel-Seeliger “lunar surface” BRDF [664], which has strong retroreflection. The right figure shows Lommel-Seeliger scattering, in which dusty surfaces scatter light toward grazing angles. (Images courtesy of Szymon Rusinkiewicz, from his “be” BRDF browser.)

are displayed for all outgoing directions. The spherical part around the point of intersection is the diffuse component, since outgoing radiance has an equal chance of reflecting in any direction. The ellipsoidal piece is the specular lobe. Naturally, such lobes are in the reflection direction from the incoming light, with the thickness of the lobe corresponding to the fuzziness of the reflection. By the principle of reciprocity, these same visualizations can also be thought of as how much each different incoming light direction contributes to a single outgoing direction.

## 9.4 Illumination

The \( L_i(\mathbf{l}) \) (incoming radiance) term in the reflectance equation (Equation 9.4) represents light impinging upon the shaded surface point from other parts of the scene. Global illumination algorithms calculate \( L_i(\mathbf{l}) \) by simulating how light propagates and is reflected throughout the scene. These algorithms use the rendering equation [846], of which the reflectance equation is a special case. Global illumination is discussed in Chapter 11. In this chapter and the next, we focus on local illumination, which uses the reflectance equation to compute shading locally at each surface point. In local illumination algorithms \( L_i(\mathbf{l}) \) is given and does not need to be computed.

In realistic scenes, \( L_i(\mathbf{l}) \) includes nonzero radiance from all directions, whether emitted directly from light sources or reflected from other surfaces. Unlike the directional and punctual lights discussed in Section 5.2, real-world light sources are area lights that cover a nonzero solid angle. In this chapter, we use a restricted form of \( L_i(\mathbf{l}) \) comprised of only directional and punctual lights, leaving more general lighting environments to Chapter 10. This restriction allows for a more focused discussion.

Although punctual and directional lights are non-physical abstractions, they can be defined as approximations of physical light sources. Such a derivation is important, because it enables us to incorporate these lights in a physically based rendering framework with confidence that we understand the error involved.

We take a small, distant area light and define \( \mathbf{l}_c \) as the vector pointing to its center. We also define the light color \( \mathbf{c}_{\text{light}} \) as the reflected radiance from a white Lambertian surface facing toward the light (\( \mathbf{n} = \mathbf{l}_c \)). This is an intuitive definition for authoring, since the color of the light corresponds directly to its visual effect.

With these definitions, a directional light can be derived as the limit case of shrinking the size of the area light down to zero while maintaining the value of \( \mathbf{c}_{\text{light}} \) [758]. In this case the integral in the reflectance equation (Equation 9.4) simplifies down to a single BRDF evaluation, which is significantly less expensive to compute:

$L_o(\mathbf{v}) = \pi f(\mathbf{l}_c, \mathbf{v})\mathbf{c}_{\text{light}}(\mathbf{n} \cdot \mathbf{l}_c)$ (9.12)

The dot product \( (\mathbf{n} \cdot \mathbf{l}) \) is often clamped to zero, as a convenient method of skipping contributions from lights under the surface:

$L_o(\mathbf{v}) = \pi f(\mathbf{l}_c, \mathbf{v})\mathbf{c}_{\text{light}}(\mathbf{n} \cdot \mathbf{l}_c)^+$ (9.13)

Note the $x^+$ notation introduced in Section 1.2, which indicates that negative values are clamped to zero.

Punctual lights can be treated similarly. The only differences are that the area light is not required to be distant, and $\mathbf{c}_{\text{light}}$ falls off as the inverse square of the distance to the light, as in Equation 11.1 (page 111). In the case of more than one light source, Equation 9.12 is computed multiple times and the results are summed:

$L_o(\mathbf{v}) = \pi \sum_{i=1}^n f(\mathbf{l}_i, \mathbf{v}) \mathbf{c}_{\text{light}, i} (\mathbf{n} \cdot \mathbf{l}_i)^+,$ (9.14)

where $\mathbf{l}_{c_i}$ and $\mathbf{c}_{\text{light}, i}$ are the direction and color, respectively, of the $i$th light. Note the similarities to Equation 5.6 (page 109).

The $\pi$ factor in Equation 9.14 cancels out the $1/\pi$ factor that often appears in BRDFs (e.g., Equation 9.11). This cancellation moves the divide operation out of the shader and makes the shading equation simpler to read. However, care must be taken when adapting BRDFs from academic papers for use in real-time shading equations. Typically, the BRDF will need to be multiplied by $\pi$ before use.

## 9.5 Fresnel Reflectance

In Section 9.1 we discussed light-matter interaction from a high level. In Section 9.3, we covered the basic machinery for expressing these interactions mathematically: the BRDF and the reflectance equation. Now we are ready to start drilling down to specific phenomena, quantifying them so they can be used in shading models. We will start with reflection from a flat surface, first discussed in Section 9.1.3.

An object’s surface is an interface between the surrounding medium (typically air) and the object’s substance. The interaction of light with a planar interface between two substances follows the Fresnel equations developed by Augustin-Jean Fresnel (1788–1827) (pronounced freh-nel). The Fresnel equations require a flat interface following the assumptions of geometrical optics. In other words, the surface is assumed to not have any irregularities between 1 light wavelength and 100 wavelengths in size. Irregularities smaller than this range have no effect on the light, and larger irregularities effectively tilt the surface but do not affect its local flatness.

Light incident on a flat surface splits into a reflected part and a refracted part. The direction of the reflected light (indicated by the vector $\mathbf{r}_i$) forms the same angle ($\theta_i$) with the surface normal $\mathbf{n}$ as the incoming direction $\mathbf{l}$. The reflection vector $\mathbf{r}_i$ can be computed from $\mathbf{n}$ and $\mathbf{l}$:

$\mathbf{r}_i = 2(\mathbf{n} \cdot \mathbf{l})\mathbf{n} - \mathbf{l}.$ (9.15)

See Figure 9.19. The amount of light reflected (as a fraction of incoming light) is described by the Fresnel reflectance $F$, which depends on the incoming angle $\theta_i$.

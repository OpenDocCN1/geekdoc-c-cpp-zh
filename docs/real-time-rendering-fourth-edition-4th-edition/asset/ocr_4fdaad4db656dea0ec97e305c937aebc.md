![](bbox=[0.326, 0.183, 0.715, 0.347])

Figure 9.19. Reflection at a planar surface. The light vector l is reflected around the normal n in order to generate r. First, l is projected onto n, and we get a scaled version of the normal: (n · l)n. We then negate l, and add two times the projected vector to obtain the reflection vector.

As discussed in Section 9.1.3, reflection and refraction are affected by the refractive index of the two substances on either side of the plane. We will continue to use the notation from that discussion. The value n1 is the refractive index of the substance “above” the interface, where incident and reflected light propagate, and n2 is the refractive index of the substance “below” the interface, where the refracted light propagates.

The Fresnel equations describe the dependence of F on \(\theta_i\), n1, and n2. Rather than present the equations themselves, which are somewhat complex, we will describe their important characteristics.

# 9.5.1 External Reflection

External reflection is the case where n1 < n2. In other words, the light originates on the side of the surface where the refractive index is lower. Most often, this side contains air, with a refractive index of approximately 1.003. We will assume n1 = 1 for simplicity. The opposite transition, from object to air, is called internal reflection and is discussed later in Section 9.5.3.

For a given substance, the Fresnel equations can be interpreted as defining a reflectance function \(F(\theta_i)\), dependent only on incoming light angle. In principle, the value of \(F(\theta_i)\) varies continuously over the visible spectrum. For rendering purposes its value is treated as an RGB vector. The function \(F(\theta_i)\) has the following characteristics:

+   - When \(\theta_i = 0^\circ\), with the light perpendicular to the surface (l = n), \(F(\theta_i)\) has a value that is a property of the substance. This value, F0, can be thought of as the characteristic specular color of the substance. The case when \(\theta_i = 0^\circ\) is called normal incidence.
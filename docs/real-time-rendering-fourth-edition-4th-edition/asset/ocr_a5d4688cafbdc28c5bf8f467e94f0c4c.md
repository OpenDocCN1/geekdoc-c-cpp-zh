to 0. Using the x+ notation introduced in Section 1.2, which means clamping negative values to zero, we have

c_shaded = f_unlit(n, v) + \sum_{i=1}^n (l_i \cdot n)^+ c_light f_lit(l_i, n, v). (5.6)

Shading models that support multiple light sources will typically use one of the structures from Equation 5.5, which is more general, or Equation 5.6, which is required for physically based models. It can be advantageous for stylized models as well, since it helps ensure an overall consistency to the lighting, especially for surfaces that are facing away from the light or are shadowed. However, some models are not a good fit for that structure; such models would use the structure in Equation 5.5.

The simplest possible choice for the function f_lit() is to make it a constant color,

f_lit() = c_surface. (5.7)

which results in the following shading model:

c_shaded = f_unlit(n, v) + \sum_{i=1}^n (l_i \cdot n)^+ c_light, c_surface. (5.8)

The lit part of this model corresponds to the Lambertian shading model, after Johann Heinrich Lambert [967], who published it in 1760! This model works in the context of ideal diffusely reflecting surfaces, i.e., surfaces that are perfectly matte. We present here a somewhat simplified explanation of Lambert's model, which will be covered with more rigor in Chapter 9. The Lambertian model can be used by itself for simple shading, and it is a key building block in many shading models.

We can see from Equations 5.3-5.6 that a light source interacts with the shading model via two parameters: the vector l pointing toward the light and the light color c_light. There are various different types of light sources, which differ primarily in how these two parameters vary over the scene.

We will next discuss several popular types of light sources, which have one thing in common: At a given surface location, each light source illuminates the surface from only one direction l. In other words, the light source, as seen from the shaded surface location, is an infinitesimally small point. This is not strictly true for real-world lights, but most light sources are small relative to their distance from illuminated surfaces, making this a reasonable approximation. In Sections 7.1.2 and 10.1, we will discuss light sources that illuminate a surface location from a range of directions, i.e., “area lights.”

# 5.2.1 Directional Lights

Directional light is the simplest model of a light source. Both l and c_light are constant over the scene, except that c_light may be attenuated by shadowing. Directional lights
# Understanding directional light

A directional light simulates a light source that is infinitely far away, such as the sun or moon. As a result, all light rays from a directional light are parallel, and the light's intensity remains consistent throughout the scene, unaffected by distance.

The key characteristics of directional lights are:

+   - Parallel light rays: Since the light source is considered infinitely far away, all rays are parallel to each other.
+   - Constant intensity: The light intensity does not decrease with distance, making it uniform across the entire scene.
+   - Defined by direction: Directional lights are specified by a direction vector, indicating where the light is coming from, rather than a specific position.

The lighting effect of a directional light on a surface is commonly calculated using the Lambertian reflection model (diffuse shading). Here's the basic calculation:

+   - Surface normal vector (N): The normal vector perpendicular to the surface at a particular point.
+   - Light direction vector (L): The normalized direction from which the directional light is coming, typically constant across the scene.
+   - Diffuse reflection: The diffuse component of the lighting is calculated using the dot product between the surface normal and the light direction:

```
Diffuse Intensity = max(0, dot(N,-L));
```

This gives a value between 0 and 1, representing the brightness at that point.

+   - Final color: This intensity value is then multiplied by the light color and surface color to get the final color at that point.

In video game graphics rendering, since the sun and moon are far away, their light can be modeled as directional light in outdoor scenes.
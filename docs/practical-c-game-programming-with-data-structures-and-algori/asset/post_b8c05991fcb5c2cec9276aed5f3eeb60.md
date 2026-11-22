
## Understanding directional light

A directional light simulates a light source that is infinitely far away, such as the sun or moon. As a result, all light rays from a directional light are parallel, and the light's intensity remains consistent throughout the scene, unaffected by distance.

The key characteristics of directional lights are:

- Parallel light rays: Since the light source is considered infinitely far away, all rays are parallel to each other.
- Constant intensity: The light intensity does not decrease with distance, making it uniform across the entire scene.
- Defined by direction: Directional lights are specified by a direction vector, indicating where the light is coming from, rather than a specific position.

The lighting effect of a directional light on a surface is commonly calculated using the Lambertian reflection model (diffuse shading). Here's the basic calculation:

- Surface normal vector (N): The normal vector perpendicular to the surface at a particular point.
- Light direction vector (L): The normalized direction from which the directional light is coming, typically constant across the scene.
- Diffuse reflection: The diffuse component of the lighting is calculated using the dot product between the surface normal and the light direction:

```
Diffuse Intensity = max(0, dot(N,-L));
```

This gives a value between 0 and 1, representing the brightness at that point.

- Final color: This intensity value is then multiplied by the light color and surface color to get the final color at that point.

In video game graphics rendering, since the sun and moon are far away, their light can be modeled as directional light in outdoor scenes.

Demo6LightShader demonstrates how to implement directional light in a shader:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_216_0.png)

Figure 6.4 – Directional light shader demo

The input vertex attributes required for calculating directional lighting are the vertex's world-space position, normal vector, and texture coordinates (for texture-mapped objects):

```
layout(location = 0) in vec3 vertexPosition;
layout(location = 2) in vec3 vertexNormal;
layout(location = 1) in vec2 vertexTexCoord;
```

Next, to calculate directional lighting, the required input vertex attributes are the vertex's world-space position, its normal vector, and texture coordinates (if the object uses a texture map):

```
uniform mat4 matModel;
uniform mat4 matView;
uniform mat4 matProjection;
```

However, we also need to know the color and direction of our directional light source:

```
uniform vec3 lightDirection; // Directional Light direction (normalized)
uniform vec3 lightColor; // Color of the directional light
```

The data we are going to pass to the fragment program is the world-space position, normal, and directional light. We will calculate the final lighting intensity in the fragment program:

```glsl
// Output to fragment shader
out vec3 FragPosition;
out vec3 FragNormal;
out vec3 directionalLight;

void main() {
  // Transform vertex position to world space
  fragPosition=vec3(matModel*vec4(vertexPosition, 1.0));
  // Transform the normal to world space and normalize
  fragNormal=mat3(transpose(inverse(matModel)))*vertexNormal;
  // Calculate the diffuse of directional lighting
  float diff = max(dot(fragNormal, -lightDirection), 0.0);
  directionalLight = lightColor * diff;
  // Transform vertex position for final position in screen space
  gl_Position=matProjection*matView*vec4(FragPosition,1.0);
}
```

The preceding code computes the normal and directional light and passes the value to the fragment program. In the fragment program, we calculate the final projected pixel color affected by the directional light:

```glsl
#version 330
in vec3 directionalLight; // Input from vertex shader
uniform vec4 colDiffuse; // The base color of the object
out vec4 fragColor; // Output color
void main() {
  // Apply lighting to the base color
  fragColor = vec4(colDiffuse.rgb * directionalLight, colDiffuse.a);
}
```

The last part of the fragment program calculates the gamma correction. It adjusts color values to account for the non-linear way human eyes perceive light. It's a power-law transformation applied to color data, particularly in RGB, to match the values to how humans perceive them:

```glsl
//Calculate gamma correction
fragColor = pow(fragColor, vec4(1.0/2.2));
}
```

Directional lighting works well for outdoor 3D scenes. However, it doesn't work well for confined spaces where light should fade. We will introduce another type of light source for those: point lights.

## Understanding point lights

A point light simulates a small, localized light source, such as a light bulb, candle, or torch. Light from a point light radiates in all directions, and its intensity decreases with distance, simulating how light behaves in real life.

The key characteristics of point light are:

- **Omnidirectional**: A point light emits light equally in all directions from a single point.
- **Attenuation**: Light intensity decreases with distance, typically following an inverse square law. This effect, known as attenuation, makes nearby objects appear brighter than distant ones.
- **Defined by position**: Unlike directional light, point lights are specified by a position in 3D space, affecting objects differently based on their distance from the light.

Point light calculations include both diffuse reflection and attenuation:

- **Surface normal vector (N)**: The normal vector perpendicular to the surface at the illuminated point.
- **Light direction vector (L)**: The vector from the point on the surface to the light source, normalized to a unit vector.
- **Distance**: The distance between the surface point and the light source.
- **Attenuation**: Attenuation is often modeled using an inverse square law:

```
float attenuation = 1.0 / (distance * distance);
```

or with more customizable formulas, such as:

```
float att = 1.0 / (constant + 0.5 * distance + 0.25 * (distance * distance));
```

- **Diffuse reflection**: The diffuse component is calculated using the Lambertian reflection model as with directional light, but with the additional attenuation factor:

```
Diffuse Intensity=max(0,dot(N,L))xAttenuation
```

- **Final color**: The resulting intensity is multiplied by the light color and surface color.

Let's change Demo6LightShader a bit to support the point light. This time, we load a different fragment shader program to calculate point lighting:

```
shader = LoadShader(".../resources/shaders/glsl330/light_point.vs",
    ".../resources/shaders/glsl330/light_point.fs");
//...
SetShaderValue(shader, locLightPosition, &Position, SHADER_UNIFORM_VEC3);
// if light position move
```

The light is circular around the character and you can see the change of lighting effect.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_219_0.png)

Figure 6.5 - Point light demo

When the light moves around, you can see the difference. The intensity of light changes according to the distance from the object to the light position.

## Rendering with multiple lights

So far, our scene has only used a single light source. However, in real game scenes, it's common to have multiple light sources, including a combination of directional lights and point lights. In such cases, all lighting calculations must take multiple sources into account.

raylib's rlights module provides support for multiple light sources. It includes both a vertex shader and a fragment shader specifically for lighting calculations. To use it, you need to include the rlights.h header in your main program. The rlights.h header defines a Light structure, which stores information such as the position, direction, type, and properties of each light. It supports both directional and point lights. It also supplies its own vertex and fragment programs. The vertex program is located at resources/shaders/glsl330/lighting.vs, while the corresponding fragment program is at resources/shaders/glsl330/lighting.fs (https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/resources/shaders/glsl330).

The demo project Demo6Light is ported from raylib's lighting sample code to Knight. It shows how to use the rlights module. In this example shown in Figure 6.6, four light sources are used in the scene. By holding the right mouse button, you can rotate the camera and observe how the lighting affects the surface of the robot model from different angles. Pressing Y, R, G, and B toggles each individual light source on or off, letting you see how each one contributes to the final lighting effect.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_220_0.png)

Figure 6.6 - Rendering with multiple light sources

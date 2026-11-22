Since the light camera's clip space ranges from -1 to 1, it differs from the texture map's UV coordinate range of 0 to 1. To address this, we need to shift and scale the value range, enabling the texture map sampler to locate the depth value at the corresponding position:

```
// Transform from [-1, 1] range to [0, 1] range
fragPosLightSpace.xyz = (fragPosLightSpace.xyz + 1.0f) / 2.0f;
vec2 sampleCoords = fragPosLightSpace.xy;
```

Now we can use a texture map sampler to get the depth value:

```
float sampleDepth = texture(shadowMap, sampleCoords).r;
float curDepth = fragPosLightSpace.z;
if (curDepth > sampleDepth)
finalColor = vec4(0.0, 0.0, 1.0);
```

By comparing the current pixel's depth with the stored depth, we can determine if the pixel is in shadow. If the current depth is greater than the stored depth, it means the vertex is blocked by another object and cannot be seen by the light source:

```
if (curDepth > sampleDepth)
finalColor = vec4(0,0,0,1); //under shadow
```

Before you run the Demo7PCFShadow project, we want to make a small temporary change to one line of the code. We want to show you how we refine the same shadow mapping fragment program and fix some issues along the way.

Now let's open ShadowMapRenderPass.cpp. In the function Create(), we use LoadShader() to load the fragment program shadowmap-pcf.fs by default.

We have 3 different versions of the same fragment programs:

+   - shadowmap.fs: First try rendering shadow, but with unwanted visual defects.
+   - shadowmap-bias.fs: Improved version to fix shadow acne effects.
+   - shadowmap-pcf.fs: Final version with soft shadow rendering.

Let's change to the first version of the fragment program shadowmap.fs, as follows:

```
shadowShader = LoadShader(".../.../resources/shaders/glsl330/shadowmap.vs",
".../.../resources/shaders/glsl330/shadowmap.fs");
```
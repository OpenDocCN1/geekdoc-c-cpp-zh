Now we get the first working shadow map demo:

![](bbox=[0.13, 0.12, 0.87, 0.3])

Figure 7.4 - The shadow mapping with acne effect

Yes! We see shadow now but with very strange black triangle strips appearing on the surface of all objects.

However, this strange artifact, known as **shadow acne**, is caused by precision errors in depth calculations. A common technique to mitigate this issue is to apply a bias value.

The Shadowmap-bias.fs is our second implementation to apply a bias for mitigating the precision error. There are several ways to determine this bias, the most common one of which is the **slope-scaled bias**—a bias proportional to the angle between the surface normal and the light direction:

```
float bias = max(0.0002 * (1.0 - dot(normal, 1)), 0.00002) + 0.0001;
```

Then, compare the depth value with bias:

```
if (curDepth - bias > sampleDepth)
finalcolor = vec4(0, 0, 0, 1);
```

Now please open ShadowMapRendererPass.cpp and replace the fragment program shadowmap.fs with shadowmap-bias.fs in line 17:

```
shadowShader = LoadShader(".../resources/shaders/glsl330/shadowmap.vs",
".../resources/shaders/glsl330/shadowmap-bias.fs");
```

Save the changes and run the project again. Now it looks a lot better:
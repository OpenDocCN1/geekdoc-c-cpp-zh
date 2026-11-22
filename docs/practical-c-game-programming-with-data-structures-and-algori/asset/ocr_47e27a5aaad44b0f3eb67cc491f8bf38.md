![](bbox=[0.136, 0.096, 0.869, 0.442])

Figure 7.5 – The shadow edge is too sharp

The edges of the shadow currently appear too sharp, which can make them look unnatural. To enhance the visual quality, we can soften the shadow edges.

# Softening the shadow edges

A commonly used technique in real-time applications is Percentage-Closer Filtering (PCF) shadow mapping to soften the edges of shadows. This approach averages the shadow value of the current pixel with those of its neighboring pixels.

For this implementation, we average the surrounding 8 pixels along with the center pixel, resulting in a total of 9 pixels. The code needs to be refined using a double loop:

```
vec2 texelSize = vec2(1.0f / float(shadowMapResolution));
for (int x = -1; x <= 1; x++)
for (int y = -1; y <= 1; y++) {
float sampleDepth = texture(shadowMap, sampleCoords + texelSize *
vec2(x, y)).r;
if (curDepth - bias > sampleDepth) shadowCounter++;
}
finalColor = mix(finalColor, vec4(0,0,0,1), float(shadowCounter) /
float(numSamples));
```
+   4. “Release Objects” (page 122)

# Set Up a CGFunction Object to Compute Color Values

There is no difference between writing functions to compute color values for radial and axial gradients. In fact, you can follow the instruction outlined for axial gradients in “Set Up a CGFunction Object to Compute Color Values” (page 115). Listing 8-12 calculates color so that the color components vary sinusoidally, with a period based on frequency values declared in the function. The result seen in Figure 8-12 (page 120) is quite different from the colors shown in Figure 8-11 (page 115). Despite the differences in color output, the code in Listing 8-12 is similar to Listing 8-6 (page 116) in that each function follows the same prototype. Each function takes one input value and calculates N values, one for each color component of the color space plus an alpha value.

# Listing 8-12 Computing color component values

```
static void myCalculateShadingValues (void *info,
    const float *in,
    float *out)
{
    size_t k, components;
    double frequency[4] = { 55, 220, 110, 0 };
    components = (size_t)info;
    for (k = 0; k < components - 1; k++)
    *out++ = (1 + sin(in * frequency[k]))/2;
    *out++ = 1; // alpha
}
```

Recall that after you write a color computation function, you need to create a CGFunction object, as described for axial values in “Set Up a CGFunction Object to Compute Color Values” (page 115).

# Create a CGShading Object for a Radial Gradient

To create a CGShading object or a radial gradient, you call the function CGShadingCreateRadial, as shown in Listing 8-13, passing a color space, starting and ending points, starting and ending radii, a CGFunction object, and Boolean values to specify whether to fill the area beyond the starting and ending points of the gradient.

# Listing 8-13 Creating a CGShading object for a radial gradient

```
CGPoint startPoint, endPoint;
float startRadius, endRadius;

startPoint = CGPointMake(0.25,0.3);
startRadius = .1;
endPoint = CGPointMake(.7,0.7);
endRadius = .25;
colorspace = CGColorSpaceCreateDeviceRGB();
myShadingFunction = myGetFunction();
CGShadingCreateRadial (colorspace,
    startPoint,
    startRadius,
    endPoint,
    endRadius,
    myShadingFunction,
```
# Listing 8-6 Computing color component values

```
static void myCalculateShadingValues (void *info,
                                      const float *in,
                                      float *out)
{
    float v;
    size_t k, components;
    static const float c[] = {1, 0, .5, 0 };

    components = (size_t)info;

    v = *in;
    for (k = 0; k < components -1; k++)
        *out++ = c[k] * v;
    *out++ = 1;
}
```

After you write your callback to compute color values, you package it as part of a CGFunction object. It’s the CGFunction object you supply to Quartz when you create a CGShading object. Listing 8-7 shows a function that creates a CGFunction object that contains the callback from Listing 8-6. A detailed explanation for each numbered line of code appears following the listing.

# Listing 8-7 Creating a CGFunction object

```
static CGFunctionRef myGetFunction (CGColorSpaceRef colorspace) // 1
{
    size_t components;
    static const float input_value_range [2] = { 0, 1 };
    static const float output_value_ranges [8] = { 0, 1, 0, 1, 0, 1, 0, 1 };
    static const CGFunctionCallBacks callbacks = { 0, // 2
        &myCalculateShadingValues,
        NULL };

    components = 1 + CGColorSpaceGetNumberOfComponents (colorspace); // 3
    return CGFunctionCreate ((void *) components, // 4
        1, // 5
        input_value_range, // 6
        components, // 7
        output_value_ranges, // 8
        &callbacks); // 9
}
```

Here’s what the code does:

+   1. Takes a color space as a parameter.
+   
+   2. Declares a callbacks structure and fills it with the version of the structure (0), a pointer to your color component calculation callback, and NULL for the optional release function.
+   
+   3. Calculates the number of color components in the color space and increments the value by 1 to account for the alpha value.
> > Note: You can also use blend modes to composite two images or to composite an image over any content that's already drawn to the graphics context. “Using Blend Modes with Images” (page 151) provides information on how to use blend modes to composite images and shows the results of applying blend modes to two images.

# Normal Blend Mode

Because normal blend mode is the default blend mode, you call the function CGContextSetBlendMode with the constant kCGBlendModeNormal only to reset the blend mode back to the default after you’ve used one of the other blend mode constants. Figure 3-15 shows the result of painting Figure 3-13 (page 56) over using normal blend mode.

**Figure 3-15** Rectangles painted using normal blend mode

![](bbox=[0.17, 0.34, 0.39, 0.51])

# Multiply Blend Mode

Multiply blend mode specifies to multiply the foreground image samples with the background image samples. The resulting colors are at least as dark as either of the two contributing sample colors. Figure 3-16 shows the result of painting Figure 3-13 (page 56) over Figure 3-14 (page 56) using multiply blend mode. To use this blend mode, call the function CGContextSetBlendMode with the constant kCGBlendModeMultiply.

**Figure 3-16** Rectangles painted using multiply blend mode

![](bbox=[0.17, 0.67, 0.39, 0.84])
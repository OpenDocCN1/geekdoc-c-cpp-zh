# 7.11.2 Image Compositing

The most straightforward use of \(\alpha\) blending is to combine and display several images that exist as pixel maps or equivalently, as sets of data that have been rendered independently. In this case, we can regard each image as a radiant object that contributes equally to the final image. Usually, we wish to keep our RGB colors between 0 and 1 in the final image, without having to clamp those values greater than 1. Hence, we can either scale the values of each image or use the source and destination blending factors.

Suppose that we have \(n\) images that should contribute equally to the final display. At a given pixel, image \(i\) has components \(C_i \alpha_i\). Here, we are using \(C_i\) to denote the color triplet \((R_i, G_i, B_i)\). If we replace \(C_i\) by \(\frac{1}{n} C_i\) and \(\alpha_i\) by \(\frac{\alpha_i}{n}\), then we can simply add each image into the frame buffer (assuming the frame buffer is initialized to black with an \(\alpha = 0\)). Alternately, we can use a source blending factor of \(\frac{1}{n}\) by setting the \(\alpha\) value for each pixel in each image to be \(\frac{1}{n}\), and using 1 for the destination blending factor and \(\alpha\) for the source blending factor. Although these two methods produce the same image, if the hardware supports compositing, the second may be more efficient. Note that if \(n\) is large, blending factors of the form \(\frac{1}{n}\) can lead to significant loss of color resolution. Recent frame buffers support floating point arithmetic and thus can avoid this problem.

# 7.11.3 Blending and Compositing in OpenGL

The mechanics of blending in OpenGL are straightforward. We enable blending by

```
glEnable(GL_BLEND);
```

Then we set up the desired source and destination factors by

```
glBlendFunc(source_factor, destination_factor);
```

OpenGL has a number of blending factors defined, including the values 1 (GL_ONE) and 0 (GL_ZERO), the source \(\alpha\) and \(1-\alpha\) (GL_SRC_ALPHA and GL_ONE_MINUS_SRC_ALPHA), and the destination \(\alpha\) and \(1-\alpha\) (GL_DST_ALPHA and GL_ONE_MINUS_DST_ALPHA). The application specifies the desired options and then uses RGBA color.

The major difficulty with compositing is that for most choices of the blending factors the order in which we render the polygons affects the final image. For example, many applications use the source \(\alpha\) as the source blending factor and \(1-\alpha\) for the destination factor. The resulting color and opacity are

```
(R_d, G_d, B_d, \alpha_d) = (\alpha_s R_s + (1 - \alpha_s)R_d, \alpha_s G_s + (1 - \alpha_s)G_d, \alpha_s B_s
+ (1 - \alpha_s)B_d, \alpha_s \alpha_d + (1 - \alpha_s)\alpha_d).
```

This formula ensures that neither colors nor opacities can saturate. However, the resulting color and \(\alpha\) values depend on the order in which the polygons are rendered.
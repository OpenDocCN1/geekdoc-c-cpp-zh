![](bbox=[0.075, 0.125, 0.265, 0.255])

FIGURE 7.2 OpenGL frame buffer.

of digital data between processor memory and the frame buffer. If the application programmer also knows the internal format of how data are stored in any of the buffers, she can often write application programs that execute more efficiently.

# 7.2 DIGITAL IMAGES

Before we look at how the graphics system can work with digital images through pixel and bit operations, let's first examine what we mean by a digital image. Within our programs, we generally work with images that are arrays of pixels. These images can be of a variety of sizes and data types, depending on the type of image with which we are working. For example, if we are working with RGB images, we usually represent each of the color components with 1 byte whose values range from 0 to 255. Thus, we might declare a 512 × 512 image in our application program as

```
GLubyte myimage[512][512][3];
```

or, if we are using a floating-point representation,

```
typedef vec3 color3;
color3 myimage[512][512];
```

If we are working with monochromatic or luminance images, each pixel represents a gray level from black (0) to white (255), so we would use

```
GLubyte myimage[512][512];
```

2. Most references often use the term image instead of digital image. This terminology can be confused with using the term image to refer to the result of combining geometric objects and a camera, through the projection process, to obtain what we have called an image. In this chapter, the context should be clear so that there should not be any confusion.
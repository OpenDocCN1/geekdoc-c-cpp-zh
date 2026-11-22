# 3.15.8 IMAGE PROCESSING WITH OPENCL

In this chapter, we will demonstrate how to perform a simple graphics operation using OpenCL in the C language. The task at hand will be to take an image, invert its colors using OpenCL, and write the result to a new image file.

We will be using the STB Image Library for loading and saving images in our application. To accomplish this, you need to include the "stb_image.h" and "stb_image_write.h" headers in your project. These are header-only libraries that you can download from the [STB library GitHub page] (https://github.com/nothings/stb).

# The Code

Here is the complete C code that performs this operation:

# C:

```
#include <stdio.h>
#include <stdlib.h>
#include <CL/cl.h>
#include <math.h>

#define STB_IMAGE_IMPLEMENTATION
#include <stb_image.h>

#define STB_IMAGE_WRITE_IMPLEMENTATION
#include <stb_image_write.h>
```
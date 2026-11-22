# 3.13.9 IMAGE BLURRING WITH LEPTONICA LIBRARY

Image blurring, also known as image smoothing or image convolution, is a common technique in image processing to reduce noise and create a softer appearance in an image. In this chapter, we will explore how to perform image blurring using the C language and the Leptonica library.

Let's examine the complete code that demonstrates image blurring using Leptonica:

```
#include <stdio.h>
#include <stdlib.h>
#include "allheaders.h"

int main()
{
    PIX *image, *blurredImage;

    // Load the image
    image = pixRead("input_image.jpg");
    if (image == NULL) {
        fprintf(stderr, "Failed to load input image.\n");
        return 1;
    }

    // Perform image blurring
    blurredImage = pixBlockconv(image, 3, 3);
```
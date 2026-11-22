# 3.13.11 CONVERTING TO GRAYSCALE WITH LEPTONICA LIBRARY

Leptonica provides functions for converting images to grayscale. The main function to use is `pixConvertRGBToLuminance()`, which converts an RGB image to grayscale using a specific weighted average of the RGB values. Here's a simple example of how you can use it:

C:

```
#include "allheaders.h"

int main() {
    PIX *pixs, *pixd;

    /* Load the source image. */
    pixs = pixRead("source.png");
    if (pixs == NULL) {
        fprintf(stderr, "failed to load image\n");
        return 1;
    }

    /* Convert to grayscale. */
    pixd = pixConvertRGBToLuminance(pixs);
    if (pixd == NULL) {
        fprintf(stderr, "failed to convert image\n");
        pixDestroy(&pixs);
        return 1;
    }
}
```
# 3.13.10 BRIGHTNESS ADJUSTMENT WITH LEPTONICA LIBRARY

Brightness adjustment can be achieved with Leptonica library using the `pixGammaTRC` function, which can adjust the gamma value of an image. The gamma value is related to the brightness of an image. Here is a simple C code snippet demonstrating this:

C:

```
#include "allheaders.h"

int main() {
    PIX *pixs, *pixd;

    /* Load the source image. */
    pixs = pixRead("input.png");
    if (pixs == NULL) {
        fprintf(stderr, "failed to load image\n");
        return 1;
    }

    /* Adjust the brightness (gamma). */
    pixd = pixGammaTRC(NULL, pixs, 1.50, 0, 255);
    if (pixd == NULL) {
        fprintf(stderr, "failed to adjust brightness\n");
        pixDestroy(&pixs);
        return 1;
    }
}
```
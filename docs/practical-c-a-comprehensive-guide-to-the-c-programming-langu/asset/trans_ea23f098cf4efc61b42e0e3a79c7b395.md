

我们使用 `pixClearAll` 将整个 `translatedImage` 设置为白色。最后，调用 `pixRasterop` 函数执行平移操作，使用指定的平移偏移量、原始图像的尺寸、`PIX_SRC` 操作来复制源图像，以及源图像本身。

- 5. 保存平移后的图像：我们使用 `pixWrite` 函数将平移后的图像保存到文件。在此示例中，我们将图像保存为名为 "translated_image.png" 的 PNG 文件。如果保存操作失败，将显示错误消息。

- 6. 清理：为防止内存泄漏，我们使用 `pixDestroy` 销毁 `image` 和 `translatedImage` 结构。

我们探讨了如何使用 Leptonica 库在 C 语言中执行图像平移。我们学习了如何加载图像、指定平移偏移量、执行平移、保存平移后的图像以及清理已分配的内存。现在，您可以将这些知识应用到自己的 C 项目中，执行图像平移，为各种图像处理任务打开可能性。

## 3.13.8 使用 LEPTONICA 库进行图像锐化

图像锐化是一种用于增强图像中边缘和细节的技术。它有助于使图像看起来更清晰、更锐利。在本章中，我们将探讨如何使用 C 语言和 Leptonica 库执行图像锐化。

让我们查看使用 Leptonica 演示图像锐化的完整代码：

```c
#include <stdio.h>
#include <stdlib.h>
#include "allheaders.h"

int main()
{
    PIX *image, *sharpenedImage;

    // Load the image
    image = pixRead("input_image.jpg");
    if (image == NULL) {
        fprintf(stderr, "Failed to load input image.\n");
        return 1;
    }

    // Perform image sharpening
    sharpenedImage = pixUnsharpMasking(image, 3, 0.5);
    if (sharpenedImage == NULL) {
        fprintf(stderr, "Failed to sharpen image.\n");
        pixDestroy(&image);
        return 1;
    }

    // Save the sharpened image
    if (pixWrite("sharpened_image.jpg", sharpenedImage, IFF_JFIF_JPEG) != 0) {
        fprintf(stderr, "Failed to save sharpened image.\n");
    }

    // Clean up
    pixDestroy(&image);
    pixDestroy(&sharpenedImage);

    return 0;
}
```

- 1. 包含必要的头文件：我们首先包含所需的头文件：`stdio.h`、`stdlib.h` 和 `"allheaders.h"`。`"allheaders.h"` 头文件提供对 Leptonica 库函数和数据结构的访问。

- 2. 加载输入图像：我们使用 Leptonica 的 `pixRead` 函数将输入图像加载到名为 `image` 的 `PIX` 结构中。如果图像加载失败，将显示错误消息，并且程序将以非零返回码退出。

- 3. 执行图像锐化：要执行图像锐化，我们使用 `pixUnsharpMasking` 函数，该函数的参数说明如下：

**image：** 此参数表示您要锐化的原始输入图像。它是 PIX* 类型，是 Leptonica 用于存储图像数据的结构。在提供的代码中，image 是使用 pixRead 函数从文件 "input_image.jpg" 加载的输入图像。

**halfwidth：** halfwidth 参数指定用于计算图像模糊版本的平滑滤波器的半宽度。此模糊版本从原始图像中减去，以增强边缘和细节。较大的 halfwidth 值会产生更强的平滑效果。在提供的代码中，使用值 3 作为 halfwidth 参数。

**fract：** fract 参数决定锐化效果的强度。它控制从原始图像中减去的模糊图像的比例。较高的 fract 值会增加锐化强度，而较低的值会产生更微妙的效果。在提供的代码中，使用值 0.5 作为 fract 参数。

通过调整 halfwidth 和 fract 的值，您可以控制应用于图像的锐化程度。尝试不同的参数值可以帮助根据输入图像的特性实现所需的锐化效果。

- 4. 保存锐化后的图像：我们使用 `pixWrite` 函数将锐化后的图像保存到文件。在此示例中，我们将图像保存为名为 "sharpened_image.jpg" 的 JPEG 文件。如果保存操作失败，将显示错误消息。

- 5. 清理：为防止内存泄漏，我们使用 `pixDestroy` 销毁 `image` 和 `sharpenedImage` 结构。

我们探讨了如何使用 Leptonica 库在 C 语言中执行图像锐化。我们学习了如何加载图像、执行锐化操作、保存锐化后的图像以及清理已分配的内存。

## 3.13.9 使用 LEPTONICA 库进行图像模糊

图像模糊，也称为图像平滑或图像卷积，是图像处理中一种常见的技术，用于减少噪声并使图像呈现更柔和的外观。在本章中，我们将探讨如何使用 C 语言和 Leptonica 库执行图像模糊。

让我们查看使用 Leptonica 演示图像模糊的完整代码：

```c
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
    if (blurredImage == NULL) {
        fprintf(stderr, "Failed to blur image.\n");
        pixDestroy(&image);
        return 1;
    }

    // Save the blurred image
    if (pixWrite("blurred_image.jpg", blurredImage, IFF_JFIF_JPEG) != 0) {
        fprintf(stderr, "Failed to save blurred image.\n");
    }

    // Clean up
    pixDestroy(&image);
    pixDestroy(&blurredImage);

    return 0;
}
```

- 1. 包含必要的头文件：我们首先包含所需的头文件：`stdio.h`、`stdlib.h` 和 `"allheaders.h"`。`"allheaders.h"` 头文件提供对 Leptonica 库函数和数据结构的访问。

- 2. 加载输入图像：我们使用 Leptonica 的 `pixRead` 函数将输入图像加载到名为 `image` 的 `PIX` 结构中。如果图像加载失败，将显示错误消息，并且程序将以非零返回码退出。

- 3. 执行图像模糊：要执行图像模糊，我们使用 `pixBlockconv` 函数。它接受原始图像、模糊核的宽度和高度，并返回模糊后的图像作为 `PIX` 结构。在提供的代码中，使用 3x3 的核大小。

- 4. 保存模糊后的图像：我们使用 `pixWrite` 函数将模糊后的图像保存到文件。在此示例中，我们将图像保存为名为 "blurred_image.jpg" 的 JPEG 文件。如果保存操作失败，将显示错误消息。

- 5. 清理：为防止内存泄漏，我们使用 `pixDestroy` 销毁 `image` 和 `blurredImage` 结构。

在本章中，我们探讨了如何使用 Leptonica 库在 C 语言中执行图像模糊。我们学习了如何加载图像、执行模糊操作、保存模糊后的图像以及清理已分配的内存。

## 3.13.10 使用 LEPTONICA 库进行亮度调整

亮度调整可以使用 Leptonica 库的 `pixGammaTRC` 函数实现，该函数可以调整图像的伽马值。伽马值与图像的亮度相关。以下是一个演示此功能的简单 C 代码片段：

```c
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


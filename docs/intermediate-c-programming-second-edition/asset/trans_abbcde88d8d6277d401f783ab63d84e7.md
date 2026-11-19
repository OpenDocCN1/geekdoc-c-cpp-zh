

![](img/53ef1200f60fbd6d474acc5e9724d107_379_0.png)

**图 26.1:** (a) RGB 颜色空间，展示了原色及其混合。白色由三种原色混合而成。颜色滤镜：(b) 原始图像，(c) 仅红色，(d) 仅绿色，(e) 仅蓝色。

## 26.2 图像像素和颜色

在此 BMP 文件格式中，每个像素使用三个字节表示可见光谱的三种原色：红色、绿色和蓝色。这通常被称为 RGB 颜色空间。存在其他颜色空间，并用于各种目的。另一种常见的颜色空间是 HSV（色调、饱和度和明度），它对某些类型的图像分析很有用。BMP 图像在 RGB 颜色空间中存储其像素。RGB 是一种加色颜色空间：红色和绿色混合为黄色；红色和蓝色混合为品红；绿色和蓝色混合为青色。白色由三种颜色组合而成。本节解释了几种处理 BMP 图像的方法。图 26.1 至 26.5 位于彩色插页中。

图像的颜色存储在 data 属性中。每个像素使用三个连续字节。例如，第一个像素使用前三个字节：data[0]、data[1] 和 data[2]。第二个像素使用 data[3]、data[4] 和 data[5]。在三个元素中，第一个字节表示蓝色，第二个表示绿色，第三个表示红色。因此，顺序实际上是 BGR，从较小的索引开始。每个 data 元素是一个字节，其值在 0 到 255 之间（包含 0 和 255）。值越大，颜色越亮。如果给定像素是纯蓝色，则第一个元素（像素三元组中的第一个元素）非零，其他两个元素为零。如果给定像素是纯红色，则红色元素非零，其他两个元素均为零。如果所有三个元素都是 255，则该像素是最亮的白色。如果所有三个元素都是 0，则该像素是黑色。如果三个元素具有相同的值，且既不是 0 也不是 255，则该像素是灰色。较小的值会产生更深的灰色。

尽管图像是二维的，但 data 将像素存储在一维数组中，因为管理一维数组通常比管理二维数组更简单。每个像素都有一个 (x, y) 坐标。原点 (0, 0) 位于图像的左上角。X 坐标向右增加，Y 坐标向下增加。这与图 24.1 所示的坐标系相同。在此坐标系中，我们可以通过计算像素 (x, y) 在 data 中的索引来访问其颜色值。公式是：

```
Blue: 3 x (y x width + x) (26.1)
Green: 3 x (y x width + x) + 1 (26.2)
Red: 3 x (y x width + x) + 2 (26.3)
```

以下清单是一个头文件，声明了我们将在本章其余部分考虑的函数。

```
// CH26:bmpfunc.h

#ifndef _BMPFUNC_H_
#define _BMPFUNC_H_

#include "bmpimage.h"

// keep only one color,
// clr = 2, keep red; clr = 1, keep green; clr = 0, keep blue
void BMP_Color(BMP_Image *image, int clr);

// Invert all of the image data in a BMP image: (value = 255 - value)
void BMP_Invert(BMP_Image *image);

// calculate vertical edges using the given threshold value
void BMP_Edge(BMP_Image *image, int thresh);

// convert an RGB image to a gray-level image
void BMP_Gray(BMP_Image *image);

// calculate the histogram of each color
void BMP_Histogram(BMP_Image *image);

// make a checkerboard
void BMP_Checker(BMP_Image *image);

// mix the colors
void BMP_Mix(BMP_Image *image);

// equalize by making the darkest to and brightest to 255
void BMP_Equalize(BMP_Image *image);

#endif
```

## 26.3 颜色过滤器

第一个处理函数是颜色过滤器 BMP_Color。该方法接受一个 BMP 图像和一个 0 到 2 之间的整数。该整数指示将选择哪种颜色。如果未选择某种颜色，则将其设置为零。

```
// CH26:bmpcolor.c

#include "bmpfunc.h"

void BMP_Color(BMP_Image *image, int clr) // clr: 0- blue, 1- green, 2- red
{
  // selected color is kept, the other two colors are set to zero
  int pxl;

  for (pxl = 0; pxl < (image -> data_size); pxl ++)
  {
    // set the other color components to zero
    if ((pxl % 3) != clr) { image -> data[pxl] = 0; }
  }
}
```

图 26.1 (b)-(d) 选择一种颜色并将其他两种颜色设置为零，揭示所选颜色的贡献。如果所选颜色在原始图像中为零，则生成的像素变为黑色。例如，图 26.1 (b) 的左上角是绿色。如果选择红色或蓝色，则左上角的像素变为黑色，如图 26.1 (c) 和

![](img/53ef1200f60fbd6d474acc5e9724d107_381_0.png)

**图 26.2:** 颜色滤镜：(a)-(c) 原始图像，(d) 仅红色，(e) 仅绿色，(f) 仅蓝色。

![](img/53ef1200f60fbd6d474acc5e9724d107_381_1.png)

**图 26.3:** 颜色反转。(a),(c)：原始；(b),(d)：反转。

(d)。在大多数图像中，例如图 26.2，每个像素都是三种颜色的混合。应用颜色过滤器后，对应的颜色会凸显，而其他两种颜色被移除。

## 26.4 颜色反转

下一个方法反转每个像素的颜色。图 26.3 显示了结果。如果像素原本是红色，则像素变为青色（绿色和蓝色）。如果像素原本是蓝色，则像素变为黄色（绿色和红色）。

![](img/53ef1200f60fbd6d474acc5e9724d107_382_0.png)

**图 26.4:** 检测垂直边缘。(a) 原始图像。(b) 灰度图像。检测到的边缘使用不同的阈值。(c) 120。(d) 100。(e) 80。(f) 60。当阈值过高时，许多垂直边缘无法被检测到。当阈值过低时，会出现许多误报边缘（例如天空）。

```
```c
// bmpinvert.c
#include "bmpfunc.h"
void BMP_Invert(BMP_Image *img)
{
    int pxl;
    for (pxl = 0; pxl < (img -> data_size); pxl ++)
    {
        img -> data[pxl] = 255 - (img -> data[pxl]);
    }
}
```
```

## 26.5 边缘检测

边缘可以定义为颜色的突然变化。本书描述了一种用于检测边缘的简单算法。该算法包括以下步骤：(1) 将 RGB 值转换为灰度级。将 RGB 值转换为相应灰度级的公式为：0.2989 × 红色 + 0.5870 × 绿色 + 0.1140 × 蓝色。(2) 找出两个相邻像素之间的灰度级差异。(3) 如果差异大于阈值，则已检测到边缘。选择正确的阈值取决于许多因素。如图 26.4 所示，如果阈值过高，则某些边缘无法被检测到。如果阈值过低，则检测对噪声敏感。下面的代码给出了使用此方法检测垂直边缘的函数。如果像素属于边缘，则该像素变为白色。如果像素不属于边缘，则将像素设置为黑色。

```
// CH26:bmpedge.c
#include "bmpfunc.h"
#include <stdio.h>
static int RGB2Gray(char red, char green, char blue)
{
// this is a commonly used formula
double gray = 0.2989 * red + 0.5870 * green + 0.1140 * blue;
return (int) gray;
}
void BMP_Edge(BMP_Image *img, int thresh)
{
// create a two-dimension array for the gray level
int width = img -> width;
int height = img -> height;
char **twoDGray = malloc(sizeof(char *) * height);
int row;
int col;
for (row = 0; row < height; row ++)
{ twoDGray[row] = malloc(sizeof(char) * width); }
// convert RGB to gray
int pxl = 0;
for (row = 0; row < height; row ++)
{
for (col = 0; col < width; col ++)
{
twoDGray[row][col] = RGB2Gray(img -> data[pxl + 2],
img -> data[pxl + 1],
img -> data[pxl]);
pxl += 3;
}
}
// detect edges and save the edges in the image
pxl = 0;
for (row = 0; row < height; row ++)
{
pxl += 3; // skip the first pixel in each row
for (col = 1; col < width; col ++)
{
int diff = twoDGray[row][col] -
twoDGray[row][col - 1]; // horizontally adjacent pixels
if (diff < 0) { diff = - diff; } // take the absolute value
if (diff > thresh) // an edge, set color to white
{
img -> data[pxl + 2] = 255;
img -> data[pxl + 1] = 255;
img -> data[pxl] = 255;
}
else // not an edge, set color to black
{
img -> data[pxl + 2] = 0;
img -> data[pxl + 1] = 0;
img -> data[pxl] = 0;
}
pxl += 3;
}
}
}
```




## 添加以下 Color() 函数定义：

```cpp
COLORREF Color(int n)
{
    if(n == MaxIterations) return RGB(0, 0, 0);
    const int nColors = 16;
    switch(n % nColors)
    {
        case 0: return RGB(100,100,100);
        case 1: return RGB(100,0,0);
        case 2: return RGB(200,0,0);
        case 3: return RGB(100,100,0);
        case 4: return RGB(200,100,0);
        case 5: return RGB(200,200,0);
        case 6: return RGB(0,200,0);
        case 7: return RGB(0,100,100);
        case 8: return RGB(0,200,0);
        case 9: return RGB(0,0,200);
        case 10: return RGB(100,0,100);
        case 11: return RGB(100,0,200);
        case 12: return RGB(0,100,100);
        case 13: return RGB(0,200,100);
        case 14: return RGB(100,0,200);
        case 15: return RGB(200,0,200);
        default: return RGB(200,200,200);
    };
}
```

代码片段 Ex13_02A.cpp

此函数根据参数 n 的值为像素选择颜色，该值将由 IteratePoint() 函数返回。RGB 宏通过三个 8 位值（分别表示原色红、绿、蓝的强度）来形成一个指定颜色的 DWORD 值。每个颜色分量的值可从 0 到 255。所有值均为零会产生黑色，所有值均为 255 会产生白色。

基于 n 的颜色选择过程是任意的。我选择使用 n 除以颜色数量后的余数，因为这与我设置的 MaxIterations 值配合效果相当不错。一种更常见的方法是根据 n 的值在 0 到 MaxIterations–1 区间中的位置来选择颜色，将该区间划分为与你想要使用的颜色数量相同的等分子区间，且 MaxIterations 表示黑色。不过，这种方法在 MaxIterations 值较低时效果更好。你可以自行尝试不同的像素着色机制。

你还可以将以下 DrawSet() 定义添加到源文件中：

```cpp
void DrawSet(HWND hWnd)
{
    // Get client area dimensions, which will be the image size
    RECT rect;
    GetClientRect(hWnd, &rect);
    int imageHeight(rect.bottom);
    int imageWidth(rect.right);

    // Create bitmap for one row of pixels in image
    HDC hdc(GetDC(hWnd));           // Get device context
    HDC memDC = CreateCompatibleDC(hdc); // Get device context to draw pixels
    HBITMAP hbm = CreateCompatibleBitmap(hdc, imageWidth, 1);
    HGDIOBJ OldBmp = SelectObject(memDC, hbm); // Select bitmap into DC

    // Client area axes
    const double realMin(-2.1);     // Minimum real value
    double imaginaryMin(-1.3);      // Minimum imaginary value
    double imaginaryMax(+1.3);      // Maximum imaginary value

    // Set maximum imaginary so axes are the same scale
    double realMax(realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);

    // Get scale factors to convert pixel coordinates
    double realScale((realMax-realMin)/(imageWidth-1));
    double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));

    double cReal(0.0), cImaginary(0.0);    // Stores c components
    double zReal(0.0), zImaginary(0.0);    // Stores z components
    for(int y = 0 ; y < imageHeight ; ++y)    // Iterate over image rows
    {
        zImaginary = cImaginary = imaginaryMax - y*imaginaryScale;
        for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
        {
            zReal = cReal = realMin + x*realScale;
            // Set current pixel color based on n
            SetPixel(memDC, x, 0, Color(IteratePoint(zReal, zImaginary, cReal, cImaginary)));
        }
        // Transfer pixel row to client area device context
        BitBlt(hdc, 0, y, imageWidth, 1, memDC, 0, 0, SRCCOPY);
    }
    SelectObject(memDC, OldBmp);
    DeleteObject(hbm);    // Delete bitmap
    DeleteDC(memDC);    // and our working DC
    ReleaseDC(hWnd, hdc);    // and client area DC
}
```

此函数版本为严格的串行执行。待此版本运行正常后，我们将实现并行版本。HWND 类型的参数在函数内提供对当前窗口的访问。你需要它来获取客户区的大小，并在其上进行绘制。对 Windows API GetClientRect() 函数的调用会将你通过第一个参数指定的窗口的客户区数据，放入你作为第二个参数提供的 RECT 结构中。RECT 结构将包含窗口客户区左上角和右下角点的坐标。结构的公共成员中，left 和 top 包含左上角的 x、y 坐标，right 和 bottom 包含右下角的坐标。左上角点的坐标为 0,0，因此客户区的宽度和高度分别为 right 和 bottom。

要在客户区绘图，我们需要一个设备上下文（DC）。设备上下文是用于在窗口中绘制或显示文本的结构。你通过调用 GetDC() 函数（将要操作的窗口句柄作为参数）从 Windows 获取 DC。该函数返回一个封装窗口客户区的 DC 句柄。你不会直接将像素写入此 DC。你会先在位图中组装图像中一行的像素，然后将其传输到 DC。为此，你首先需要创建一个兼容 DC（memDC），它是内存中的 DC，其像素颜色范围与窗口客户区 DC 相同。最初，此 DC 只能存储 1x1 像素，因此你需要对其进行调整。然后，你通过调用 CreateCompatibleBitmap() 函数创建一个位图对象句柄（bmp），该位图可存储一行像素（宽度为 imageWidth，高度为 1 像素）。调用 SelectObject() 函数会将 DC 中由第一个参数指定的现有对象替换为你作为第二个参数传递的对象，因此将 bmp 选入 memDC 会使 memDC 能够容纳一行图像像素。

创建并初始化用于保存 Z 和常量 c 的变量后，你会有两个嵌套的 for 循环。外层循环遍历图像行，内层循环遍历行中的像素。

内层循环在 memDC 中组装图像的一行像素，使用 SetPixel() API 函数将每个像素设置为由 IteratePoint() 函数返回的值决定的颜色。SetPixel() 的参数为 DC、要设置的像素的 x 和 y 坐标，以及颜色。

memDC 上下文会为客户区中的每一行像素重复使用，因此在开始下一行之前，你需要使用 BitBlt() 函数（位块传输）将 memDC 的内容写入客户区 DC（hdc）。该函数的参数为目标 DC（hdc）；第一个像素的坐标；每行像素数（imageWidth）和行数（1）；源 DC（memDC）；源 DC 中第一个像素的 x 和 y 坐标（0,0）；以及光栅操作码（SRCCOPY），用于确定源像素如何与目标像素组合。

最后，嵌套循环执行完毕后，你会删除创建的位图和 DC 资源，并释放从 Windows 获取的 DC，因为它们已不再需要。

你需要添加的最后一段代码位于 WndProc() 函数中：

```cpp
case WM_PAINT:
    hdc = BeginPaint(hWnd, &ps);
    // TODO: Add any drawing code here...
    DrawSet(hWnd);
    EndPaint(hWnd, &ps);
    break;
```

你只需将 DrawSet() 的调用作为 WM_PAINT 消息的操作添加即可。

编译并运行示例后，你应能看到如图 13-2 所示的窗口。

![](img/285328c3dc38864544b261ce1963585c_897_0.png)

图 13-2

当然，在你的屏幕上，它将呈现出绚丽的彩色。曼德尔布罗特集是黑色区域。该集显然具有有限面积，因为它位于半径为 2 的圆内，但其周长是无限长的。此外，其周长的任何片段，无论多么小，也都是无限长的，因此通过缩放图像，探索该集边界的可能性是无限的。集周围的彩色区域会产生一些非常有趣的图案，尤其是在放大时。

## 尝试：使用 parallel_invoke 绘制曼德尔布罗特集

你将创建一个名为 DrawSetParallel() 的 DrawSet() 函数的新版本，但不要替换原版。在示例的源代码中保留这两个版本。在该程序的后续演进中，你将能够同时使用这两个版本。该程序版本在代码下载中为 Ex13_02B。

为了提高程序性能，你可以使用 parallel_invoke 算法同时计算两行或更多图像行，具体取决于你的机器有多少个核心或处理器。但是，由于 DC 是严格的串行设施，因此不能并行写入 DC，这是一个重大限制。这意味着 SetPixel() 和 BitBlt() 函数调用存在问题。

处理 SetPixel() 调用的一种方法是为每个并行行计算创建单独的内存 DC 和位图。如果你为传递给 parallel_invoke 的并行任务提供独立的 DC 和位图，它们可以相互不干扰地执行。我将为两个核心定义 DrawSetParallel() 函数，因为我的电脑只有两个核心。如果你有更多核心，可以相应地扩展代码。DrawSet() 并行版本的代码可能如下所示：

```cpp
void DrawSetParallel(HWND hWnd)
{
    HDC hdc(GetDC(hWnd));          // Get device context
    // Get client area dimensions, which will be the image size
    RECT rect;
    GetClientRect(hWnd, &rect);
    int imageHeight(rect.bottom);
    int imageWidth(rect.right);
    // Create bitmap for one row of pixels in image
    HDC memDC1 = CreateCompatibleDC(hdc);   // Get device context to draw pixels
    HDC memDC2 = CreateCompatibleDC(hdc);   // Get device context to draw pixels
    HBITMAP hbm1 = CreateCompatibleBitmap(hdc, imageWidth, 1);
    HBITMAP hbm2 = CreateCompatibleBitmap(hdc, imageWidth, 1);
    HGDIOBJ oldBmp1 = SelectObject(memDC1, hbm1);   // Select bitmap into DC1
    HGDIOBJ oldBmp2 = SelectObject(memDC2, hbm2);   // Select bitmap into DC2
    // Client area axes
    const double realMin(-2.1);   // Minimum real value
    double imaginaryMin(-1.3);    // Minimum imaginary value
    double imaginaryMax(+1.3);    // Maximum imaginary value
    // Set maximum real so axes are the same scale
    double realMax(realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);
    // Get scale factors to convert pixel coordinates
    double realScale((realMax-realMin)/(imageWidth-1));
    double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));
}
```


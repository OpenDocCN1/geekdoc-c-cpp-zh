

```cpp
// Lambda expression to create an image row
std::function<void(HDC&, int)> rowCalc = [&] (HDC& memDC, int yLocal)
{
    double zReal(0.0), cReal(0.0);
    double zImaginary(imaginaryMax - yLocal*imaginaryScale);
    double cImaginary(zImaginary);
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
        zReal = cReal = minReal + x*realScale;
        // Set current pixel color based on n
        SetPixel(memDC, x, 0, Color(IteratePoint(zReal, zImaginary, cReal, cImaginary)));
    }
    for(int y = 1 ; y < imageHeight ; y += 2)    // Iterate over image rows
    {
        Concurrency::parallel_invoke([&] {rowCalc(memDC1, y-1);}, [&] {rowCalc(memDC2, y);});
        // Transfer pixel rows to client area device context
        BitBlt(hdc, 0, y-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
        BitBlt(hdc, 0, y, imageWidth, 1, memDC2, 0, 0, SRCCOPY);
    }
    // If there's an odd number of rows, take care of the last one
    if(imageHeight%2 == 1)
    {
        rowCalc(memDC1, imageHeight-1);
        BitBlt(hdc, 0, imageHeight-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
    }
    SelectObject(memDC1, oldBmp1);
    SelectObject(memDC2, oldBmp2);
    DeleteObject(bmp1);    // Delete bitmap 1
    DeleteObject(bmp2);    // Delete bitmap 2
    DeleteDC(memDC1);    // and our working DC 1
    DeleteDC(memDC2);    // and our working DC 2
    ReleaseDC(hWnd, hdc);    // Release client area DC
}
```

与 DrawSet() 函数相比新增或更改的部分以粗体显示。你可以看到，与函数的原始版本相比，有不少地方都不同。现在你要创建两个内存 DC 和两个位图，分别用于两个并行任务。如果你的电脑有四个核心，可以为每种都创建四个。

每个任务并行运行的代码相同，因此你无需在 parallel_invoke 的每个参数中重复代码，而是定义一个函数变量 rowCalc 来封装它。这使用了我在第 10 章中介绍的函数模板，该模板定义在 functional 头文件中。rowCalc 对象的参数是一个内存 DC 和一个 yLocal 值，它将是要计算的行的行索引。存储 Z 和 c 分量的变量现在位于 rowCalc 函数内部，因为这些变量不能在并行进程之间共享。rowCalc 函数像以前一样遍历行中的像素，并使用 IteratePoint() 返回的值设置传递给它的内存 DC 中的像素颜色。

在按 y 索引的行循环中，y 现在从 1 开始，并以 2 为步长递增，因为你将并行计算行 y 和 y–1。你通过调用 parallel_invoke 算法来实现这一点。传递给该算法的参数是 lambda 表达式，它们调用 rowCalc 并传入选择要使用的 DC 和 y 值的参数。当 parallel_invoke 算法返回时，你将每个内存 DC 中的像素串行传输到窗口 DC hdc。

如果 imageHeight 是奇数，则最后一行将不会被处理，因此你必须将其视为特殊情况以完成图像。这只需为索引值为 imageHeight-1 的最后一行调用 rowCalc。最后，在计算完成时删除内存 DC 和位图。

在编译和执行新版本之前，你应该在源文件中为 DrawSetParallel() 添加一个原型，并将 WndProc() 中 WM_PAINT 消息的操作更改为调用这个新函数。你还需要添加以下 #include 指令：

```
#include "ppl.h"
#include <functional>         // For the function<> template
```

当你运行这个程序的新版本时，应该会显示相同的 Mandelbrot 集图像，但速度更快。不过，知道快多少就好了，不是吗？

## 计时执行

你将向应用程序添加一个类，该类定义一个高分辨率计时器，你可以在计算开始时启动它，在计算结束时停止它。此版本在代码下载中名为 Ex13_02C。你还将添加执行 DrawSet() 进行串行执行或 DrawSetParallel() 并查看它们执行所需时间的功能。你可以通过右键单击鼠标在串行和并行执行之间切换。在应用程序窗口底部的状态栏中显示时间是个不错的位置，因此你也将向应用程序添加状态栏。

## 定义计时器

HRTimer 类将使用 Windows API 函数来访问高分辨率计时器。并非所有系统都有高分辨率计时器，如果你的系统没有，计时器将无法工作。我将解释此类工作原理的基本骨架，并留给你自行研究细节。

向应用程序添加一个新头文件 HRTimer.h，并插入以下代码：

```
#pragma once
#include "windows.h"

class HRTimer
{
public:
    // Constructor
    HRTimer(void) : frequency(1.0 / GetFrequency()) { }

    // Get the timer frequency - clock ticks per second
    double GetFrequency(void)
    {
        LARGE_INTEGER proc_freq;
        ::QueryPerformanceFrequency(&proc_freq);
        return static_cast<double>(proc_freq.QuadPart);
    }

    // Start the timer
    void StartTimer(void)
    {
        // Set thread to use processor 0
        DWORD_PTR oldmask = ::SetThreadAffinityMask(::GetCurrentThread(), 0);
        ::QueryPerformanceCounter(&start);
        ::SetThreadAffinityMask(::GetCurrentThread(), oldmask); // Restore original
    }
    // Stop the timer and return elapsed time in seconds
    double StopTimer(void)
    {
        // Set thread to use processor 0
        DWORD_PTR oldmask = ::SetThreadAffinityMask(::GetCurrentThread(), 0);
        ::QueryPerformanceCounter(&stop);
        ::SetThreadAffinityMask(::GetCurrentThread(), oldmask); // Restore original
        return ((stop.QuadPart - start.QuadPart) * frequency);
    }
private:
    LARGE_INTEGER start; // Stores start time
    LARGE_INTEGER stop; // Stores stop time
    double frequency; // Time for one clock tick in seconds
};
```

高分辨率计时器具有一个频率——即每秒的时钟滴答速率——该频率可能因处理器而异，因此要使用计时器，必须先找出频率是多少。::QueryPerformanceFrequency() 函数完成此操作，并将结果存储在你作为参数传递的 LARGE_INTEGER 变量中。你在 GetFrequency() 成员函数中调用此函数，该函数由类构造函数调用以初始化类的 frequency 成员。frequency 成员以 double 类型的值存储两个时钟滴答之间的秒数；它计算为计时器频率的倒数。LARGE_INTEGER 类型是定义在 Windows.h 中的 8 字节联合体。它将两个结构体作为成员组合在一起，我不会详细介绍，因为我们不会使用它们，此外还有一个 QuadPart 成员，它是有符号 64 位整数。

创建 HRTimer 对象后，通过调用其 StartTimer() 函数启动计时器。开始时间由 ::QueryPerformanceCounter() 函数返回并存储在 start 成员中。在获取开始时间之前调用 ::SetThreadAffinityMask() 是为了确保该调用在特定处理器（处理器 0）上执行。记录停止时间并返回经过时间的 StopTimer() 成员函数将在同一处理器上执行。这是为了消除这些调用在不同处理器上执行可能引起问题的可能性。

要停止计时器，请为计时器对象调用 StopTimer()。该函数通过获取两个值（QuadPart，它将停止和开始值视为有符号 64 位整数）之间的差值并乘以 frequency 成员，来计算从调用 StartTimer() 以来的经过时间。这将以 double 类型的值返回秒数的经过时间。

要在 Ex13_02.cpp 中使用 HRTimer 对象，首先向源文件添加 HRTimer.h 的 #include 指令。然后你可以通过在文件中的其他全局定义处添加以下语句在全局作用域创建一个计时器对象：

```
HRTimer timer; // Timer object to calculate processor time
```

在向应用程序窗口添加状态栏后，你将添加使用计时器的代码。


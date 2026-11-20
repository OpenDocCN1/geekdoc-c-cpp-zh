

![](img/285328c3dc38864544b261ce1963585c_905_0.png)

图 13-3

这比我在自己电脑上的串行计算快了3秒多。请记住，计算机上运行的其他程序可能会对计时产生显著影响。除了各种操作系统服务外，例如你的病毒扫描程序可能正在后台运行，因此不要指望我们示例测得的执行时间在不同场合下必然一致。本示例的各个开发阶段可在图书代码下载中找到，文件名为 Ex13_02A、Ex13_02B 和 Ex13_02C。

那么，本章前面花了大量篇幅讨论的 parallel_for 算法呢？我们能否将其应用于加速曼德勃罗集计算，考虑到该计算几乎完全由 for 循环组成？好吧，我们可以通过为每个图像行创建一个新的 memDC 来使内层循环并行，但最好能让外层循环并行。然而，必须放在外层循环中的 BitBlt() 函数调用无法并行执行，因为它向 DC 写入数据。这确实阻止我们为外层循环使用 parallel_for。不过，在 PPL 的进一步帮助下，也许我们可以解决这个问题。

## 临界区

临界区是一组连续的语句，在任何给定时间不能由多个任务执行。如你在上一个示例中所见，并发执行更新设备上下文的代码可能会导致问题，因为设备上下文并非设计为以这种方式使用。临界区也可能出现在其他上下文中。

PPL 定义了 `critical_section` 类，你可以使用它来标识不得并行执行的语句序列。

## 使用 critical_section 对象

`critical_section` 类只有一个构造函数，因此创建对象非常简单：

```
Concurrency::critical_section cs;
```

这将创建对象 `cs`。`critical_section` 对象是一个 *互斥量*。mutex 名称是 mutual exclusion object 的缩写。互斥量允许多个执行线程访问给定资源，但一次只能一个。它为线程提供了一种机制，用于锁定当前正在使用的资源。所有其他线程必须等待资源被解锁，之后另一个线程才能访问它。

## 锁定和解锁代码段

创建 `critical_section` 对象后，可以通过调用 `lock()` 成员函数来对代码段加锁，如下所示：

```
cs.lock(); // Lock the statements that follow
```

对 `lock()` 成员函数的此次调用之后的语句，一次只能由一个线程执行。直到调用互斥量的 `unlock()` 方法之前，所有其他线程都被排除在外，如下所示：

```
cs.lock(); // Lock the statements that follow
// Code that must be single threaded. . .
cs.unlock(); // Release the lock
```

一旦调用了 `critical_section` 对象的 `unlock()` 方法，另一个执行线程就可以对代码段加锁并执行它。

如果任务为 `critical_section` 对象调用 `lock()`，而代码已由另一个任务执行，则对 `lock()` 的调用将阻塞。换句话说，试图锁定代码段的任务的执行无法继续。在许多情况下，这可能不方便。可能存在由其他互斥量控制的多个不同代码段，如果另一段未加锁，你可以执行该段。在不希望锁定代码段的调用阻塞（因为你还有其他事情可做）的情况下，可以使用 `try_lock()` 成员函数：

```
if(cs.try_lock())
{
// Code that must be single threaded . . .
cs.unlock(); // Release the lock
}
else
// Do something else. . .
```

如果无法获得锁，`try_lock()` 函数不会阻塞，而是返回一个 `bool` 值，如果获得锁则为 true，否则为 false。

我认为我们有足够的额外能力来解决在将 parallel_for 循环应用于曼德勃罗集计算时遇到的问题。

## 尝试：为曼德勃罗集使用 parallel_for

你只需用新版本替换之前示例中的 DrawSetParallel() 函数即可。在代码下载中，此示例将是 Ex13_03。

应用 parallel_for 算法的最简单方法是替换原始 DrawSet() 函数中的外层循环，然后锁定不得并发执行的代码段。不过，我们仍然需要重新安排一些代码，以允许并行循环操作。代码如下：

![](img/285328c3dc38864544b261ce1963585c_907_0.png)

```
void DrawSetParallel(HWND hWnd)
{
    HDC hdc(GetDC(hWnd));    // Get device context
    // Get client area dimensions, which will be the image size
    RECT rect;
    GetClientRect(hWnd, &rect);
    int imageHeight(rect.bottom);
    int imageWidth(rect.right);
    // Client area axes
    const double realMin(-2.1);    // Minimum real value
    double imaginaryMin(-1.3);    // Minimum imaginary value
    double imaginaryMax(+1.3);    // Maximum imaginary value
    // Set maximum real so axes are the same scale
    double realMax(realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);
    // Set scale factors to convert pixel coordinates
    double realScale((realMax-realMin)/(imageWidth-1));
    double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));
    Concurrency::critical_section cs;
    Concurrency::parallel_for(0, imageHeight, [&](int y) // Iterate parallel over image rows
    {
    cs.lock();    // Lock for access to the client DC
    // Create bitmap for one row of pixels in image
    HDC memDC = CreateCompatibleDC(hdc);    // Get device context to draw pixels
    HBITMAP bmp = CreateCompatibleBitmap(hdc, imageWidth, 1); // We are done with hdc here so unlock
    cs.unlock();    // Select bitmap into memDC
    HGDIOBJ oldBmp = SelectObject(memDC, bmp);
    double cReal(0.0), cImaginary(0.0);    // Stores c components
    double zReal(0.0), zImaginary(0.0);    // Stores z components
    zImaginary = cImaginary = imaginaryMax - y*imaginaryScale;
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
    zReal = cReal = realMin + x*realScale;
    // Set current pixel color based on n
    SetPixel(memDC, x, 0, Color(IteratePoint(zReal, zImaginary, cReal, cImaginary)));
cs.lock(); // Lock for writing to hdc
// Transfer pixel row to client area context
BitBlt(hdc, 0, y, imageWidth, 1, memDC, 0, 0, SRCCOPY);
cs.unlock(); // Release the lock
SelectObject(memDC, oldBmp); // Delete bitmap
DeleteObject(mem); // and our working DC
});
ReleaseDC(hWnd, hdc); // Release the client DC
}
```

当你用此函数替换之前示例中同名函数后，就可以开始了。执行使用 parallel_for 算法的版本时，你将能够看到操作的非顺序性，图像中的各行将在不同时间显示。在我的电脑上，它似乎比使用 parallel_invoke 算法的版本稍快一些。

## 可组合类模板

combinable 类模板旨在帮助处理可分段为线程局部变量并在计算完成后合并的共享资源。与使用互斥量（如 critical_section 对象）相比，它具有优势，即不必锁定共享资源并导致线程等待。其工作原理是，combinable 对象可以为共享资源创建副本，每个将并行执行的线程一个副本。每个线程使用原始共享资源的自己的独立副本。唯一的先决条件是，你必须能够指定一个操作，在并行操作完成后将副本合并为单个资源。combinable 可以提供帮助的一个非常简单的示例是循环中用于累计总数的共享变量。请考虑以下片段：

```
std::array<double, 100> values;
double sum(0.0);
for(size_t i = 0 ; i<values.size() ; ++i)
{
    values[i] = (i+1)*(i+1);
}
std::cout << "Total = " << sum << std::endl;
```

如果不对 sum 采取措施，就无法使此循环并行，因为它在每次迭代中都被访问和更新。允许并发线程这样做可能会损坏结果的值。combinable 类可以帮助你并行执行循环的方法如下：

```
Concurrency::combinable<double> sums;
Concurrency::parallel_for(static_cast<size_t>(0) , values.size() ,
```


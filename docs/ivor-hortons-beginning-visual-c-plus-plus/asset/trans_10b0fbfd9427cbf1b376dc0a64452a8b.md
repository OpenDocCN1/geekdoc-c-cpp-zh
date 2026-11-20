

## 一个真正的并行问题

要探索并行处理的实际操作并了解其优势，我们需要一个计算量足够大、值得进行并行处理的计算。我们还需要一些东西，用来探索并行操作中可能出现的一些陷阱和问题。

我选择的问题不涉及大量代码，但确实涉及一些复数计算。以防你从未听说过复数，或者可能曾经了解过但后来忘记了，我将先简要解释一下复数是什么以及对其进行运算的方式——仅足以理解这些计算的内容。然后我们将进入代码部分。相信我：这并不困难，而且结果很有趣。

复数是形式为 a + bi 的数，其中 i 是 -1 的平方根。因此，1 + 2i 和 0.5 - 1.2i 是复数的示例。a 被称为复数的实部，乘以 i 的 b 被称为虚部。复数通常在复平面上表示，如图 13-1 所示。

![](img/285328c3dc38864544b261ce1963585c_891_0.png)

要相加两个复数，只需分别将实部和虚部相加，得到结果的实部和虚部。因此，将 1 + 2i 和 0.5 - 1.2i 相加会产生 (1 + 0.5) + (2 - 1.2)i，所以结果是 1.5 + 0.8i。

将两个复数 a + bi 和 c + di 相乘的工作方式如下：

```
ac + adi + bci + bdi^2
```

记住 i 是 -1 的平方根，所以 i^2 是 -1，你可以将上面的表达式展开为：

```
ac + adi + bci - bd
```

因此，最终结果是复数：

```
(ac - bd) + (ad + bc)i
```

因此，将开头介绍的两个示例数相乘将得到数 (0.5 + 2.4) + (-1.2 + 1.0)i，即 2.9 - 0.2i。将一个数 a + bi 乘以自身会得到

```
(a^2 - b^2) + 2abi
```

现在让我们考虑一下这个问题的内容。曼德尔布罗特集是复平面上一个非常有趣的区域，它是通过迭代方程定义的：

```
Z_{n+1} = Z_n^2 + c where Z_0 = c
```

针对复平面某个区域上的所有点 c。通过迭代，我的意思是，对于复平面上的任何点 c，你将 Z_0 设置为 c，并使用方程计算 Z_1 为 c^2 + c。然后你使用 Z_1 计算 Z_2，使用方程，然后用 Z_2 计算 Z_3，以此类推，重复该操作大量次数。那么这如何告诉你哪些点在曼德尔布罗特集中呢？如果任何 Z_n 到原点（如图 13-1 所示）的距离超过 2，那么继续迭代将导致该点越来越远离原点趋向无穷大，因此你不需要再迭代它。所有像这样逃逸的点都不在曼德尔布罗特集中。任何在给定的大量迭代后没有以这种方式发散的点都属于曼德尔布罗特集。任何起始距离原点超过 2 的点都不会属于曼德尔布罗特集，因此这让我们了解了在复平面上应该查找的区域。

这是一个用于迭代曼德尔布罗特集方程的函数：

```
size_t IteratePoint(double zReal, double zImaginary, double cReal, double cImaginary)
{
    double zReal2(0.0), zImaginary2(0.0); // z components squared
    size_t n(0);
    for ( ; n < MaxIterations ; ++n)      // Iterate equation Zn = Zn-1**2 + K
    {                                     // for Mandelbrot K = c and Z0 = c
        zReal2 = zReal*zReal;
        zImaginary2 = zImaginary*zImaginary;
        if(zReal2 + zImaginary2 > 4)      // If distance from origin > 2, point will
            break;                        // go to infinity so we are done
        // Calculate next Z value
        zImaginary = 2*zReal*zImaginary + cImaginary;
        zReal = zReal2 - zImaginary2 + cReal;
    }
    return n;
}
```

`IteratePoint()` 函数使用前两个参数指定的起始点 \(Z=0\) 和最后两个参数指定的复常数 \(c\) 来迭代方程 \(Z_{n+1}=Z_n^2+c\)。`MaxIterations` 是将 z 代入方程的最大次数，它需要定义为全局常量。`for` 循环计算一个新的 z，如果其到原点的距离大于 2，则终止循环并返回当前的 n 值。`if` 表达式实际上将到原点的距离的平方与 4 进行比较，以避免执行计算开销较大的平方根函数。如果循环正常结束，则 n 将具有值 `MaxIterations`，并返回该值。

那么，也许 `IteratePoint()` 函数中的 `for` 循环是并行操作的候选者？不，恐怕不是。每次循环迭代都需要前一次迭代的 z 可用，因此这本质上是一个串行操作。但是，还有其他可能性。要确定曼德尔布罗特集的范围，我们需要对复平面某个区域中的每个点调用此函数。在这种情况下，我们将有大量的并行计算潜力。

为了可视化曼德尔布罗特集，我们将在窗口的客户区中将其显示为图像；我们将把客户区中的像素视为复平面上的点。这意味着我们需要一个循环来测试客户区中的每个像素，看它是否在曼德尔布罗特集中。大致来说，循环将如下所示：

```
for(int y = 0 ; y < imageHeight ; ++y)       // Iterate over image rows
{
    for(int x = 0 ; x < imageWidth ; ++x)    // Iterate over pixels in a row
    {
        // Iterate current point x+yi...
    }
    // Display the yth row...
}
```

图像中的每个像素都将对应复平面某个区域中的特定点。像素坐标沿行从 0 到 `imageWidth`，沿客户区 y 轴从 0 到 `imageHeight`。我们需要将像素坐标映射到我们感兴趣的复平面区域。寻找曼德尔布罗特集的一个良好区域是包含实部（即窗口中的 x 轴）从 -2.1 到 +2.1 的区域，以及包含虚部（即窗口中的 y 轴）从 -1.3 到 +1.3 的区域。但是，窗口的客户区可能与这个区域的宽高比不同，因此理想情况下，我们应该确保将像素映射到复平面，以便在两个轴上保持相同的比例。这将防止曼德尔布罗特集的形状被压缩或拉长。为此，我们可以计算将像素坐标转换为复平面值的因子，如下所示：

```
// Client area axes
const double realMin(-2.1);       // Minimum real value
const double imaginaryMin(-1.3);  // Minimum imaginary value
const double imaginaryMax(+1.3);  // Maximum imaginary value
// Set maximum real so axes are the same scale
double realMax=realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);
// Get scale factors to convert pixel coordinates
double realScale((realMax-realMin)/(imageWidth-1));
double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));
```

realMax 值是最大实部值，这样计算是为了使实轴和虚轴具有相同的比例。realScale 和 imaginaryScale 变量保存因子，我们可以分别用它们乘以 x 和 y 像素坐标，以将其转换为复平面值。

让我们组装一个可运行的程序。

### 尝试一下：显示曼德尔布罗特集

你将创建一个 Windows API 程序来完成此操作。使用默认应用程序设置创建一个新的 Win32 Application 项目，这将是一个 Windows 应用程序。我将其命名为 Ex13_02A。项目创建完成后，将字符集项目属性的值更改为 Not Set，因为我们没有使用 Unicode。不要接受要创建的窗口的默认设置，而是修改 InitInstance() 函数中对 CreateWindow() 的调用，如下所示：

```
hWnd = CreateWindow(szWindowClass, szTitle, WS_OVERLAPPEDWINDOW,
                        100, 100, 800, 600, NULL, NULL, hInstance, NULL);
```

窗口现在将位于 100,100 处，大小为 800x600。如果你的屏幕很大且像素很多，当然可以更改窗口大小以适应你的显示器。但是请记住，窗口中的像素越多，执行程序所需的时间就越长。

请注意，在本示例以及本章的其他示例中，我使用 NULL 表示空指针，只是为了与自动生成的代码保持一致。在书中的其他地方，我使用新的语言关键字 nullptr。

现在在全局作用域中添加以下定义：

```
const size_t MaxIterations(8000); // Maximum iterations before infinity
```

MaxIterations 的适当值取决于复平面的表示精度。你能显示的细节越多，这个值就需要越高。这里的值远高于典型客户区所需的值，但我这样设置是为了让计算曼德尔布罗特集所需的时间达到几秒钟。

接下来，你可以在源文件开头的现有原型之后添加三个全局函数原型：

```
size_t IteratePoint(double zReal, double zImaginary, double cReal, double cImaginary); // Selects a pixel color based on n
COLORREF Color(int n); // Draws the Mandelbrot set
void DrawSet(HWND hWnd);
```

你现在可以将 IteratePoint() 函数的定义添加到源文件的末尾，与上一节中出现的完全相同。


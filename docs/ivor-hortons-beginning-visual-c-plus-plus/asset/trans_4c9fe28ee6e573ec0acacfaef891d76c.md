

```
[&values, &sums](size_t i)
{
    values[i] = (i+1)*(i+1);
    sums.local() += values[i];
});
double sum = sums.combine([] (double lSum, double rSum)
{
    return lSum + rSum; });
```

combinable 对象 sums 可以为每个并发线程创建一个 double 类型的局部变量。模板参数指定变量的类型。每个并发线程使用指定类型的自己的局部变量，你可以通过在 lambda 表达式中为 sums 调用 local() 函数来访问它。

parallel_for 循环执行完毕后，你通过调用其 combine() 函数来合并 sums 拥有的局部变量。参数是一个 lambda 表达式，用于定义如何合并任意两个局部变量。该 lambda 表达式必须有两个参数，两者类型相同，均为 τ，与你用于 combinable 模板参数的类型相同，或者均为 τ 的 const 引用类型。lambda 必须返回合并其两个参数的结果。combine() 函数会根据需要尽可能多次地使用该 lambda 表达式来合并所有创建的局部变量，并返回结果。在我们的例子中，这将是 values 中所有元素的总和。

combinable 类还定义了 combine_each() 成员函数，用于合并返回类型为 void 的局部结果。该函数的参数应为一个 lambda 表达式或函数对象，具有一个类型为 T 或 const T& 的参数。使用此函数，由你来组装合并后的结果。以下是如何使用它来合并前面片段的局部结果：

```
double sum(0.0);
sums.combine_each([&sum](double localSum)
{
    sum += localSum; });
```

作为 combine_each() 参数的 lambda 表达式将为 sums 拥有的每个局部部分总计调用一次。因此，你将在 sum 中累积总计。

你可以重复使用 combinable 对象。要重置 combinable 对象的局部变量值，只需调用其 clear() 函数即可。

## 试一试：使用 combinable 类

以下示例使用 combinable 类对一个收敛于 π² 的著名级数求和：

```
// Ex13_04.cpp
// Computing pi by summing a series
#include <iostream>
#include <iomanip>
#include <cmath>
#include "ppl.h"
int main()
{
 Concurrency::combinable<double> piParts;
Concurrency::parallel_for(1, 1000000, [&piParts](long long n)
    { piParts.local() += 6.0/(n*n); });

double pi2 = piParts.combine([](double left, double right)
    { return left + right; });

std::cout << "pi squared = " << std::setprecision(10) << pi2 << std::endl;
std::cout << "pi = " << std::sqrt(pi2) << std::endl;

return 0;
}
```

这将产生以下输出：

pi squared = 9.869598401
pi = 3.141591699

## 工作原理

你首先创建一个 combinable 对象 piParts，以供后续算法使用。parallel_for 算法对级数中的一百万项求和：

,6,-1,+2,+6,-2,+2,+6,-3,+2,+ ...

该算法将在机器上可用的尽可能多的处理器上并行执行迭代。在每个处理器上计算的项的和会累积在 combinable 对象 piParts 提供的 double 类型变量的本地副本中。算法执行完毕后，你通过调用 piParts 的 combine() 函数来求和局部变量。参数是一个 lambda 表达式，用于定义如何合并任意两个局部值。combine() 函数返回所有使用的局部变量的总和。你需要对结果开平方根，以得到所需的值。

## 任务和任务组

你可以使用 task_group 类对象来管理两个或多个任务的并行执行，任务可以由仿函数或 lambda 表达式定义。task_group 对象是线程安全的，因此你可以使用它从不同线程启动任务。如果你只想从单个线程启动并行任务，那么 structured_task_group 对象会更高效。

要在另一个线程中执行任务，你首先创建 task_group 对象；然后将定义任务的函数对象或 lambda 表达式传递给该对象的 run() 函数。以下片段展示了此过程：

```
std::array<int, 50> odds;
std::array<int, 50> evens;
int n(0);
std::generate(odds.begin(), odds.end(), [&n] { return ++n*2 - 1; });
n = 0;
std::generate(evens.begin(), evens.end(), [&n] { return ++n*2; });
int oddSum(0), evenSum(0);
Concurrency::task_group taskGroup;
taskGroup.run([&odds, &oddSum]
{
    for (size_t i = 0; i < odds.size(); ++i)
        oddSum += odds[i];
});
for (size_t i = 0; i < evens.size(); ++i)
    evenSum += evens[i];
taskGroup.wait();
```

数组 odds 和 evens 分别初始化为连续的奇数和偶数整数。oddSum 和 evenSum 变量用于累积两个数组中元素的总和。对 taskGroup 对象的 run() 函数的第一次调用会在当前线程之外的独立线程（换句话说，独立处理器）上启动由 lambda 表达式指定的任务。该 lambda 表达式对 odds 的元素求和，并将结果累积到 oddSum 中。随后的 for 循环对 evens 数组的元素求和，并将与任务组 lambda 并发执行。调用 taskGroup 对象的 wait() 函数会挂起当前线程的执行，直到 taskGroup 对象启动的所有任务（在我们的例子中只有一个）都完成。

请注意，一旦启动了任务组任务，当前执行线程可以继续运行。只有在你调用 task_group 对象的 wait() 函数时，当前线程才会暂停执行。当然，如果你有两个以上的处理器，可以使用 task_group 对象启动多个任务，使其与当前线程并发执行。

structured_task_group 对象只能用于从单个线程启动任务。与 task_group 对象不同，你不能将 lambda 表达式或函数对象传递给 structured_task_group 对象的 run() 函数。在这种情况下，指定任务的参数必须是一个 task_handle 对象。task_handle 是一个类模板，其类型参数是其封装的函数对象的类型。不过，构造 task_handle 对象很容易。以下是如何对前面的片段进行编码，以使用 structured_task_group 对象启动并行任务：

```
std::array<int, 50> odds;
std::array<int, 50> evens;
int n{0};
std::generate(odds.begin(), odds.end(), [&n] { return ++n*2 - 1; });
n = 0;
std::generate(evens.begin(), evens.end(), [&n] { return ++n*2; });
int oddSum{0}, evenSum{0};
Concurrency::structured_task_group taskGroup;
auto oddsFun = [&odds, &oddSum]
{ for(size_t i = 0; i < odds.size(); ++i)
    oddSum += odds[i];
};
taskGroup.run(Concurrency::task_handle<decltype(oddsFun)>(oddsFun));
for (size_t i = 0; i < evens.size(); ++i)
    evenSum += evens[i];
taskGroup.wait();
```

在这里，你从 lambda 表达式创建一个函数对象 oddsFun。auto 关键字从 lambda 表达式推断出 oddsFun 的正确类型。taskGroup 对象的 run() 函数要求参数是一个封装要启动任务的 task_handle 对象。你通过将 oddsFun 对象作为参数传递来创建它，并将 task_handle 模板的类型参数指定为 oddsFun 的声明类型。你使用 decltype 关键字来完成此操作。

请注意，传递给 `task_handle` 构造函数的参数必须是一个没有参数的函数对象。因此，你不能在这里使用在执行时需要参数的 lambda 表达式。如果你确实需要使用一个带参数的 lambda，通常可以将其包装在另一个不带参数的 lambda 中，由该 lambda 调用你的原始 lambda。

另一个重要考虑是，由你来确保 `task_handle` 对象在与其关联的任务完成执行之前不会被销毁。如果当前线程（你在其中创建 `task_handle` 对象并启动并行任务执行）的执行继续进行到调用 `task_handle` 对象析构函数的地步，而并行任务仍在进行中，就会发生这种情况。

## 试一试：使用任务组计算曼德尔布罗特集

你可以创建早期曼德尔布罗特集示例的一个新版本，该版本将使用任务组。我这里只展示 `DrawSetParallel()` 函数的代码，因为这是唯一不同的部分。其余代码完全相同；完整示例在代码下载中名为 Ex13_05。以下是该函数如何实现以使用任务组：

```
void DrawSetParallel(HWND hWnd)
{
    HDC hdc(GetDC(hWnd));        // Get device context

    // Get client area dimensions, which will be the image size
    RECT rect;
    GetClientRect(hWnd, &rect);
    int imageHeight(rect.bottom);
    int imageWidth(rect.right);

    // Create bitmap for one row of pixels in image
    HDC memDC1 = CreateCompatibleDC(hdc);   // Get device context to draw pixels
    HDC memDC2 = CreateCompatibleDC(hdc);   // Get device context to draw pixels
    HBITMAP hBmp1 = CreateCompatibleBitmap(hdc, imageWidth, 1);
    HBITMAP hBmp2 = CreateCompatibleBitmap(hdc, imageWidth, 1);
    HGDIOBJ oldBmp1 = SelectObject(memDC1, hBmp1); // Select bitmap into DC1
    HGDIOBJ oldBmp2 = SelectObject(memDC2, hBmp2); // Select bitmap into DC2

    // Client area axes
    const double realMin(-2.1);   // Minimum real value
    double imaginaryMin(-1.3);   // Minimum imaginary value
    double imaginaryMax(+1.3);   // Maximum imaginary value

    // Set maximum real so axes are the same scale
    double realMax(realMin+(imaginaryMax-imaginaryMin)*imageWidth/imageHeight);

    // Get scale factors to convert pixel coordinates
    double realScale((realMax-realMin)/(imageWidth-1));
    double imaginaryScale((imaginaryMax-imaginaryMin)/(imageHeight-1));

    // Lambda expression to create an image row
    auto rowCalc = [&] (HDC& memDC, int yLocal)
```


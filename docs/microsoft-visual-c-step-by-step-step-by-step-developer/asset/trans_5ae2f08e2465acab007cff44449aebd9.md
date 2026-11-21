

注意 虽然这段代码只执行少量计算工作，但在实际的科学应用程序中，你可能会包含更复杂的计算，这些计算会让处理器忙碌更长时间。为了模拟这种情况，这段代码会调用另一个方法 doAdditionalProcessing。这个方法所做的就是占用若干个 CPU 周期，如下面的代码示例所示。我选择采用这种方法，是为了更好地演示多个任务的数据同步要求，而不是让你编写一个执行高度复杂计算（例如快速傅里叶变换 FFT）的应用程序来让 CPU 保持忙碌。

```
private static void doAdditionalProcessing()
{
    Thread.SpinWait(SPINWAITS);
}
```

SPINWAITS 是 Program 类顶部定义的另一个常量。

- 在 SerialPi 方法中，在 try 块中，在 for 块之后，添加下面示例中以粗体显示的 foreach 语句：

```
try
{
    for (int points = 0; points < NUMPOINTS; points++)
    {
        ...
    }

    foreach (double datum in pointsList)
    {
        if (datum <= RADIUS)
        {
            numPointsInCircle++;
        }
    }
}
```

这段代码遍历 pointsList 集合并依次检查每个值。如果该值小于或等于圆的半径，则递增 numPointsInCircle 变量。循环结束时，numPointsInCircle 应包含落在圆范围内的坐标总数。

- 在 foreach 语句之后，向 try 块添加以下以粗体显示的语句：

```
try
{
    for (int points = 0; points < NUMPOINTS; points++)
    {
        ...
    }

    foreach (double datum in pointsList)
    {
        ...
    }

    double pi = 4.0 * numPointsInCircle / NUMPOINTS;
    return pi;
}
```

第一条语句根据落在圆内的点数与总点数的比率计算 pi，使用前面描述的公式。该值作为方法的结果返回。

- 在“调试”菜单上，选择“启动但不调试”。

程序运行并显示其 pi 的近似值，如下图所示。（在我的计算机上花费了超过 44 秒，所以请做好稍等片刻的准备。）计算结果所需的时间也会显示出来。

![](img/9e8943a8ec32fe260d556824a524bdf0_659_0.png)

> 注意 除了计时之外，你的结果应该与所示相同，即 3.1414888，除非你更改了 NUMPOINTS、RADIUS 或 SEED 常量。

- 关闭控制台窗口并返回到 Visual Studio。

在 SerialPi 方法中，for 循环中生成点并计算其到原点距离的代码是一个明显的可并行化区域。你将在下一个练习中执行此操作。

## 使用并行任务计算 pi

- 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 找到 ParallelPi 方法。它包含与 SerialPi 方法初始版本相同的代码，即在你向 try 块添加计算 pi 的代码之前的版本。

- 在 try 块中，删除注释并移除 return 语句。然后将此处以粗体显示的 Parallel.For 语句添加到 try 块中：

```
try
{
    Parallel.For<0, NUMPOINTS, (x) =>
    {
        int xCoord = random.Next(RADIUS);
        int yCoord = random.Next(RADIUS);
        double distanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(distanceFromOrigin);
        doAdditionalProcessing();
    });
}
```

此构造是 SerialPi 方法中 for 循环代码的并行等价物。原始 for 循环的主体被包装在 lambda 表达式中。请记住，循环的每次迭代都是使用任务执行的，任务可以并行运行。并行程度取决于计算机上可用的处理器核心数和其他资源。

- 将以下以粗体显示的代码添加到 try 块中，位于 Parallel.For 语句之后。此代码与 SerialPi 方法中的相应语句相同。

```
try
{
    Parallel.For (... 
    {
        ...
    });
    foreach (double datum in pointsList)
    {
        if (datum <= RADIUS)
        {
            numPointsInCircle++;
        }
    }
    double pi = 4.0 * numPointsInCircle / NUMPOINTS;
    return pi;
}
```

- 在 Program.cs 文件末尾附近的 Main 方法中，取消注释调用 ParallelPi 方法的代码以及显示结果的 Console.WriteLine 语句。

- 在“调试”菜单上，选择“启动但不调试”。

程序运行。下图显示典型输出。（你的计时可能不同。我使用的是四核处理器）

```
Microsoft Visual Studio Debug Console

SerialPi complete. Duration: 40969 ms
Points in parallel: 100000000. Points within circle: 7853722
Geometric approximation of Pi calculated serially: 3.1414888

ParallelPi complete. Duration: 18727 ms
Points in parallel: 95249599. Points within circle: 5968861
Geometric approximation of Pi calculated in parallel: 3.8035444

C:\Users\student\Documents\Microsoft Press\Visual C#\Chapter 24\CalculatePI -
MPI.exe (process 9688) exited with code 0.
Press any key to close this window . . .
```

ParallelPi 方法的运行速度比 SerialPi 方法快得多。但是，虽然 SerialPi 方法计算的值应该与之前完全相同，但 ParallelPi 方法的结果 3.8035444 看起来有点可疑。随机数生成器使用与 SerialPi 方法相同的值作为种子，因此它应该生成相同的随机数序列，得到相同的结果和相同的圆内点数。此外，如果你再次运行应用程序，SerialPi 方法的 pi 值应该相同，但 ParallelPi 方法计算的值可能会不同（并且仍然不准确）。另一个值得注意的点是，ParallelPi 方法中的 pointsList 集合似乎包含的点比 SerialPi 方法中的同一集合少。

![](img/9e8943a8ec32fe260d556824a524bdf0_661_0.png)

> **注意** 如果 pointsList 集合实际上包含预期数量的项，请再次运行应用程序。你会发现，在大多数（但不一定是所有）运行中，它包含的项少于预期。

- 关闭控制台窗口并返回到 Visual Studio。

并行计算出了什么问题？一个好的起点是 pointsList 集合中的项数。此集合是一个泛型 List<double> 对象。但是，此类型不是线程安全的。Parallel.For 语句中的代码调用 Add 方法将值追加到集合，但请记住，此代码是以并发线程运行的任务执行的。因此，考虑到正在添加到集合的项数，某些 Add 调用相互干扰并导致损坏的可能性很高。一个解决方案是使用 System.Collections.Concurrent 命名空间中的集合，因为这些集合是线程安全的。此命名空间中的泛型 ConcurrentBag<T> 类可能是本示例中最合适的集合。

## 使用线程安全的集合

- 在“解决方案资源管理器”中，双击 Program.cs 在代码和文本编辑器窗口中显示该文件（如果尚未打开）。

- 将以下 using 指令添加到文件顶部的列表中：

```
using System.Collections.Concurrent;
```

- 找到 ParallelPi 方法。在此方法开头，将实例化 List<double> 集合的语句替换为创建 ConcurrentBag<double> 集合的代码，如下面代码示例中以粗体显示的那样：

```
static double ParallelPi()
{
    ConcurrentBag<double> pointsList = new ConcurrentBag<double>();
    Random random = ...;
    ...
}
```




n2 到它们的新值并递增实例变量 count。然后第 48–49 行更新 GUI 以显示刚刚计算的斐波那契数。

Next Number 事件处理程序中的代码在处理与控件交互的 GUI 执行线程中执行。在此线程中处理此类短计算不会导致 GUI 变得无响应。因为较长的斐波那契计算在单独的线程中执行，因此在递归计算仍在进行时，可以获取下一个斐波那契数。

## 23.4 两个计算密集型任务的顺序执行

图 23.2 使用了我们在第 23.3 节中介绍的递归斐波那契方法。当用户单击“启动顺序斐波那契调用”按钮时，示例会顺序执行斐波那契(46)（第 22 行）和斐波那契(45)（第 35 行）的计算。请注意，单击按钮后，应用将变得无响应。这是因为斐波那契计算在 GUI 线程中执行——计算完成后，您将能够再次与应用交互。在每次斐波那契调用之前和之后，我们都会捕获时间（作为 DateTime；第 15.4 节），以便计算该计算所需的总时间以及两次计算所需的总时间。在此应用中，我们使用了 DateTime 的重载减运算符（–）来计算 DateTime 之间的差值（第 27、40 和 45 行）——与之前介绍的 Subtract 方法类似，减运算符（–）返回一个 TimeSpan。

前两个输出显示了在双核 Windows 10 计算机上运行该应用的结果。最后两个输出显示了在单核 Windows 10 计算机上运行该应用的结果。在所有情况下，内核运行速度相同。在我们的测试中，该应用在单核计算机上执行时间始终更长，因为处理器在该应用与同时在计算机上运行的所有其他应用之间共享。在双核系统中，一个内核可能正在处理计算机上运行的“其他事务”，从而减少了执行同步计算的内核的负载。结果可能因系统而异，具体取决于处理器速度、内核数量、当前正在运行的应用以及操作系统正在执行的任务。

```csharp
// Fig. 23.2: SynchronousTestForm.cs
// Fibonacci calculations performed sequentially
using System;
using System.Windows.Forms;

namespace FibonacciSynchronously
{
   public partial class SynchronousTestForm : Form
   {
      public SynchronousTestForm()
      {
         InitializeComponent();
      }
   }
}
```

图 23.2 | 顺序执行的斐波那契计算。（第 1 部分，共 3 部分。）

```csharp
// start sequential calls to Fibonacci
private void startButton_Click(object sender, EventArgs e)
{
    // calculate Fibonacci(46)
    outputTextBox.Text = "Calculating Fibonacci(46)\r\n";
    outputTextBox.Refresh(); // force outputTextBox to repaint
    DateTime startTime1 = DateTime.Now; // time before calculation
    long result1 = Fibonacci(46); // synchronous call
    DateTime endTime1 = DateTime.Now; // time after calculation

    // display results for Fibonacci(46)
    outputTextBox.AppendText($"Fibonacci(46) = {result1}\r\n");
    double minutes = (endTime1 - startTime1).TotalMinutes;
    outputTextBox.AppendText(
    $"Calculation time = {minutes:F6} minutes\r\n\r\n");

    // calculate Fibonacci(45)
    outputTextBox.AppendText("Calculating Fibonacci(45)\r\n");
    outputTextBox.Refresh(); // force outputTextBox to repaint
    DateTime startTime2 = DateTime.Now;
    long result2 = Fibonacci(45); // synchronous call
    DateTime endTime2 = DateTime.Now;

    // display results for Fibonacci(45)
    outputTextBox.AppendText($"Fibonacci(45) = {result2}\r\n");
    minutes = (endTime2 - startTime2).TotalMinutes;
    outputTextBox.AppendText(
    $"Calculation time = {minutes:F6} minutes\r\n\r\n");

    // show total calculation time
    double totalMinutes = (endTime2 - startTime1).TotalMinutes;
    outputTextBox.AppendText(
    $"Total calculation time = {totalMinutes:F6} minutes\r\n");
}

// Recursively calculates Fibonacci numbers
public long Fibonacci(long n)
{
    if (n == 0 || n == 1)
    {
        return n;
    }
    else
    {
        return Fibonacci(n - 1) + Fibonacci(n - 2);
    }
}
}
}
```

图 23.2 | 顺序执行的斐波那契计算。（第 3 部分，共 3 部分。）

### a) 双核 Windows 10 计算机上的输出

![](img/0bb58a0bf8cd9ce396869b1f2d921360_992_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_992_1.png)

### b) 单核 Windows 10 计算机上的输出

![](img/0bb58a0bf8cd9ce396869b1f2d921360_992_2.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_992_3.png)

## 23.5 两个计算密集型任务的异步执行

运行任何程序时，其任务都会与操作系统、其他程序以及操作系统代表您运行的其他活动竞争处理器时间。当您执行下一个示例时，执行斐波那契计算所需的时间可能会因计算机的处理器速度、内核数量以及计算机上正在运行的其他内容而异。这就像开车去超市一样——所需时间可能会因交通状况、天气、交通信号灯时序和其他因素而异。

图 23.3 也使用了递归斐波那契方法，但最初的两次 Fibonacci 调用在单独的线程中执行。前两个输出显示了双核计算机上的结果。尽管执行时间有所不同，但在我们的测试中，执行两次斐波那契计算的总时间通常明显少于图 23.2 中的总顺序执行时间。将计算密集型计算划分为线程并在双核系统上运行，并不会使计算速度提高一倍，但它们通常比在单个内核上顺序执行时运行得更快。尽管总时间是较长计算的计算时间，但情况并非总是如此，因为使用线程执行单独的 Tasks 存在固有的开销。

最后两个输出显示，在单核处理器上在多个线程中执行计算实际上可能比简单地同步执行它们花费更长时间，这是由于在应用的线程、计算机上运行的所有其他应用以及操作系统正在执行的任务之间共享一个处理器所产生的开销。

```csharp
// Fig. 23.3: AsynchronousTestForm.cs
// Fibonacci calculations performed in separate threads
using System;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace FibonacciAsynchronous
{
public partial class AsynchronousTestForm : Form
{
public AsynchronousTestForm()
{
InitializeComponent();
}

// start asynchronous calls to Fibonacci
private async void startButton_Click(object sender, EventArgs e)
{
outputTextBox.Text =
"Starting Task to calculate Fibonacci(46)\r\n";

// create Task to perform Fibonacci(46) calculation in a thread
Task<DateTime> task1 = Task.Run(() => StartFibonacci(46));

outputTextBox.AppendText(
"Starting Task to calculate Fibonacci(45)\r\n");

// create Task to perform Fibonacci(45) calculation in a thread
Task<DateTime> task2 = Task.Run(() => StartFibonacci(45));

await Task.WhenAll(task1, task2); // wait for both to complete

// determine when that first thread started
DateTime startTime =
(task1.Result.StartTime < task2.Result.StartTime) ?
task1.Result.StartTime : task2.Result.StartTime;

// determine time that last thread ended
DateTime endTime =
(task1.Result.EndTime > task2.Result.EndTime) ?
task1.Result.EndTime : task2.Result.EndTime;

// display total time for calculations
double totalMinutes = (endTime - startTime).TotalMinutes;
outputTextBox.AppendText(
    $"Total calculation time = {totalMinutes:F6} minutes\r\n");
}

// starts a call to Fibonacci and captures start/end times
TimeData StartFibonacci(int n)
{
    // create a TimeData object to store start/end times
    var result = new TimeData();

    AppendText($"Calculating Fibonacci({n})");
    result.StartTime = DateTime.Now;
    long fibonacciValue = Fibonacci(n);
    result.EndTime = DateTime.Now;

    AppendText($"Fibonacci({n}) = {fibonacciValue}");
    double minutes =
        (result.EndTime - result.StartTime).TotalMinutes;
    AppendText($"Calculation time = {minutes:F6} minutes\r\n");

    return result;
}

// Recursively calculates Fibonacci numbers
public long Fibonacci(long n)
{
    if (n == 0 || n == 1)
    {
        return n;
    }
    else
    {
        return Fibonacci(n - 1) + Fibonacci(n - 2);
    }
}

// append text to outputTextBox in UI thread
public void AppendText(String text)
{
    if (InvokeRequired) // not GUI thread, so add to GUI thread
    {
        Invoke(new MethodInvoker(() => AppendText(text)));
    }
    else // GUI thread so append text
    {
        outputTextBox.AppendText(text + "\r\n");
    }
}
}
}
```

图 23.3 | 在单独线程中执行的斐波那契计算。（第 2 部分，共 3 部分。）




string line;
while ((line = reader.ReadLine()) is not null)
{
    Console.WriteLine(line);
}
finally
{
    if (reader is not null)
    {
        ((IDisposable)reader).Dispose();
    }
}
}

> 注意 using 语句引入了自己的块用于作用域目的。这意味着你在 using 语句中声明的变量会在嵌入语句结束时自动超出作用域，你不能意外地尝试访问已释放的资源。

你在 using 语句中声明的变量必须是实现 IDisposable 接口的类型。IDisposable 接口位于 System 命名空间中，且只包含一个名为 Dispose 的方法：

```
namespace System
{
    interface IDisposable
    {
        void Dispose();
    }
}
```

Dispose 方法的目的是释放对象所使用的资源。巧合的是，StreamReader 类实现了 IDisposable 接口，其 Dispose 方法会调用 Close 来关闭流。你可以使用 using 语句作为一种干净、异常安全且可靠的方式，以确保资源始终被释放。这种方法解决了手动 try/finally 方案中存在的所有问题。你现在拥有一个能够执行以下操作的解决方案：

- 如果需要释放多个资源，扩展性良好。
- 不会扭曲程序代码的逻辑。
- 抽象化问题并避免重复。
- 实现可靠性。你不能意外引用 using 语句中声明的变量（在此例中为 reader），因为在 using 语句结束后它已不在作用域内；你会得到编译时错误。

## 从终结器调用 Dispose 方法

编写自己的类时，是否应该编写终结器？或者应该实现 IDisposable 接口，以便你的类的实例可以由 using 语句管理？

对终结器的调用可能发生也可能不发生，即使发生，你也不知道它何时会运行。另一方面，你确切知道对 Dispose 方法的调用何时发生。但是，你不能确定它是否真的会发生，因为这取决于使用你类的程序员是否记得编写 using 语句或直接调用 Dispose 方法。

但是，可以通过从终结器调用 Dispose 方法来确保 Dispose 方法始终运行。这充当了一个有用的备份。你可能会忘记调用 Dispose 方法，但至少可以确定它会被调用——即使只是在程序关闭时。

你将在本章末尾的练习中详细探讨此功能，但以下是你可能实现 IDisposable 接口的示例：

```
class Example : IDisposable
{
    private Resource scarce; // scarce resource to manage and dispose
    private bool disposed = false; // flag to indicate whether the resource
    // has already been disposed

    ...

    // Example()
    {
        this.Dispose(false);
    }

    public virtual void Dispose()
    {
        this.Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!this.disposed)
        {
            if (disposing)
            {
                // release large, managed resource here
            }

            // release unmanaged resources here

            ...

            this.disposed = true;
        }
    }
}
```

```
public void SomeBehavior() // example method
{
    checkIfDisposed();
}
...
private void checkIfDisposed()
{
    if (this.disposed)
    {
        throw new ObjectDisposedException("Example: object has been disposed");
    }
}
}
```

## 注意 Example 类的以下特性：

- 该类实现 IDisposable 接口。
- 公共 Dispose 方法可以随时由你的应用程序代码调用。
- 公共 Dispose 方法调用受保护且重载的 Dispose 方法版本，该版本接受一个布尔参数（将在即将到来的列表项中描述），并将值 true 作为参数传递。此方法实际执行资源释放。
- 终结器调用受保护且重载的 Dispose 方法版本，该版本接受一个布尔参数，并将值 false 作为参数传递。终结器仅在垃圾回收器正在终结你的对象时由垃圾回收器调用。
- 可以安全地多次调用受保护的 Dispose 方法。disposed 变量指示该方法是否已运行，是一种安全功能，用于防止在并发调用时方法尝试多次释放资源。（你的应用程序可以调用 Dispose，但在方法完成之前，你的对象可能会被垃圾回收，并且 Dispose 方法可能会由 .NET 运行时从终结器再次运行）。资源仅在该方法首次运行时释放。
- 受保护的 Dispose 方法支持托管资源（例如大型数组）和非托管资源（例如文件句柄）的释放。如果 disposing 参数为 true，则此方法必须是从公共 Dispose 方法调用的。在这种情况下，托管和非托管资源都会被释放。如果 disposing 参数为 false，则此方法必须是从终结器调用的，且垃圾回收器正在终结对象。在这种情况下，没有必要（或不是异常安全的）释放托管资源，因为它们将由垃圾回收器处理，或者可能已经被处理，因此仅释放非托管资源。
- 公共 Dispose 方法调用静态 GC.SuppressFinalize 方法。此方法阻止垃圾回收器对此对象调用终结器，因为该对象已经被终结。
- 类的所有常规方法（例如 SomeBehavior）都会检查对象是否已被丢弃。如果已丢弃，它们会抛出异常。

## 实现异常安全的资源释放

在以下练习中，你将探讨 using 语句如何帮助确保应用程序中对象使用的资源能够及时释放，即使应用程序代码中发生异常。首先，你将实现一个实现终结器的简单类，并探讨此终结器何时由垃圾回收器调用。

> 注意 在这些练习中创建的 Calculator 类仅用于说明垃圾回收的基本原理。该类实际上并不消耗任何重要的托管或非托管资源。你通常不会为如此简单的类创建终结器或实现 IDisposable 接口。

### 创建使用终结器的简单类

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。
- 2. 打开 GarbageCollection 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\VCSBS\\ Chapter 14\\GarbageCollection 文件夹中。
- 3. 打开 Program.cs 文件。此文件包含你在以前章节中见过的相同测试框架。
- 4. 在“项目”菜单上，选择“添加类”。
- 5. 在“添加新项目 – GarbageCollection”对话框中，确保选择了“类”模板。在“名称”框中，键入 Calculator.cs，然后选择“添加”。
- 6. 将以下公共 Divide 方法（以粗体显示）添加到 Calculator 类：

```
class Calculator
{
    public int Divide(int first, int second)
    {
        return first / second;
    }
}
```

这是一个非常直接的方法，它将第一个参数除以第二个参数并返回结果。它仅用于添加一些可由应用程序调用的功能。

- 7. 在 Divide 方法之前，添加以下代码中以粗体显示的公共构造函数：

```
class Calculator
{
    public Calculator()
    {
        Console.WriteLine("Calculator being created");
    }
    ...
}
```

此构造函数的目的是使你能够验证 Calculator 对象是否已成功创建。

- 8. 在构造函数之后，添加以下代码中以粗体显示的终结器：

```
class Calculator
{
    ...
    ~Calculator()
    {
        Console.WriteLine("Calculator being finalized");
    }
    ...
}
```

此终结器仅显示一条消息，以便你可以看到垃圾回收器何时运行并终结此类的实例。在为实际应用程序编写类时，你通常不会在终结器中输出文本。

- 9. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 10. 在 doWork 方法中，将 // TODO: 注释替换为以下以粗体显示的语句：

```
static void doWork()
{
    var calculator = new Calculator();
    Console.WriteLine($"120 / 15 = {calculator.Divide(120, 15)}");
    calculator = null;
    Console.WriteLine("Program finishing");
}
```

此代码创建一个 Calculator 对象，调用该对象的 Divide 方法并显示结果，然后在方法和程序结束时输出一条消息。

- 11. 在“调试”菜单上，选择“启动但不调试”。验证程序是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Program finishing
```

请注意，Calculator 对象的终结器不会运行——消息 Calculator being finalized 永远不会出现。

- 12. 在控制台窗口中，按 Enter 并返回到 Visual Studio 2022。

.NET 运行时保证你的应用程序创建的所有对象都将受到垃圾回收，但你不能总是确定任何终结器都会运行。在该练习中，程序生命周期非常短，当 .NET 运行时在程序结束时超时时，无需运行终结器。


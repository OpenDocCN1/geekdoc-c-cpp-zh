

- 13. 在 Program.cs 文件中，将显示为粗体的语句添加到 Main 函数的末尾：

```csharp
static void Main(string[] args)
{
    try
    {
        doWork();
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
    GC.Collect();
    GC.WaitForPendingFinalizers();
}
```

这两条语句强制垃圾回收器运行，并等待所有终结器完成。

- 14. 在“调试”菜单上，选择 **不启动调试**。验证程序是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Program finishing
Calculator being finalized
```

在更复杂且运行时间较长的应用程序中，您将看到垃圾回收定期发生，并且终结器会自动运行。但是，本练习的要点是，并非所有对象都必然在应用程序终止前被终结。

在包含消耗稀缺资源的类的应用程序中，您的应用程序创建的对象可能会保留其资源，直到应用程序结束，除非您提供一种释放资源的方式。如果资源是文件，这可能会阻止其他用户访问该文件；如果资源是数据库连接，您的应用程序可能会阻止其他用户连接到同一个数据库。理想情况下，您希望在使用完资源后立即释放它们，而不是等待应用程序终止。您需要一种更具确定性的资源管理方法。

在下一个练习中，您将在 Calculator 类中实现 IDisposable 接口，并使程序能够在其选择的时间终结 Calculator 对象。

## 实现 IDisposable 接口

- 1. 在“代码和文本编辑器”窗口中显示 Calculator.cs 文件。

- 2. 修改 Calculator 类的定义，使其实现 IDisposable 接口，如下面粗体所示：

```csharp
class Calculator : IDisposable
{
    ...
}
```

- 3. 将下面粗体所示的名为 Dispose 的方法添加到 Calculator 类的末尾。该方法由 IDisposable 接口要求：

```csharp
class Calculator : IDisposable
{
    ...
    public void Dispose()
    {
        Console.WriteLine("Calculator being disposed");
    }
}
```

通常，您会在 Dispose 方法中添加代码以释放对象持有的资源。在此示例中没有此类资源，而此方法中 Console.WriteLine 语句的目的只是让您看到 Dispose 方法何时运行。但是，在实际应用程序中，终结器和 Dispose 方法之间可能会存在一些代码重复。为消除这种重复，您通常会将代码放在一个位置，并从另一个位置调用它。但是，由于您无法从 Dispose 方法显式调用终结器，因此更合理的做法是在终结器中调用 Dispose 方法，并将释放资源的逻辑放在 Dispose 方法中。

- 4. 修改终结器，使其调用 Dispose 方法，如下面代码中的粗体所示。（保留终结器中显示消息的语句，以便您可以看到垃圾回收器何时运行它。）

```csharp
~Calculator()
{
    Console.WriteLine("Calculator being finalized");
    this.Dispose();
}
```

当您想要在应用程序中销毁 Calculator 对象时，Dispose 方法不会自动运行。您的代码必须显式调用它（例如使用 calculator.Dispose() 语句），或者在 using 语句中创建 Calculator 对象。在您的程序中，您将采用后一种方法。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。修改 doWork 方法中创建 Calculator 对象并调用 Divide 方法的语句，如下面粗体所示：

```csharp
static void doWork()
{
    using (Calculator calculator = new Calculator())
    {
        Console.WriteLine($"120 / 15 = {calculator.Divide(120, 15)}");
    }
    Console.WriteLine("Program finishing");
}
```

- 6. 在 Main 方法中，注释掉调用垃圾回收器并等待终结器完成的语句：

```csharp
static void Main(string[] args)
{
    ...
    // GC.Collect();
    // GC.WaitForPendingFinalizers();
}
```

- 7. 在“调试”菜单上，选择不启动调试。验证程序现在是否显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
```

using 语句会导致 Dispose 方法在显示“Program finishing”消息的语句之前运行。

- 8. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

- 9. 在 Main 方法中，取消注释对垃圾回收器的两个调用以恢复它们。这将模拟在更长寿命的应用程序中可能发生的一系列事件，该应用程序会在某个时刻运行垃圾回收器。

- 10. 在“调试”菜单上，选择不启动调试。您现在应该看到以下一组消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
Calculator being finalized
Calculator being disposed
```

您可以看到，当 Calculator 对象的终结器运行时，它会再次调用 Dispose 方法。这显然是处理浪费。多次释放对象持有的资源可能灾难性，也可能不是，但这绝对不是好做法。解决此问题的推荐方法是向类添加一个私有布尔字段，以指示 Dispose 方法是否已被调用，然后在 Dispose 方法中检查此字段。

- 11. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

## 防止对象被多次释放

- 1. 在“代码和文本编辑器”窗口中显示 Calculator.cs 文件。

- 2. 向 Calculator 类的开头添加一个名为 disposed 的私有布尔字段。将此字段的值初始化为 false，如下面代码中的粗体所示：

```csharp
class Calculator : IDisposable
{
   private bool disposed = false;
   ...
}
```

此字段的目的是跟踪此对象的状态，并指示是否已调用 Dispose 方法。

- 3. 修改 Dispose 方法中的代码，仅当 disposed 字段为 false 时才显示消息。显示消息后，将 disposed 字段设置为 true，如下面粗体所示：

```csharp
public void Dispose()
{
   if (!this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
}
```

- 4. 在“调试”菜单上，选择不启动调试。注意程序显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
Calculator being finalized
```

Calculator 对象现在只被丢弃一次，但终结器仍在运行。同样，这是一种浪费；为已经释放其资源的对象运行终结器几乎没有意义。

- 5. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

- 6. 在 Calculator 类中，将下面粗体所示的语句添加到 Dispose 方法的末尾：

```csharp
public void Dispose()
{
   if (!this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
   GC.SuppressFinalize(this);
}
```

使用 GC 类的 SuppressFinalize 方法，您可以指示垃圾回收器不应对指定对象执行终结。

重要：GC 类公开了几个可用于配置垃圾回收器的方法。但是，如前所述，通常最好让 .NET 运行时自行管理垃圾回收器，因为如果您不加判断地调用这些方法，可能会严重影响应用程序的性能。

- 7. 在“调试”菜单上，选择不启动调试。注意程序显示以下一系列消息：

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
```

您可以看到，终结器不再运行，因为 Calculator 对象在程序结束前已被释放。

- 8. 在控制台窗口中，按 Enter 键并返回到 Visual Studio 2022。

## 线程安全和 Dispose 方法

使用 disposed 字段防止对象被多次丢弃的示例在大多数情况下效果良好，但请记住，您无法控制终结器何时运行。在本章的练习中，它始终在程序结束时执行，但情况不一定总是如此；它可以在对象的最后一个引用消失后的任何时间运行。因此，终结器可能实际上会由垃圾回收器在其自身线程上调用，而此时 Dispose 方法正在运行，尤其是当 Dispose 方法需要执行大量工作时。

您可以通过将设置 disposed 字段为 true 的语句移近 Dispose 方法的开头来减少资源被多次释放的可能性，但在这种情况下，如果在设置该变量后但在释放资源之前发生异常，则存在根本无法释放资源的风险。

为消除两个并发线程同时释放同一对象中相同资源的可能性，您可以通过将代码嵌入 C# lock 语句来以线程安全的方式编写代码，如下所示：

```csharp
public void Dispose()
{
    lock(this)
    {
        if (!disposed)
        {
            Console.WriteLine("Calculator being disposed");
        }
    }
}
```


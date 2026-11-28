

```
}
}
}
```

这段代码中有三个细节值得注意：

-   外层花括号定义了一个代码块，它确保声明的变量在被释放后立即超出作用域。
-   在 finally 块中，先检查变量值是否为 null，以避免抛出 NullReferenceException。
-   在调用 Dispose 方法之前，将实例强制转换为 IDisposable，以处理该方法被显式实现的情况。

如果在单个 using 语句中声明了同一类型的多个实例，则会对所有这些实例调用 Dispose 方法：

```csharp
using (StreamReader reader1 = new StreamReader(filename1),
    reader2 = new StreamReader(filename2))
{
    // process the files
}
```

如果这些实例的类型不同，则同样的方法行不通。在这种情况下，必须使用多个嵌套的 using 语句：

```csharp
using (var reader1 = new StreamReader(filename1))
using (var reader2 = XmlReader.Create(filename2))
{
    // process the files
}
```

外层 using 语句不需要使用花括号，因为即使没有花括号，内层 using 语句也嵌套在其中。Visual Studio 中的代码格式化会将两个 using 语句保持在同一缩进级别，以提高代码的可读性。

由于其本质特性，using 语句只能用于可释放类型的实例仅在单个代码块内可访问的情况。如果该实例需要被使用更长时间，则必须采用另一种方法（我们稍后会看到），以确保最终仍会调用 Dispose 方法。

另一种常见场景是：可释放类型在包装类型的整个生存期内被用于该类型内部。这要求包装类型也要实现 IDisposable 接口。在这样做时，应遵循标准的 Dispose 基本模式，以便让其他人能够理解代码，并避免代码出错的风险：

```csharp
public class DisposableClass : IDisposable
{
    bool disposed = false;
    private StreamReader reader;

    public DisposableClass(string filename)
    {
        reader = new StreamReader(filename);
    }

    public string Read()
    {
        if (disposed)
        {
            throw new ObjectDisposedException(nameof(DisposableClass));
        }
        return reader.ReadToEnd();
    }

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (disposing)
        {
            if (reader != null)
            {
                reader.Dispose();
            }
            reader = null;
        }
        disposed = true;
    }
}
```

该模式遵循了若干最佳实践：

-   释放逻辑在一个单独的、接受 bool 参数的 Dispose 方法中实现。IDisposable 接口中无参数版本的 Dispose 方法总是以 true 调用它，从而执行释放逻辑。值 false 保留给终结器的调用，此时应跳过对任何嵌套可释放实例的释放，因为它们可能已经被终结，不应再被访问。
-   接受 bool 参数的额外 Dispose 方法应声明为 protected 和 virtual，以防止从类型外部调用，并允许派生类型重写它。
-   无参数的 Dispose 方法不应是 virtual，以防止派生类型修改其逻辑。
-   不应实现 Dispose 方法的其他重载，以确保使用此名称的方法仅用于释放逻辑。
-   无参数的 Dispose 方法应在 Dispose 方法成功完成之后调用 GC.SuppressFinalize 方法，以表明不需要调用终结器（详情见下一章）。
-   多次调用 Dispose 方法应当是安全的。
-   除非进程处于损坏状态且应用程序应当关闭，否则 Dispose 方法绝不应抛出异常。来自 using 语句和终结器的 Dispose 方法调用不会处理任何抛出的异常。
-   如果在调用 Dispose 方法之后尝试使用该类型的实例，则每当需要使用嵌套的可释放实例时，都应抛出 ObjectDisposedException。
-   Dispose 基本模式设计用于两种不同的场景：
    -   如我们的示例中那样，通过嵌套的可释放对象间接使用非托管资源。
    -   直接使用非托管资源，并且还必须实现终结器。

在第一种场景中，该模式要求的一些做法是多余的（例如调用 GC.SuppressFinalize）。尽管如此，仍应以完整形式遵循该模式，以避免日后添加终结器时出现不正确的行为。

## Q31. 终结器是如何工作的？

对于使用本机 API 直接与非托管资源交互的类型，需要终结器。这些类型不使用实现了 IDisposable 接口的托管包装器（以另一个 .NET 类型的形式）。终结器确保即使某个特定实例从未调用该类型中的 Dispose 方法，非托管资源也会被垃圾回收器释放。

当垃圾回收器运行并确定某个对象已不可访问、可以被释放时，它会检查该对象是否实现了 Finalize 方法。

如果没有实现，该对象将被立即释放。

如果实现了，垃圾回收器会将该对象放入其内部的终结队列结构中，并将内存的释放延迟到下一次运行。

仅当之前对该实例调用过 GC.SuppressFinalize 方法（应从它的 Dispose 方法中调用）时，垃圾回收器才会跳过该步骤。因此，未能对实例调用 Dispose 方法不仅会将非托管资源的释放延迟到下一次垃圾回收，还会将内存的释放至少推迟一次垃圾回收运行。

Finalize 方法仅作为最后的手段，不应随意依赖。

在垃圾回收运行期间，终结队列中的实例会调用 Finalize 方法。实例被处理的顺序没有保证，因此不应在 Finalize 方法中调用其他对象上的任何方法，包括任何嵌套的可释放对象。每个实例在被垃圾回收器处理之后，都会为其调用 Finalize 方法。终结器中不应抛出任何异常，因为它们会导致进程终止。

在 C# 中，必须使用析构函数语法来实现 Finalize 方法。如果基类中存在 Finalize 方法，它会自动调用。根据 Dispose 基本模式（详情见第 30 章），终结逻辑应在带 bool 参数的 Dispose 方法中实现：

```csharp
public class ClassWithFinalizer : IDisposable
{
    bool disposed = false;
    IntPtr unsafeHandle;

    public ClassWithFinalizer(int size)
    {
        unsafeHandle = Marshal.AllocHGlobal(size);
    }

    ~ClassWithFinalizer()
    {
        Dispose(false);
    }

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (disposing)
        {
            // dispose nested disposable instances
        }
        if (unsafeHandle != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(unsafeHandle);
            unsafeHandle = IntPtr.Zero;
        }
        disposed = true;
    }
}
```

当从终结器（即析构函数）调用受保护的 Dispose 方法时，会传入 false 作为其参数，从而跳过对嵌套可释放实例调用 Dispose 方法，只释放直接获得的非托管资源。这一点很重要，因为嵌套实例可能已经被垃圾回收器处理过，不应再被访问。

在代码示例中，构造函数使用 Marshal.AllocHGlobal 方法分配非托管内存。随后在 Dispose 方法中使用 Marshal.FreeHGlobal 释放该内存。

正确且可靠地实现终结器可能很棘手，因此尽可能避免使用它们是个好主意。通常，从 SafeHandle 基类派生的类可以更安全地替代手动处理非托管资源。它们也更容易正确实现。

基类库中有多个从 SafeHandle 类派生的不同类，每个类都支持其自身类型的非托管资源，例如文件（SafeFileHandle）、注册表项（SafeRegistryHandle）、管道（SafePipeHandle）等。它们都是围绕句柄的包装器，用于处理由本机 API 返回的某种类型的资源。

使用从 SafeHandle 派生的类时，不需要实现终结器。只需正确实现 IDisposable 接口即可：




```
class MyClass : IDisposable
{
    public void Dispose()
    {
        // implementation
    }
}
```

Dispose 的实现应显式释放对象直接使用的所有非托管资源，并对任何也实现 IDisposable 接口的封装对象调用 Dispose。这样一来，Dispose 方法就能精确控制何时释放非托管资源。

假设你有一个名为 ResourceGobbler 的类，它依赖某些外部资源并实现了 IDisposable。如果你想实例化这个类的一个对象，使用它，然后释放它，可以这样做：

```
ResourceGobbler theInstance = new ResourceGobbler();

// do your processing

theInstance.Dispose();
```

不幸的是，如果在处理过程中发生异常，这段代码无法释放 theInstance 占用的资源，因此你应该使用 try 块按如下方式编写代码（第 16 章将详细介绍）：

```
ResourceGobbler theInstance = null;

try
{
    theInstance = new ResourceGobbler();

    // do your processing
}
finally
{
    if (theInstance != null)
    {
        theInstance.Dispose();
    }
}
```

此版本确保始终对 theInstance 调用 Dispose，并且它占用的任何资源始终会被释放，即使在处理过程中发生异常也是如此。但是，如果你总是要重复这样的结构，代码会变得令人困惑。C# 提供了一种语法，可用于保证在实现 IDisposable 的对象的引用超出作用域时自动调用其 Dispose。实现此目的的语法涉及 using 关键字——尽管现在是在完全不同的上下文中，与命名空间无关。以下代码生成的 IL 代码与刚才所示的 try 块等效：

```
using (ResourceGobbler theInstance = new ResourceGobbler())
{
    // do your processing
}
```

using 语句后跟括号中的引用变量声明和实例化，会使该变量的作用域限定在随附的语句块中。此外，当该变量超出作用域时，其 Dispose 方法会自动调用，即使发生异常也是如此。但是，如果你已经在使用 try 块来捕获其他异常，那么避免使用 using 语句，而是直接在现有 try 块的 Finally 子句中调用 Dispose，会更简洁并避免额外的代码缩进。

> NOTE 对于某些类，Close 方法的概念比 Dispose 更合理，例如在处理文件或数据库连接时。在这些情况下，通常会实现 IDisposable 接口，然后实现一个单独的 Close 方法，该方法仅调用 Dispose。这种方法在使用你的类时提供了清晰度，并支持 C# 提供的 using 语句。

## 实现 IDisposable 和析构函数

前面的章节讨论了释放你创建的类所使用的非托管资源的两种替代方案

- 析构函数的执行由运行时强制执行，但具有不确定性，并且由于垃圾回收的工作方式，会对运行时造成不可接受的开销。
- IDisposable 接口提供了一种机制，使用户能够控制类何时释放资源，但需要自律以确保调用 Dispose。

一般来说，最佳方法是同时实现这两种机制，以兼得两者的优势并克服其局限性。你实现 IDisposable 是假设程序员会正确调用 Dispose，但也会实现一个析构函数作为安全机制，以防 Dispose 未被调用。以下是双重实现的示例：

```
using System;

public class ResourceHolder: IDisposable
{
    private bool isDisposed = false;

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!isDisposed)
        {
            if (disposing)
            {
                // Cleanup managed objects by calling their
                // Dispose() methods.
            }
            // Cleanup unmanaged objects
        }
        isDisposed = true;
    }

    ~ResourceHolder()
    {
        Dispose(false);
    }

    public void SomeMethod()
    {
        // Ensure object not already disposed before execution of any method
        if (!isDisposed)
        {
            throw new ObjectDisposedException("ResourceHolder");
        }

        // method implementation...
    }
}
```

从这段代码可以看出，有一个带有一个 `bool` 参数的第二个 `protected` 重载 `Dispose`——这就是执行所有清理工作的方法。`Dispose(bool)` 由析构函数和 `IDisposable.Dispose` 共同调用。这种方法的要点是确保所有清理代码都在同一个位置。

传递给 `Dispose(bool)` 的参数指示 `Dispose(bool)` 是由析构函数还是由 `IDisposable.Dispose` 调用的——`Dispose(bool)` 不应在代码中的其他任何地方调用。其思路如下：

- 如果使用者调用 `IDisposable.Dispose`，则表示应清理与该对象关联的所有托管和非托管资源。
- 如果已调用析构函数，则所有资源仍需要清理。但是，在这种情况下，你知道析构函数一定是由垃圾回收器调用的，不应尝试访问其他托管对象，因为你无法再确定它们的状态。在这种情况下，最好的做法是清理已知的非托管资源，并希望任何引用的托管对象也具有能够执行自身清理工作的析构函数。

`isDisposed` 成员变量指示对象是否已被释放，并确保你不会尝试多次释放成员变量。它还允许你在执行任何实例方法之前测试对象是否已被释放，如 `SomeMethod` 所示。这种简单的方法不是线程安全的，并且依赖于调用者确保同一时间只有一个线程调用该方法。要求使用者强制实施同步是一个合理的假设，并且在 .NET 类库中反复使用（例如在 `Collection` 类中）。线程和同步在第 21 章“线程、任务和同步”中讨论。

最后，`IDisposable.Dispose` 包含对 `System.GC.SuppressFinalize` 方法的调用。`GC` 是表示垃圾回收器的类，而 `SuppressFinalize` 方法告诉垃圾回收器，某个类不再需要调用其析构函数。因为你的 `Dispose` 实现已经完成了所有必需的清理工作，所以析构函数无事可做。调用 `SuppressFinalize` 意味着垃圾回收器将把该对象视为根本没有析构函数。

## UNSAFE CODE

正如你刚才所见，C# 非常擅长向开发者隐藏大部分基本内存管理，这要归功于垃圾回收器和引用的使用。但是，有时你会希望直接访问内存。例如，你可能想要访问外部（非 .NET）DLL 中的某个函数，该函数需要将指针作为参数传递（许多 Windows API 函数都如此），或者出于性能考虑。本节将探讨提供对内存内容直接访问的 C# 功能。

### 使用指针直接访问内存

虽然我们仿佛在介绍一个新话题来介绍 `pointers`，但实际上指针绝非新事物。你在代码中一直在自由地使用引用，而引用只是一个类型安全的指针。你已经看到，表示对象和数组的变量实际上存储的是相应数据（被引用对象）所在的内存地址。指针只是一个以与引用相同的方式存储其他东西地址的变量。区别在于，C# 不允许你直接访问引用变量中包含的地址。使用引用时，变量在语法上被视为存储了被引用对象的实际内容。

C# 引用的设计旨在使语言更易于使用，并防止你无意中做出会损坏内存内容的事情。但是，使用指针时，实际内存地址对你可用。这使你能够执行新的操作。例如，你可以向地址添加 4 个字节，以检查甚至修改内存中再往后 4 个字节处存储的任何数据。

使用指针的两个主要原因是：

- 向后兼容性——尽管 .NET 运行时提供了所有功能，但仍然可以调用本机 Windows API 函数，对于某些操作，这可能是完成任务的唯一方法。这些 API 函数通常用 C 编写，并且通常需要指针作为参数。但是，在许多情况下，可以以避免使用指针的方式编写 DllImport 声明——例如，通过使用 System.IntPtr 类。
- 性能——在速度至关重要的那些场合，指针可以提供通往优化性能的途径。如果你知道自己在做什么，可以确保以最高效的方式访问或操作数据。但是，请注意，大多数情况下，你的代码中还有其他区域，可以在不诉诸使用指针的情况下进行必要的性能改进。尝试使用代码分析器查找代码中的瓶颈——Visual Studio 中包含一个。

底层内存访问是有代价的。使用指针的语法比引用类型更复杂，指针无疑也更难正确使用。你需要良好的编程技能，以及仔细且逻辑地思考代码在做什么的出色能力，才能成功地使用指针。否则，使用指针时很容易在程序中引入微妙且难以查找的错误。例如，很容易覆盖其他变量、导致栈溢出、访问不存储任何变量的内存区域，甚至覆盖 .NET 运行时所需的关于你的代码的信息，从而导致程序崩溃。

此外，如果你使用指针，你的代码必须获得运行时代码访问安全机制授予的高级别信任，否则将不允许执行。在默认代码访问安全策略下，只有当你的代码在本地计算机上运行时才有可能。如果你的代码必须从远程位置（例如 Internet）运行，用户必须授予你的代码额外权限才能工作。除非用户信任你和你的代码，否则他们不太可能授予这些权限。代码访问安全在第 22 章“安全”中有更详细的讨论。

尽管存在这些问题，指针在编写高效代码时仍然是一个非常强大且灵活的工具。

> WARNING 我们强烈建议不要不必要地使用指针，因为你的代码不仅更难编写和调试，而且还会无法通过 CLR 强制执行的内存类型安全检查，该内容在第 1 章“.NET 架构”中讨论。

### 使用 unsafe 关键字编写不安全代码

由于指针相关的风险，C# 仅允许在你专门为此目的标记的代码块中使用指针。为此使用的关键字是 unsafe。你可以像这样将单个方法标记为不安全：


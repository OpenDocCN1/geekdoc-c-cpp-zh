

![](img/2f1aa64dd495785f02701c4a6de4cd61_72_0.png)

图 1.2: 调度器演示 Dispose 和 Finalize 方法的操作

button. 除消息框外，此类应作为您可能希望编写的任何资源包装类的起点。

## LISTING 1.1: 分配和释放 ResourceWrapper 类的事件处理程序

```
ResourceWrapper rw = null;

private void cmdCreate_Click(object sender, EventArgs e)
{
    rw = new ResourceWrapper();
}

private void cmdDispose_Click(object sender, EventArgs e)
{
    if (rw == null)
        MessageBox.Show("rw == null -> Exception! ");
    else
        rw.Dispose();
}

private void cmdSuppress_Click(object sender, EventArgs e)
{
    if (rw == null)
        MessageBox.Show("rw == null -> Exception! ");
    else
        GC.SuppressFinalize(rw);
}

private void cmdDereference_Click(object sender, EventArgs e)
{
    rw = null;
}

private void cmdCollect_Click(object sender, EventArgs e)
{
    GC.Collect();
}
```

您可能需要更改清单 1.1 中的代码，以调用支持 Dispose 方法的基类的 Dispose 方法。我们为 ResourceWrapper 类注释掉了该调用，因为其基类 Object 没有 Dispose 方法。

ResourceWrapper 类代码除了构造函数外，还展示了三个标准清理方法。这些方法的声明——两个 Dispose 方法和一个 Finalize 方法——如下所示：

```
public void Dispose()
protected void Dispose(bool bDisposing)
<<class_name>>
```

清单 1.2 显示了 ResourceWrapper 类的代码。

## LISTING 1.2: ResourceWrapper 类

```
// Simple resource wrapper class to demonstrate managed-code
// support for manual cleanup functions
//
public class ResourceWrapper : System.Object, IDisposable
{
    public ResourceWrapper()
    {
        MessageBox.Show("Constructor called");
    }
    ~ResourceWrapper()
    {
        MessageBox.Show("Finalize called");
        Dispose(false);
    }
    public void Dispose()
    {
        MessageBox.Show("Public Dispose called");
        Dispose(true);
        // Call Dispose when supported by base class.
        // base.Dispose();
    }
    protected void Dispose(bool bDisposing)
    {
        if (bDisposing)
            MessageBox.Show("Dispose(true) -- are disposing");
        else
            MessageBox.Show("Dispose(false) -- are finalizing");
    } // class ResourceWrapper
}
```

## 1.2.6.4 弱引用

涉及垃圾回收器的另一种特殊情况是标记为弱引用的对象。内存是一种稀缺资源，必须谨慎管理，但某些算法在内存更充足时运行速度更快。弱引用允许您倾向于使用更多内存以获得更好的性能，但如果这种使用导致其他更关键需求的内存短缺，垃圾回收器仍可以回收该内存。出于良好性能的考虑，允许丢弃低优先级数据，或许比强制垃圾回收器丢弃 JIT 代码池中的代码更好。

弱引用向垃圾回收器提供一个提示，表明该对象易于替换。垃圾回收器将仅通过弱引用可访问的任何对象解释为不可达。对于嵌套在带有弱引用的对象中的对象也是如此。仅通过弱引用可达的对象将被垃圾回收。但是，同时拥有弱引用和普通引用的对象不会被垃圾回收。

弱引用由 WeakReference 类支持。创建 WeakReference 对象时，您将对象引用传递给构造函数。可以通过 WeakReference 对象的 Target 属性获取该对象引用。当目标仍驻留在内存中时，布尔型 IsAlive 属性返回 true。要访问对象的内容，请将目标复制到普通变量中，该变量随后提供强引用，以防止在使用对象时对象被垃圾回收。

14. 完全限定名：System.WeakReference.

## 1.2.7 本机数据的手动内存管理

垃圾回收器提供托管内存的自动回收。许多托管类是围绕本机操作系统对象的包装器并处理对象清理。在某些情况下，清理是自动的，而在其他情况下则是手动的（或最多是半自动的）。

但是，当托管代码调用本机操作系统函数来创建本机操作系统对象时，不会为这些对象提供自动清理。（这就是为什么此类对象被称为 *非托管对象*。）当您的程序这样做时，您的程序必须提供手动清理——即手动垃圾回收。

使用本机代码的程序员必须跟踪所有已分配的内存。在某些情况下，分配是通过特定的内存分配函数（例如 `malloc`、`LocalAlloc`、`GlobalAlloc`、`HeapAlloc`、`VirtualAlloc` 或 `MapViewOfFile`）进行的。在其他情况下，内存分配是进行某些操作系统调用的副作用。例如，创建窗口会导致内存分配，创建各种图形绘图对象（如笔、刷子、字体和位图）也是如此。未能在本机代码中正确跟踪和清理内存会导致内存泄漏。内存泄漏可能导致程序——甚至操作系统本身——崩溃。附录 B 包含一个表格，总结了通过 Win32 API 可用的 Windows CE 系统对象以及相关的分配和清理函数。

在大多数情况下，.NET Compact Framework 程序员不需要分配和释放本机操作系统对象。相反，最好依赖 .NET Compact Framework 类来处理管理此类对象的细节。这对于图形对象尤其如此，但对于其他类型的对象也是如此。在可用时，我们建议您像我们一样，为任何本机操作系统对象使用托管代码等效项。

## 1.3 结论

移动电话无处不在，并且每天都在变得更智能、更个人化、更普及。移动电话比最个人化的计算机更具个人化，因为它们随处携带。您开发移动软件的决定意味着您的用户几乎可以从任何他们可能去的地方享受您的创新。

尽管本书的主题是为 .NET Compact Framework 编写托管代码，但您可能会发现项目的一部分将涉及与 Win32 API 以及 .NET Compact Framework 进行交互。在某些情况下，纯 Win32 解决方案是唯一可行的方式。在其他情况下，您可以将一些托管代码与一些 Win32 代码结合使用。我们在第 3 章中讨论了在托管代码中访问 Win32 函数时使用 P/Invoke 的方法。

托管代码运行时提供的最重要的增强功能之一涉及其内存管理支持。作为背景，本章讨论了托管运行时如何将内存划分为三个区域。一个内存区域保存类元数据；加载后，类元数据将保留在内存中。第二个内存区域是 JIT 代码池，其中包含从 MSIL 转换为本机机器指令的方法。第三个内存区域由垃圾回收器池组成，用于保存已分配对象的实例数据。

垃圾回收器以大多不可见的方式回收不可达托管对象的内存。如我们所示，程序可以调用 `GC` 类中的方法来查找正在使用的内存量，并强制垃圾回收器执行标记和清扫操作。虽然您可能会想调用垃圾回收器，但一般来说，这种做法会导致您的应用程序运行速度变慢。我们建议您避免手动触发垃圾回收器，并信任托管运行时已正确调整，以便在需要回收内存时进行回收。

包装本机资源的类可以实现两种不同类型的清理方法：`Dispose` 方法和 `Finalize` 方法。为了帮助托管代码程序员了解何时需要清理本机操作系统资源，附录 B 提供了本机对象表以及有关分配和释放这些对象的函数的详细信息。


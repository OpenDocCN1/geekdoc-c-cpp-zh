

' Perform cleanup here
End Sub
End Class
```

代码片段来自 ProVB_FinalizationDemoDispose.vb

DemoDispose 类重写了 Finalize 方法，并实现了执行任何必要清理的代码。此类将实际清理代码放在 Finalize 方法中。为确保 Dispose 方法仅调用一次 Finalize，会检查私有 m_disposed 字段的值。Finalize 方法运行后，该值将设置为 True。然后，该类会调用 GC.SuppressFinalize，以确保在对象被回收时，GC 不会对此对象调用 Finalize 方法。如果需要实现 Finalize 方法，这是首选的实现模式。

此示例在 Finalize 方法中实现了对象的所有清理代码，以确保在 GC 回收对象之前正确清理对象。Finalize 方法仍然充当安全网，以防在 GC 回收对象之前未调用 Dispose 或 Close 方法。

## IDisposable 接口

在某些情况下，Finalize 行为不可接受。对于正在使用昂贵或有限资源（如数据库连接、文件句柄或系统锁）的对象，最好确保在对象不再需要时立即释放该资源。

实现此目的的一种方法是实现一个由客户端代码调用的方法，以强制对象清理并释放其资源。这不是完美的解决方案，但可行。此清理方法必须由使用对象的代码直接调用，或通过使用 Using 语句来调用。Using 语句允许您将对象的生命周期封装在有限范围内，并自动调用 IDisposable 接口。

.NET Framework 提供 IDisposable 接口，以规范清理逻辑的声明。请注意，实现 IDisposable 接口也意味着对象已重写 Finalize 方法。由于无法保证会调用 Dispose 方法，因此如果尚未执行清理代码，Finalize 触发清理代码至关重要。

拥有自定义终结器可确保，一旦释放，垃圾回收机制最终会通过运行其 Finalize 方法来查找并终止对象。但是，正确处理时，IDisposable 接口可确保立即执行任何清理，因此资源不会在不需要的时间后继续被消耗。

请注意，任何从 System.ComponentModel.Component 派生的类都会自动继承 IDisposable 接口。这包括 Windows Forms UI 中使用的所有窗体和控件，以及 .NET Framework 中的各种其他类。由于此接口是继承的，让我们根据前面章节中定义的 Person 类来审查 IDisposable 接口的自定义实现。第一步是在类顶部添加对接口的引用：

```
Public Class Person
Implements IDisposable
```

    , and override Finalize() below.
    ' TODO: set large fields to null.
    End If
    Me.disposedValue = True
End Sub

' TODO: override Finalize() only if Dispose(ByVal disposing As Boolean) above
'     has code to free unmanaged resources.
Protected Overrides Sub Finalize()
    ' Do not change this code.  Put cleanup code in
    '     Dispose(ByVal disposing As Boolean) above.
    MyBase.Finalize()
End Sub

' This code added by Visual Basic to correctly implement the disposable pattern.
Public Sub Dispose() Implements IDisposable.Dispose
    ' Do not change this code.  Put cleanup code in
    '     Dispose(ByVal disposing As Boolean) above.
    Dispose(True)
    GC.SuppressFinalize(Me)
End Sub
#End Region
```

代码片段来自 ProVB_FinalizationPerson.vb

请注意 Overridable 和 Overrides 关键字的使用。自动插入的代码遵循实现 IDisposable 接口和 Finalize 方法的最佳实践设计模式。其理念是将所有清理代码集中到单个方法中，该方法由 Dispose 方法或 Finalize 方法根据情况调用。

因此，您可以按照插入代码中的 TODO: 注释添加清理代码。如在第 1 章中所述，Visual Studio 的文本解析器会识别 TODO: 关键字，从而在任务列表中触发一个条目，以提醒您在项目完成前完成此代码。由于此代码释放托管对象（Hashable），因此显示如下所示：

```
Protected Overridable Sub Dispose(ByVal disposing As Boolean)
    If Not Me.disposedValue Then
        If disposing Then
            ' TODO: dispose managed state (managed objects).
        End If

        ' TODO: free unmanaged resources (unmanaged objects)
        '     and override Finalize() below.
        ' TODO: set large fields to null.
    End If
    Me.disposedValue = True
End Sub
```

代码片段来自 ProVB_FinalizationPerson.vb

在此示例中，我们使用此方法来释放 mPhoneNo 变量所指向对象的引用。虽然并非严格必要，但这说明了在调用 Dispose 方法时，代码如何释放其他对象。通常，由客户端代码在适当的时间调用此方法以确保发生清理。通常，应在代码使用完对象后尽快执行此操作。

这并不总是听起来那么容易。特别是，一个对象可能被多个变量引用，仅因为一个类中的代码正在从一个变量中取消对对象的引用，并不意味着它已被所有其他变量取消引用。如果在其他引用仍然存在时调用了 Dispose 方法，则该对象可能变得不可用，并通过这些其他引用调用时导致错误。这个问题没有简单的解决方案，因此如果您选择使用 IDisposable 接口，则需要仔细设计。

## 使用 IDisposable

使用 IDisposable 接口的一种方法是在引用类的所有位置手动插入对接口实现的调用。例如，在应用程序的 Form1 代码中，您可以重写窗体的 OnLoad 事件。您可以使用此方法的自定义实现来创建 Person 对象的实例。然后，为窗体的 OnClosed 事件创建自定义处理程序，并通过释放 Person 对象来确保清理。为此，请向窗体添加以下代码：

```
Private Sub Form_Closed(ByVal sender As Object,
    ByVal e As System.EventArgs) Handles MyBase.Closed
    CType(mPerson, IDisposable).Dispose()
End Sub
```

代码片段来自 ProVB_Finalization/Form1.vb

OnClosed 方法在窗体关闭时运行，因此是执行清理工作的合适位置。请注意，由于 Dispose 方法是次要接口的一部分，因此需要使用 CType 方法来访问该特定接口，以便调用该方法。

此解决方案适用于在窗体中使用实现 IDisposable 的对象的模式，但对于其他模式（例如对象作为 Web 服务一部分使用时）则不太有用。事实上，即使对于窗体，此模式也有些局限，因为它要求窗体在创建窗体时定义对象，而不是在创建窗体之前创建对象，或仅在窗体内的其他事件中发生的某些其他场景。

对于这些情况，.NET 2.0 引入了新的命令关键字：Using。Using 关键字是一种快速封装实现 IDisposable 的对象生命周期的方法，并确保正确调用 Dispose 方法：

```
Dim mPerson As New Person()
Private Sub Form_Load(ByVal sender As System.Object,
    ByVal e As System.EventArgs) Handles MyBase.Load
    Using (mPerson)
        'Insert custom method calls
    End Using
End Using
```

代码片段来自 ProVB_Finalization/Form1.vb

前面的语句分配 mPerson 对象的新实例。Using 命令随后指示编译器在执行 End Using 命令时自动清理此对象的实例。结果是确保调用 IDisposable 接口的一种更清晰的方法。

## 对象的更快内存分配

CLR 引入了托管堆的概念。对象在托管堆上分配，CLR 负责以类型安全的方式控制对这些对象的访问。托管堆的一个优势是其上的内存分配非常高效。当非托管代码（如 Visual Basic 6 或 C++）在非托管堆上分配内存时，通常会扫描某种数据结构，以查找足够大的空闲内存块来容纳分配。相比之下，CLR 只需跟踪指向内存中下一个空闲位置的指针。当需要在堆上创建对象时，CLR 会在先前分配的堆顶部分配内存，然后相应地递增对堆分配末尾的引用。图 4-4 说明了 .NET 中托管堆上发生情况的简化：

- State 1 — 带有对堆上端点引用的压缩内存堆。

- State 2 — 对象 B 虽然不再被引用，但仍保留在当前内存位置。内存未被释放，并且不会更改堆上内存或其他对象的分配。


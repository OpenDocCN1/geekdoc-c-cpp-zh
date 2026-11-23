

```
// release resource
}
```

```
// C++/CLI
public ref class Resource
{
public:
    ~Resource()
    {
    }
    // release resource
};
```

```
' Visual Basic
Public Class Resource
    Implements IDisposable
    Public Sub Dispose() Implements IDisposable.Dispose
        ' Release resource
    End Sub
End Class
```

```
// F#
type Resource() as this =
    interface IDisposable with
        member this.Dispose() = printfn "release resource"
```

> 使用 C++/CLI 时，Dispose() 方法通过 delete 语句调用。

## using 语句

C# using 语句实现了一种获取/使用/释放模式，以便在资源不再使用时立即释放资源，即使发生异常也是如此。编译器会创建一个 try/finally 语句，并在 finally 块中调用 Dispose 方法。Visual Basic 与 C# 一样支持 using 语句。C++/CLI 对此问题有更优雅的解决方案。如果局部声明引用类型，编译器会创建一个 try/finally 语句，在块末尾调用 Dispose() 方法。F# 提供了两种不同的构造来轻松支持资源管理。use 绑定在值超出作用域时会自动调用 Dispose() 方法。using 表达式创建一个必须释放的对象，并在调用的函数末尾释放该对象。在此示例中，在创建 Resource 对象后调用函数 bar：

```
// C#
using (Resource r = new Resource())
{
    r.Foo();
}
```

```
// C++/CLI
{
    Resource r;
    r.Foo();
}
```

```
' Visual Basic
Using r As New Resource
    r.Foo()
End Using
```

```
// F# use binding
let ra =
    use r = new Resource()
    r.Foo()

// r.Dispose called implicitly

// F# use expression
let bar (r : Resource) =
    r.Foo()

using (new Resource()) bar
```

## 重写 Finalize

如果类包含必须释放的本机资源，则该类必须重写 Object 类的 Finalize() 方法。在 C# 中，这是通过编写析构函数来完成的。C++/CLI 使用 : 前缀的特殊语法来定义终结器。在终结器中，不能释放也具有终结器的包含对象，因为终结顺序无法保证。这就是为什么 Dispose 模式定义了一个带有布尔参数的额外 Dispose() 方法。在 C++/CLI 中，不需要在代码中实现此模式，因为编译器会完成此操作。C++/CLI 析构函数实现了两个 Dispose() 方法。在 Visual Basic 中，Dispose() 和终结器都必须手动实现。但是，大多数 Framework 类并不直接使用本机资源，而是借助其他类。在 Visual Basic 中，通常不需要重写 Finalize() 方法，但通常需要实现 Dispose() 方法。

> 在 C# 中编写析构函数会重写基类的 Finalize() 方法。C++/CLI 析构函数实现 IDisposable 接口。

```
// C#
public class Resource : IDisposable
{
    ~Resource() // Override Finalize
    {
        Dispose(false);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (disposing) // dispose embedded members
        {
        }
        // release resources of this class
        GC.SuppressFinalize(this);
    }

    public void Dispose()
    {
        Dispose(true);
    }
}
```

```
// C++/CLI
public ref class Resource
{
public:
    ~Resource() // Implement IDisposable
    {
        this->!Resource();
    }
    !Resource() // override Finalize
    {
        // release resource
    }
};
```

代码片段 CPPCLI/Resource.h

```
' Visual Basic
Public Class Resource
    Implements IDisposable
    Public Sub Dispose() Implements IDisposable.Dispose
        Dispose(True)
        GC.SuppressFinalize(Me)
    End Sub
    Protected Overridable Sub Dispose(ByVal disposing As Boolean)
        If disposing Then
            ' Release embedded resources
        End If
        ' Release resources of this class
    End Sub
    Protected Overrides Sub Finalize()
        Try
            Dispose(False)
        Finally
            MyBase.Finalize()
        End Try
    End Sub
End Class
```

代码片段 VisualBasic/Resource.vb

## 委托

委托——类型安全的方法指针——在第 8 章“委托、Lambda 表达式和事件”中讨论。在所有四种语言中，都可以使用关键字 delegate 来定义委托。区别在于使用委托的方式。

示例代码展示了一个包含静态方法 Foo() 和实例方法 Bar() 的类 Demo。这两个方法都由类型为 DemoDelegate 的委托实例调用。DemoDelegate 被声明为调用具有 void 返回类型和 int 参数的方法。

使用委托时，C# 支持委托推断，编译器会创建委托实例并传递方法的地址。

在 C# 和 C++/CLI 中，可以使用 + 运算符将两个委托合并为一个：

```
// C#
public delegate void DemoDelegate(int x);
public class Demo
{
    public static void Foo(int x) { }
    public void Bar(int x) { }
}
```

```
Demo d = new Demo();
DemoDelegate d1 = Demo.Foo;
DemoDelegate d2 = d.Bar;
DemoDelegate d3 = d1 + d2;
d3(11);
```

代码片段 CSharp/DelegateSample.cs

C++/CLI 不支持委托推断。在 C++/CLI 中，必须创建委托类型的新实例，并将方法的地址传递给构造函数：

```
// C++/CLI
public delegate void DemoDelegate(int x);
public ref class Demo
{
public:
    static void Foo(int x) { }
    void Bar(int x) { }
};
Demo ^ d = gcnew Demo();
DemoDelegate ^ d1 = gcnew DemoDelegate(d, Demo::Foo);
DemoDelegate ^ d2 = gcnew DemoDelegate(d, &Demo::Bar);
DemoDelegate ^ d3 = d1 + d2;
d3(11);
```

代码片段 CPPCLI/DelegateSample.h

与 C++/CLI 类似，Visual Basic 不支持委托推断。必须创建委托类型的新实例，并传递方法的地址。Visual Basic 具有 AddressOf 运算符来传递方法的地址。

Visual Basic 不为委托重载 + 运算符，因此需要调用委托类的 Combine() 方法。Delegate 类写在括号内，因为 Delegate 是 Visual Basic 关键字，因此无法使用同名类。在 Delegate 周围加上括号可确保使用的是类而不是 Delegate 关键字：

```
' Visual Basic
Public Delegate Sub DemoDelegate(ByVal x As Integer)
Public Class Demo
    Public Shared Sub Foo(ByVal x As Integer)
    End Sub
    Public Sub Bar(ByVal x As Integer)
    End Sub
End Class
Dim d As New Demo()
Dim d1 As New DemoDelegate(AddressOf Demo.Foo)
Dim d2 As New DemoDelegate(AddressOf d.Bar)
Dim d3 As DemoDelegate = [Delegate].Combine(d1, d2)
d3(11)
```

代码片段 VisualBasic/DelegateDemo.vb

在 F# 中，作为对象的函数是一等公民。与其他 .NET 语言的互操作性一样，需要委托——因此语法似乎更复杂。在 F# 中，委托是通过将 delegate 关键字分配给类型名并定义参数和返回类型来声明的。对于 DemoDelegate，参数的类型是 int，返回类型是 unit（类似于 C# 中的 void）。

示例类型定义了静态成员 Foo 和实例成员 Bar。这两个成员都满足委托类型的要求。

变量 d1 是引用 Demo.Foo 方法的委托变量，d2 引用实例方法 Bar。声明了带有 DemoDelegate 和 int 参数的函数 invokeDelegate，用于调用委托引用的函数。它调用委托类的 Invoke 方法并传递 int 参数。声明 invokeDelegate 函数后，通过传递委托实例 d1 和值 33 来调用它。要合并委托，需要调用 Delegate.Combine() 方法。由于 Combine() 需要两个委托参数并返回委托类型，因此需要向上转换和向下转换。在此示例中，使用 F# 语法 :> 将 d1 转换为基类型 Delegate，使用 :?> 将 Delegate 类型 d33 转换为派生类 DemoDelegate。除了使用 :> 和 :?> 之外，使用关键字 upcast 和 downcast 也是合法的：

```
// F#
type DemoDelegate = delegate of int -> unit

type Demo() as this =
    static member Foo(x : int) =
        printfn "Foo %d" x
    member this.Bar(x : int) =
        printfn "Bar %d" x

// F# using delegate
let d = Demo()
let d1 : DemoDelegate = new DemoDelegate(Demo.Foo)
let d2 : Delegate = new DemoDelegate(d.Bar)
let invokeDelegate (dlg : DemoDelegate) (x : int) =
    dlg.Invoke(x)

invokeDelegate d1 33

let d3 = Delegate.Combine(d1, d2) :> DemoDelegate
let d11 = d1 :> Delegate
let d22 = d2 :> Delegate
let d33 : Delegate = Delegate.Combine(d11, d22)
let d3 = d33 :?> DemoDelegate
invokeDelegate d3 11
```

## 事件

使用 event 关键字，可以实现基于委托的订阅机制。同样，所有语言都定义 event 关键字来从类提供事件。类 EventDemo 触发名为 DemoEvent 且类型为 DemoDelegate 的事件。

在 C# 中，触发事件的语法类似于对事件的方法调用。只要没有人注册到事件，事件变量就是 null，因此在触发事件之前必须进行非 null 检查。通过使用 += 运算符并借助委托推断传递处理程序方法的地址来注册处理程序方法：

```
// C#
public class EventDemo
{
    public event DemoDelegate DemoEvent;
    public void FireEvent()
    {
        if (DemoEvent != null)
            DemoEvent(44);
    }
}

public class Subscriber
{
    public void Handler(int x)
    {
```


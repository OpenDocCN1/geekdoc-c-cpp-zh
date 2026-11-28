
`try` 语句的 `try` 块在 `try` 语句可达时可达。

`try` 语句的 `catch` 块在 `try` 语句可达时可达。

`try` 语句的 `finally` 块在 `try` 语句可达时可达。

如果以下两点均为真，则 `try` 语句的终点可达：

- `try` 块的终点可达，或至少一个 `catch` 块的终点可达。
- 如果存在 `finally` 块，则 `finally` 块的终点可达。

## 8.11 checked 和 unchecked 语句

checked 和 unchecked 语句用于控制整数类型算术运算和转换的溢出检查上下文。

```
checked-statement:
 checked  block
```

```
unchecked-statement:
 unchecked  block
```

`checked` 语句会导致块中的所有表达式在 checked 上下文中求值。`unchecked` 语句会导致块中的所有表达式在 unchecked 上下文中求值。

`checked` 和 `unchecked` 语句与 `checked` 和 `unchecked` 运算符（§7.6.12）完全等价，区别在于它们作用于块而非表达式。

## 8.12 lock 语句

`lock` 语句为给定对象获取互斥锁，执行一条语句，然后释放锁。

```
lock-statement:
 lock ( expression ) embedded-statement
```

`lock` 语句的表达式必须表示已知为 `reference-type` 的类型的值。`lock` 语句的表达式永远不会执行隐式装箱转换（§6.1.7），因此如果表达式表示值类型的值，则是编译时错误。

形式为

```
lock (x) ...
```

的 lock 语句，其中 x 是引用类型的表达式，与以下内容精确等价

```
bool __lockWasTaken = false;
try {
    System.Threading.Monitor.Enter(x, __lockWasTaken);
    ...
}
finally {
    if (__lockWasTaken)System.Threading.Monitor.Exit(x);
}
```

区别在于 x 只求值一次。

> > BILL WAGNER lock() 语句提供了额外的编译器检查，以防止尝试锁定值类型。

在持有互斥锁期间，同一执行线程中运行的代码也可以获取并释放锁。但是，其他线程中运行的代码在锁释放前被阻止获取锁。

不建议锁定 System.Type 对象以同步对静态数据的访问。其他代码可能会对同一类型进行锁定，这可能导致死锁。更好的方法是通过锁定私有静态对象来同步对静态数据的访问。例如：

```
class Cache
{
    private static readonly object synchronizationObject = new object();

    public static void Add(object x) {
        lock (Cache.synchronizationObject) {
            ...
        }
    }

    public static void Remove(object x) {
        lock (Cache.synchronizationObject) {
            ...
        }
    }
}
```

![](img/1951d9c1189743fdeb88db2cbfdf4aef_460_0.png)

> JOSEPH ALBAHARI 一个良好的策略是：在编写面向公众的库时，从一开始就使静态函数线程安全（通常是在函数内部实现锁定，如本示例所示）。对于使用者来说，在调用静态方法或属性时加锁要困难得多（甚至不可能），因为他们不知道函数是从哪些其他位置被调用的。

## 8.13 using 语句

using 语句获取一个或多个资源，执行一条语句，然后释放资源。

> ERIC LIPPERT 正如规范在此明确指出的，using 语句的目的是确保资源的获取和及时释放。通常，这将包括操作系统中的某些非托管资源，例如文件句柄。尽快停止使用资源是礼貌的；当你使用完该文件后，其他程序可能想要读取它。我不建议使用 using 语句来强制执行程序不变量。例如，有时会看到这样的代码：
> using(new TemporarilyStopReportingErrors()) AttemptSomething();
> 这里 TemporarilyStopReportingErrors 是一种类型，其构造函数作为副作用关闭错误报告，而其释放方法将其重新打开。我认为这种（不幸地普遍存在）做法是对 using 语句的滥用；程序副作用不是资源，在构造函数和释放器中引起全局副作用似乎是个坏主意。我会改用 try-finally 构造来编写此代码。

```
using-statement:
    using ( resource-acquisition ) embedded-statement
resource-acquisition:
    local-variable-declaration
    expression
```

资源是实现 System.IDisposable 的类或结构体，后者包含一个名为 Dispose 的无参数方法。使用资源的代码可以调用 Dispose 来指示资源不再需要。如果未调用 Dispose，则自动释放最终会作为垃圾回收的结果发生。

> > **JOSEPH ALBAHARI** 调用 Dispose 绝不会以任何方式影响垃圾回收：当且仅当没有其他对象引用它时，对象才有资格进行自动垃圾回收。同样，垃圾回收不会影响释放。除非你编写一个显式进行此调用的终结器（析构函数），否则垃圾回收器不会调用 Dispose。
> 在 Dispose 方法中最常见的两项操作是释放非托管资源以及对其他引用或“拥有”的对象调用 Dispose。也可以在终结器中释放非托管资源，但此类操作意味着要等待不确定的时间才能让垃圾回收器触发。这就是 IDisposable 存在的原因。

如果 *资源获取* 的形式是 *局部变量声明*，则 *局部变量声明* 的类型必须是 `dynamic` 或可以隐式转换为 `System.IDisposable` 的类型。如果 *资源获取* 的形式是 *表达式*，则此表达式必须可以隐式转换为 `System.IDisposable`。

在 *资源获取* 中声明的局部变量是只读的，并且必须包含初始化器。如果嵌入语句尝试修改这些局部变量（通过赋值或 `++` 和 `--` 运算符）、获取它们的地址，或将它们作为 `ref` 或 `out` 参数传递，则会发生编译时错误。

using 语句被翻译为三部分：获取、使用和释放。资源的使用被隐式包含在带有 finally 子句的 try 语句中。此 finally 子句释放资源。如果获取了 null 资源，则不会调用 Dispose，也不会抛出异常。如果资源的类型是 `dynamic`，则在获取期间通过隐式动态转换（§6.1.8）将其动态转换为 `IDisposable`，以确保在使用和释放发生之前转换成功。

形式为

```
using (ResourceType resource = expression) statement
```

的 using 语句对应于三种可能的展开之一。当 ResourceType 是非可空值类型时，展开为

```
{
    ResourceType resource = expression;
    try {
        statement;
    }
    finally {
        ((IDisposable)resource).Dispose();
    }
}
```

否则，当 ResourceType 是可空值类型或 dynamic 以外的引用类型时，展开为

```
{
    ResourceType resource = expression;
    try {
        statement;
    }
    finally {
        if (resource != null) ((IDisposable)resource).Dispose();
    }
}
```

否则，当 ResourceType 是 dynamic 时，展开为

```
{
    ResourceType resource = expression;
    IDisposable d = (IDisposable)resource;
    try {
        statement;
    }
    finally {
        if (d != null) d.Dispose();
    }
}
```

在任一展开中，资源变量在嵌入语句中是只读的，且 d 变量对嵌入语句不可访问且不可见。

> > **PETER SESTOFT** 由于上述规则，using 语句也可以（滥）用于以如下样式声明只读局部变量：
> >
> > using (MyClass v = ...)
> > using (MyStruct s = ...) {
> >     ...
> > }
> >
> > 事实上，这是在 C# 中声明不可变局部变量的唯一方法，但这种方式既丑陋又奇怪。而且，它仅适用于实现 IDisposable 接口的 MyClass 和 MyStruct 等类型，而不适用于 int 和 string 等类型。从语言设计的角度来看，也许令人困惑的是：与结构体类型的只读字段（§10.5.2 和 §7.6.4）不同，结构体类型 MyStruct 的不可变资源变量 s 被视为变量而非值。因此，方法调用 s.SetX() 作用于存储在 s 中的结构体，而不是其副本。总的来说，这种行为表明 C# 中存在声明不可变局部变量和参数的机制，但不幸的是，它并未以可用的形式存在。

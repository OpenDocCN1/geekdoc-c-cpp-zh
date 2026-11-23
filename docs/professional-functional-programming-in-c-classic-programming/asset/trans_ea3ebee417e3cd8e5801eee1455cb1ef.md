

现在，在命令式应用程序中，对这个函数的调用可能如下所示：

```
DoSomething(0, BigCalculation());
```

作为第一个参数传递的不一定是字面量零，也可以是变量。重要的是，命令式程序员的思维过程决定了：“在调用 DoSomething() 之前，我需要先计算出要作为参数传递的值。” 因此，执行此序列将在控制台输出以下调试行：

```
BigCalculation called
DoSomething called
```

请注意，值 42 未显示。实际上，在给定场景中，该值从未被需要，因为只有函数 DoSomething 才知道的原因，结果是代码路径绕过了任何需要 b 的行。对 BigCalculation 的调用——以及由此浪费的大量时间——已被白费。在 DoSomething 之外，没有优雅的方法来预先判断 b 的值是否会被需要，因为这将涉及更复杂的算法，甚至复制检查相关状态信息的代码。无论如何，都需要传递 b 的某个值，因为 DoSomething 期望这样的值，即使它最终没有使用它。

那么，在此语境下，“偏好高阶函数”是什么意思？请看函数 DoSomething 的这个变体：

```
private static void HigherOrderDoSomething(Func<int> a, Func<int> b) {
    Console.WriteLine("HigherOrderDoSomething called");

    if (a() != 0)
        Console.WriteLine(b());
}
```

区别在于，不再接收两个整数参数 a 和 b，而是参数现在是返回这些整数的函数。使用 a 和 b 值的行也已更改，以反映必须调用这些函数才能返回值的事实。这实际上是一个小改动，在任何现有函数中都很容易实现。

对该函数的调用也随之改变：

```
DoSomething(() => 0, BigCalculation);
```

第一个参数的零值已包装在 lambda 表达式中（空括号表示该表达式不接受任何参数），而第二个参数则传递函数 BigCalculation，而不是 BigCalculation 返回的值。执行此代码现在会产生以下控制台输出：

```
DoSomething called
```

对 BigCalculation 的调用没有输出，因为这样的调用从未发生。该算法现在仅在实际需要 BigCalculation 的结果时才检索它。

## 显式惰性求值

显式惰性求值技术使用函数调用的封装，该封装可以传递并在任何点求值。该封装还提供缓存，因此实际方法调用最多只发生一次。

这种技术与本章介绍中提到的 Haskell 所采用的方法非常接近。不幸的是，在 C# 中它不能完全自动化；相反，封装类型必须显式指定，以替代“真实”返回类型。

FCSlib 提供了一个类 Lazy<T>，可用作函数调用的封装容器：

![](img/19ce05d83a9118fa54c72204e3284ad6_114_0.png)

```
public sealed class Lazy<T> {
    public Lazy(Func<T> function) {
        this.function = function;
    }

    public Lazy(T value) {
        this.value = value;
    }

    readonly Func<T> function;
    T value;
    bool forced;
    object forceLock = new object();
    Exception exception;

    public T Force() {
        lock (forceLock) {
            return UnsynchronizedForce();
        }
    }

    public T UnsynchronizedForce() {
        if (exception != null)
            throw exception;
        if (function != null && !forced) {
            try {
                value = function();
                forced = true;
            }
            catch (Exception ex) {
                this.exception = ex;
                throw;
            }
        }
        return value;
    }

    public T Value { get { return Force(); } }

    public bool IsForced { get { return forced; } }

    public bool IsException { get { return exception != null; } }

    public Exception Exception { get { return exception; } }
}
```

该类的实现和公共接口与 F# 库中使用的类似类相似。这个类非常简单直接——代码并非从 F# 复制，而是通过查看该类的公共 API，在 C# 中重新实现。它通过构造函数初始化，传入一个函数或一个值，该值在内部存储。Force() 和 UnsynchronizedForce() 方法以及 Value 属性可用于检索值，该值要么直接返回，要么先从函数中检索。该值最多只会被检索一次。

Lazy<T> 也会处理异常。封装函数抛出的任何异常都会被存储，并在每次访问 Lazy<T> 实例的值时重新抛出。这种行为在涉及多线程的用例中尤其可取，因为当函数抛出异常时，可以依赖 Lazy<T> 实例正确地“让每个线程知情”。

Lazy<T> 的最终特性是线程安全性。为了避免对 T 的限制，该类使用一个锁，该锁涵盖访问值的整个部分，而不仅仅是写操作。可以通过仅锁定写访问，甚至使用无锁方法来提高效率，但那样的话 T 就必须限制为引用类型。

使用 Lazy<T> 很简单，因为它可以用它所代表的值来替代，无论该值是在实例化时已知，还是仍需通过调用另一个函数来检索。有几种方法可以实例化 Lazy<T> 实例。首先，它可以实例化为表示一个已知的值：

```
var lazy42 = new Lazy<int>(42);
```

如果函数已编写为接受惰性参数，则此格式很方便。在这种情况下，Lazy<T> 可以直接表示该值，无需将其包装成函数（如“传递函数”部分所示）。如果需要调用另一个函数来检索值，Lazy<T> 可以这样实例化：

```
var lazyCalc = new Lazy<int>(BigCalculation);
```

在这一行中，BigCalculation 表示一个返回整数的函数，类似于“传递函数”示例中的函数。Lazy<T> 实例表示这个函数，并在通过调用 Force() 或 UnsynchronizedForce 方法或 Value 属性请求值时按需要调用它。

Functional 类中还有一对辅助函数，用于为值或函数实例化 Lazy<T>。前面的示例也可以这样写：

```
var lazy42 = Functional.Lazy(42);
var lazyCalc = Functional.Lazy<int>(BigCalculation);
```

一般来说，辅助函数的优势在于有时可以不带显式泛型类型参数来调用。不幸的是，C# 类型推断并不总是支持这一点，如 BigCalculation 行所示。这通常只是个人偏好问题——有些人在使用泛型时，发现读取函数调用比对象实例化更容易。

使用 Lazy<T> 的一个更有趣的示例涉及将其用作执行某些计算的函数的返回类型。以下是两个惰性加法函数的变体：

```
private static Lazy<int> LazyAdd(int x, int y) {
    return Functional.Lazy(() => x + y);
}
```

```
Func<int, Func<int, Lazy<int>>> lazyAdd =
    x => y => Functional.Lazy(() => x + y);
```

这两种情况的结果相同：一个接受两个参数并返回 Lazy<int> 作为其结果的函数。Functional.Lazy 辅助函数将函数作为参数，C# 编译器在闭包中提供 x 和 y 的实际值。因此，可以调用这些函数之一来获取加法结果，但实际计算被推迟到从 Lazy<T> 实例访问 Value 时才进行。请看这个更完整的示例：

```
private static Lazy<int> LazyAdd(int x, int y) {
    Console.WriteLine("Calling LazyAdd");
    return Functional.Lazy(() => {
        Console.WriteLine("Performing calculation");
        return x + y;
    });
}
```

...

```
Console.WriteLine("* Getting result*");
var result = LazyAdd(37, 5);
Console.WriteLine("* Accessing the result*");
Console.WriteLine(result.Value);
Console.WriteLine("* Accessing the result a second time*");
Console.WriteLine(result.Value);
```

在这里，LazyAdd 方法被添加了一些调试语句，因此你可以跟踪事件序列。在调用代码中，有一步是从 LazyAdd 检索结果，第二步是求值结果。控制台上的输出如下：

- 获取结果
- 调用 LazyAdd
- 访问结果


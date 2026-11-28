

前两个实例构造函数仅为缺失的参数提供默认值。两者都使用 `this(...)` 构造函数初始化器来调用第三个实例构造函数，后者实际执行初始化新实例的工作。其效果相当于可选构造函数参数：

```
Text t1 = new Text();        // Same as Text(0, null)
Text t2 = new Text(5, 10);   // Same as Text(5, 10, null)
Text t3 = new Text(5, 20, "Hello");       // Same as Text(5, 20, "Hello")
```

## 10.12 静态构造函数

静态构造函数是实现初始化封闭类类型所需操作的成员。静态构造函数使用 `static-constructor-declarations` 声明：

```
static-constructor-declaration:
attributes_opt static-constructor-modifiers identifier ( ) static-constructor-body
```

```
static-constructor-modifiers:
extern_opt static
static extern_opt
```

```
static-constructor-body:
block
;
```

静态构造函数声明可包含一组特性（§17）和 `extern` 修饰符（§10.6.7）。

静态构造函数声明的标识符必须命名声明静态构造函数的类。如果指定了其他名称，将发生编译时错误。

当静态构造函数声明包含 `extern` 修饰符时，该静态构造函数称为外部静态构造函数。因为外部静态构造函数声明不提供实际实现，其 `static-constructor-body` 由分号组成。对于所有其他静态构造函数声明，`static-constructor-body` 由指定要执行以初始化类的语句的块组成。这与返回类型为 `void` 的静态方法的 `method-body` 完全对应（§10.6.10）。

静态构造函数不被继承，且不能直接调用。

封闭类类型的静态构造函数在给定应用程序域中最多执行一次。静态构造函数的执行由应用程序域中首先发生的以下事件触发：

- 创建类类型的实例。
- 引用类类型的任何静态成员。

> **乔恩·斯凯特** 空静态构造函数的存在很有可能影响代码行为，因为它可能更改静态字段初始化器的执行时间点。如果您选择利用此行为，我强烈建议您至少在静态构造函数中包含一条注释，以解释您为何以及如何依赖其存在，以免在稍后日期被过于积极的维护者移除。

如果类包含执行开始的 `Main` 方法（§3.1），则该类的静态构造函数在调用 `Main` 方法之前执行。

要初始化新的封闭类类型，首先为该特定封闭类型创建一组新的静态字段（§10.5.1）。每个静态字段都初始化为其默认值（§5.2）。接下来，为这些静态字段执行静态字段初始化器（§10.4.5.1）。最后，执行静态构造函数。

### 示例

```
using System;

class Test
{
    static void Main()
    {
        A.F();
        B.F();
    }
}

class A
{
    static A()
    {
        Console.WriteLine("Init A");
    }
    public static void F()
    {
        Console.WriteLine("A.F");
    }
}

class B
{
    static B()
    {
        Console.WriteLine("Init B");
    }
    public static void F()
    {
        Console.WriteLine("B.F");
    }
}
```

必须生成以下输出

- Init A
- A.F
- Init B
- B.F

因为 A 的静态构造函数的执行由对 `A.F` 的调用触发，B 的静态构造函数的执行由对 `B.F` 的调用触发。

可以构造循环依赖，使带有变量初始化器的静态字段可以在其默认值状态下被观察到。

### 示例

```
using System;
class A
{
    public static int X;
    static A()
    {
        X = B.Y + 1;
    }
}
class B
{
    public static int Y = A.X + 1;
    static B() { }
    static void Main()
    {
        Console.WriteLine("X = {0}, Y = {1}", A.X, B.Y);
    }
}
```

生成以下输出：

```
X = 1, Y = 2
```

要执行 `Main` 方法，系统首先在类 B 的静态构造函数之前运行 `B.Y` 的初始化器。`Y` 的初始化器导致运行 A 的静态构造函数，因为引用了 `A.X` 的值。A 的静态构造函数接着计算 `X` 的值，在此过程中获取 `Y` 的默认值（即零）。因此 `A.X` 被初始化为 1。运行 A 的静态字段初始化器和静态构造函数的过程随后完成，返回到计算 `Y` 的初始值，其结果变为 2。

因为静态构造函数对每个封闭构造类类型恰好执行一次，所以它是强制对类型参数进行运行时检查的便利位置，这些检查无法通过约束（§10.1.5）在编译时检查。例如，以下类型使用静态构造函数强制类型参数必须是枚举：

```
class Gen<T> where T : struct
{
    static Gen()
    {
        if (!(typeof(T).IsEnum))
        {
            throw new ArgumentException("T must be an enum");
        }
    }
}
```

## 10.13 析构函数

**析构函数** 是实现销毁类实例所需操作的成员。析构函数使用 **析构函数声明** 声明：

```
destructor-declaration:
    attributes_opt extern_opt ~ identifier ( ) destructor-body
```

```
destructor-body:
    block
    ;
```

析构函数声明可包含一组特性（§17）。

析构函数声明符的标识符必须命名声明析构函数的类。如果指定了其他名称，将发生编译时错误。

当析构函数声明包含 `extern` 修饰符时，该析构函数称为 **外部析构函数**。因为外部析构函数声明不提供实际实现，其 `destructor-body` 由分号组成。对于所有其他析构函数，`destructor-body` 由指定要执行以销毁类实例的语句的块组成。`destructor-body` 与返回类型为 `void` 的实例方法的 `method-body` 完全对应（§10.6.10）。

析构函数不被继承。因此，类除了可能在该类中声明的析构函数外，没有其他析构函数。

由于析构函数必须没有参数，因此不能重载，所以一个类最多只能有一个析构函数。

析构函数自动调用，不能显式调用。当任何代码都无法再使用该实例时，该实例即成为销毁的候选对象。实例成为销毁候选对象后的任何时间都可能执行该实例的析构函数。销毁实例时，将按从最派生到最不派生的顺序调用该实例继承链中的析构函数。析构函数可能在任何线程上执行。有关何时以及如何执行析构函数的规则的进一步讨论，请参见 §3.9。

> **埃里克·利佩特** 显然，在析构函数中运行的代码运行在与程序中其他任何位置的代码可能非常不同的环境中。在析构函数中执行任何复杂、危险、有副作用或耗时的操作都是非常糟糕的主意。特别是，以下代码（出于教学目的，会产生向控制台写入的复杂副作用）不是您在实际析构函数中应执行的示例。

### 示例

```
using System;

class A
{
    ~A()
    {
        Console.WriteLine("A's destructor");
    }
}

class B : A
{
    ~B()
    {
        Console.WriteLine("B's destructor");
    }
}

class Test
{
    static void Main()
    {
        B b = new B();
        b = null;
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}
```


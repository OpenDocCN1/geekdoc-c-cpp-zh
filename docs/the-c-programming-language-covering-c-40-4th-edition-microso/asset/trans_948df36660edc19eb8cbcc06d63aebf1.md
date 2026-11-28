

以下运算符可用于枚举类型的值：==, !=, <, >, <=, >= (§7.10.5)，二元 + (§7.8.4)，二元 - (§7.8.5)，^, &, | (§7.11.2)，~ (§7.7.4)，以及 ++ 和 -- (§7.6.9 和 §7.7.5)。

> JON SKEET 这些运算符中有些仅对装饰有 [Flags] 的枚举才真正有意义，但语言在任何意义上都不强制执行此限制。

每种枚举类型都自动派生自类 System.Enum（而 System.Enum 又派生自 System.ValueType 和 object）。因此，可以在枚举类型的值上使用此类的继承方法和属性。

This page intentionally left blank

## 15. 委托

委托使得其他语言（如 C++、Pascal 和 Modula）通过函数指针解决的场景成为可能。然而，与 C++ 函数指针不同，委托是完全面向对象的。此外，与 C++ 成员函数指针不同，委托封装了对象实例和方法。

> BILL WAGNER 阅读语言规范中的这一小章节时，我感到一种奇妙的惊叹。委托自 1.0 版起就是 C# 的一部分。那时，大多数 C# 社区成员（包括我自己）都将委托视为围绕事件的一点额外仪式。十年后，我无法想象没有委托的 C# 语言。它们是我们大多数人在 LINQ 查询、函数组合、闭包等方面每天都在使用的东西。委托以及将代码视为数据的概念，是现代 .NET 生态系统中如此多部分的组成部分，以至于我无法想象在一种不允许我将函数（和操作）表达为数据的语言中进行编程。

委托声明定义了一个派生自类 System.Delegate 的类。委托实例封装了一个调用列表，即一个或多个方法的列表，每个方法都称为可调用实体。对于实例方法，可调用实体由一个实例和该实例上的方法组成。对于静态方法，可调用实体仅由一个方法组成。使用适当的参数集调用委托实例会导致委托的每个可调用实体都使用给定的参数集进行调用。

委托实例的一个有趣且有用的属性是，它不知道也不关心它所封装的方法所属的类；重要的是这些方法与委托的类型兼容（§15.1）。这使得委托非常适合“匿名”调用。

> ERIC LIPPERT 开发者第一次遇到委托时通常会感到相当困惑。我喜欢将委托类型视为类似于只有一个方法的接口；委托类型的实例是实现此方法的对象。

### 15.1 委托声明

委托声明是一种类型声明（§9.6），用于声明新的委托类型。

```
delegate-declaration:
attributes_opt delegate-modifiers_opt delegate return-type
identifier variant-type-parameter-list_opt
( formal-parameter-list_opt ) type-parameter-constraints-clauses_opt ;
```

```
delegate-modifiers:
delegate-modifier
delegate-modifier delegate-modifier
```

```
delegate-modifier:
new
public
protected
internal
private
```

在委托声明中，相同的修饰符出现多次是编译时错误。

new 修饰符仅允许用于在另一个类型内声明的委托，在这种情况下，它指定该委托隐藏了同名的继承成员，如 §10.3.4 中所述。

public、protected、internal 和 private 修饰符控制委托类型的可访问性。根据委托声明出现的上下文，其中一些修饰符可能不被允许（§3.5.1）。

委托的类型名是 identifier。

可选的 formal-parameter-list 指定委托的参数，而 return-type 指示委托的返回类型。

可选的 `variant-type-parameter-list`（§13.1.3）指定委托本身的类型参数。

委托类型的返回类型必须是 `void` 或输出安全的（§13.1.3.1）。

委托类型的所有形式参数类型都必须是输入安全的。此外，任何 out 或 ref 参数类型都必须是输出安全的。请注意，即使是 out 参数也必须是输入安全的，这是由于底层执行平台的限制。

> ERIC LIPPERT 这里提到的限制是，out 参数在幕后实际上被实现为 ref 参数：你可以读取和写入 out 参数。编译器强制执行的规则是，必须在读取 out 参数之前写入它，但这是 C# 语言的规则，而不是运行时的规则。如果 out 参数真的是“仅写”的，并且此限制由运行时强制执行，那么理论上它们可以变为协变。下次你设计新类型系统时，请牢记这一点。

C# 中的委托类型是名称等价的，而不是结构等价的。具体来说，两个具有相同参数列表和返回类型的不同委托类型被视为不同的委托类型。但是，两个不同但结构等价的委托类型的实例可能相等（§7.9.8）。

例如：

```
delegate int D1(int i, double d);

class A
{
    public static int M1(int a, double b) {...}
}

class B
{
    delegate int D2(int c, double d);
    public static int M1(int f, double g) {...}
    public static void M2(int k, double l) {...}
    public static int M3(int g) {...}
    public static void M4(int g) {...}
}
```

委托类型 D1 和 D2 都与方法 A.M1 和 B.M1 兼容，因为它们具有相同的返回类型和参数列表；然而，这些委托类型是两种不同的类型，因此不可互换。委托类型 D1 和 D2 与方法 B.M2、B.M3 和 B.M4 不兼容，因为它们具有不同的返回类型或参数列表。

> ERIC LIPPERT 在设计新类型系统时，你不知道它将来将如何使用。人们可以想象未来涉及不同类别委托的场景（例如“委托到带有可观察副作用的方法”或“委托到可并发调用的方法”）。那么禁止这些类别之间的赋值就有意义了。但在实践中，事实证明，委托上的结构类型非常有用；`Predicate<int>` 和 `Func<int, bool>` 之间实际上没有需要由运行时强制执行的语义差异。如果我们重来一次，委托类型将比今天更具结构兼容性。

与其他泛型类型声明一样，必须提供类型参数来创建构造的委托类型。构造的委托类型的参数类型和返回类型是通过将委托声明中的每个类型参数替换为构造的委托类型的相应类型参数来创建的。生成的返回类型和参数类型用于确定哪些方法与构造的委托类型兼容。例如：

```
delegate bool Predicate<T>(T value);
class X
{
    static bool F(int i) {...}
    static bool G(string s) {...}
}
```

委托类型 `Predicate<int>` 与方法 `X.F` 兼容，委托类型 `Predicate<string>` 与方法 `X.G` 兼容。

声明委托类型的唯一方式是通过 `delegate-declaration`。委托类型是派生自 `System.Delegate` 的类类型。委托类型是隐式密封的，因此不允许从委托类型派生任何类型。同样，也不允许从 `System.Delegate` 派生非委托类类型。请注意，`System.Delegate` 本身不是委托类型；它是所有委托类型都派生自的类类型。

C# 为委托实例化和调用提供了特殊语法。除了实例化之外，可应用于类或类实例的任何操作也都可以分别应用于委托类或实例。特别是，可以通过通常的成员访问语法访问 `System.Delegate` 类型的成员。


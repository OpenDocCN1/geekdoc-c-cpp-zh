

任何约束在依赖类型参数之间必须保持一致。如果类型参数 S 依赖于类型参数 T，则

- T 不得具有值类型约束。否则，T 实际上被密封，因此 S 将被迫与 T 为同一类型，从而消除了对两个类型参数的需求。
- 如果 S 具有值类型约束，则 T 不得具有类类型约束。
- 如果 S 具有类类型约束 A 且 T 具有类类型约束 B，则必须存在从 A 到 B 的标识转换或隐式引用转换，或从 B 到 A 的隐式引用转换。
- 如果 S 还依赖于类型参数 U 且 U 具有类类型约束 A 而 T 具有类类型约束 B，则必须存在从 A 到 B 的标识转换或隐式引用转换，或从 B 到 A 的隐式引用转换。

S 具有值类型约束且 T 具有引用类型约束是有效的。实际上，这将 T 限制为类型 System.Object、System.ValueType、System.Enum 和任何接口类型。

如果类型参数的 where 子句包含构造函数约束（形式为 new()），则可以使用 new 运算符创建该类型的实例（§7.6.10.1）。用于具有构造函数约束的类型参数的任何类型参数必须具有公共无参数构造函数（任何值类型都隐式存在此构造函数）或是具有值类型约束或构造函数约束的类型参数（有关详细信息，请参见 §10.1.5）。

以下是约束的示例：

```
interface IPrintable
{
    void Print();
}

interface IComparable<T>
{
    int CompareTo(T value);
}

interface IKeyProvider<T>
{
    T GetKey();
}

class Printer<T> where T: IPrintable {...}
class SortedList<T> where T: IComparable<T> {...}
```

```
class Dictionary<K,V>
    where K: IComparable<K>
    where V: IPrintable, IKeyProvider<K>, new()
{
    ...
}
```

以下示例有误，因为它会导致类型参数依赖图中出现循环：

```
class Circular<S,T>
    where S: T
    where T: S     // Error: circularity in dependency graph
{
    ...
}
```

以下示例说明了其他无效情况：

```
class Sealed<S,T>
    where S: T
    where T: struct   // Error: T is sealed
{
    ...
}
```

```
class A { ... }
class B { ... }
```

```
class Incompat<S,T>
    where S: A, T
    where T: B     // Error: incompatible class-type constraints
{
    ...
}
```

```
class StructWithClass<S,T,U>
    where S: struct, T
    where T: U
    where U: A     // Error: A incompatible with struct
{
    ...
}
```

类型参数 T 的有效基类定义如下：

- 如果 T 没有主要约束或类型参数约束，则其有效基类是 object。
- 如果 T 具有值类型约束，则其有效基类是 System.ValueType。
- 如果 T 具有类类型约束 C 但没有类型参数约束，则其有效基类是 C。

## 10. 类

- 如果 T 没有 *类类型* 约束但具有一个或多个 *类型参数* 约束，则其有效基类是其 *类型参数* 约束的有效基类集合中最具体的类型（§6.4.2）。一致性规则确保存在这样的最具体类型。
- 如果 T 同时具有 *类类型* 约束和一个或多个 *类型参数* 约束，则其有效基类是由 T 的 *类类型* 约束及其 *类型参数* 约束的有效基类组成的集合中最具体的类型（§6.4.2）。一致性规则确保存在这样的最具体类型。
- 如果 T 具有引用类型约束但没有 *类类型* 约束，则其有效基类是 `object`。

为应用这些规则，如果 T 具有约束 V 且 V 是 *值类型*，则改用 V 作为 *类类型* 时的最具体基类型。这在显式给定的约束中永远不会发生，但可能发生在泛型方法的约束被重写方法声明或接口方法的显式实现隐式继承时。

这些规则确保有效基类始终是 *类类型*。

**ERIC LIPPERT  例如，假设你有**
`class B<T> { public virtual void M<U>() where U : T {} }`
`class D : B<DateTime> { public override void M<V>() }`

则 V 的有效基类是类类型 `System.ValueType`，而不是结构体类型 `DateTime`。同样，如果将 `DateTime` 替换为 `DateTime[]`，则有效基类将是类类型 `System.Array`，而不是数组类型 `DateTime[]`。

类型参数 T 的 *有效接口集* 定义如下：

- 如果 T 没有 *次要约束*，则其有效接口集为空。
- 如果 T 具有 *接口类型* 约束但没有 *类型参数* 约束，则其有效接口集是其 *接口类型* 约束的集合。
- 如果 T 没有 *接口类型* 约束但具有 *类型参数* 约束，则其有效接口集是其 *类型参数* 约束的有效接口集的并集。
- 如果 T 同时具有 *接口类型* 约束和 *类型参数* 约束，则其有效接口集是其 *接口类型* 约束集合与其 *类型参数* 约束的有效接口集的并集。

如果类型参数具有引用类型约束或其有效基类不是 object 或 System.ValueType，则它已知为引用类型。

受约束类型参数类型的值可用于访问约束所暗示的实例成员。在以下示例中

```
interface IPrintable
{
    void Print();
}

class Printer<T> where T: IPrintable
{
    void PrintOne(T x) {
        x.Print();
    }
}
```

可以直接在 x 上调用 IPrintable 的方法，因为 T 始终受约束实现 IPrintable。

### 10.1.6 类正文

类的类正文定义了该类的成员。

```
class-body:
    { class-member-declarations_opt }
```

### 10.2 分部类型

类型声明可以拆分为多个分部类型声明。类型声明通过遵循本节中的规则从其各部分构建，随后在程序其余的编译时和运行时处理期间被视为单个声明。

如果类声明、结构声明或接口声明包含 partial 修饰符，则它表示分部类型声明。请注意，partial 不是关键字，仅当它出现在类型声明中的关键字 class、struct 或 interface 之前，或方法声明中的类型 void 之前时，才充当修饰符。在其他上下文中，它可以用作普通标识符。

分部类型声明的每个部分都必须包含 partial 修饰符。它必须具有相同的名称，并与其他部分在相同的命名空间或类型声明中声明。partial 修饰符表示类型声明的其他部分可能存在于其他位置，但此类其他部分的存在不是强制性的；对于只有一个声明的类型包含 partial 修饰符是有效的。

分部类型的所有部分必须一起编译，以便各部分在编译时可以合并为单个类型声明。分部类型明确不允许扩展已编译的类型。

嵌套类型可以使用 partial 修饰符在多个部分中声明。通常，包含类型也使用 partial 声明，嵌套类型的每个部分在包含类型的不同部分中声明。

partial 修饰符不允许用于委托或枚举声明。

> BILL WAGNER 此功能显然是为了支持代码生成器而添加的，但它还有许多其他用途。我将嵌套类放在单独的编译单元中，并按照其他逻辑边界拆分类。但是，在一般情况下，不建议仅为了让多个开发人员在同一个类上工作而拆分类。

> BRAD ABRAMS 可视化软件设计工具采用的传统模型是提供一些开发人员用来表达其意图的用户界面；然后工具根据该意图生成源代码。这种方法是一种经过时间考验且广泛适用的模型。例如，数据设计时、ASP.NET 设计时和 WinForms 设计时都使用这种基本模型。但是，这种模型确实存在一些挑战——即，开发人员通常需要调整、修改或扩展工具生成的代码。直接编辑生成的代码是一种流行的解决方案，但其主要缺点是使可视化设计工具无法使用。从生成的代码派生子类是另一种方法，但通常会因类型问题而变得复杂。分部类型和方法允许类由设计工具部分生成并部分自定义，以更好地适应给定场景。

### 10.2.1 特性

分部类型的特性是通过以未指定顺序合并各部分的特性来确定的。如果将特性放置在多个部分上，则相当于在类型上多次指定该特性。例如，以下两个部分

```
[Attr1, Attr2("hello")]
partial class A {}

[Attr1, Attr2("goodbye")]
partial class A {}
```


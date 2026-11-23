

在这个示例中，理应认为 intVal 和 intVal2 是相等的，但事实并非如此。Option<T> 类中需要以下方法来处理相等性：

```csharp
public static bool operator ==(Option<T> a, Option<T> b) {
    return a.HasValue == b.HasValue &&
        EqualityComparer<T>.Default.Equals(a.Value, b.Value);
}
```

```csharp
public static bool operator !=(Option<T> a, Option<T> b) {
    return !(a == b);
}
```

```csharp
public override int GetHashCode() {
    int hashCode = value.GetHashCode();
    if (hasValue)
        hashCode ^= value.GetHashCode();
    return hashCode;
}
```

```csharp
public override bool Equals(object obj) {
    return base.Equals(obj);
}
```

这里真正相关的有两个方法，即 operator == 的实现和 GetHashCode。两者都考虑到可能没有实际值的情况，然后修改标准对象行为，以返回选项类型的正确结果。

此时，整个系统已可用（无意双关）。与 F# 中的 Option 类型的唯一主要区别是，由于 F# 具有更先进的类型推断和泛化机制，使用 None 值时无需包含显式类型。在 C# 中能够像这样编写代码（为清晰起见，作为单元测试编写）将非常棒：

```csharp
var intVal = Option.Some(42);
var intValNothing = Option.None;

Assert.IsFalse(intVal == intValNothing);

var list = new List<Option<int>>();
list.Add(Option.Some(5));
list.Add(Option.None);
```

再加上一些技巧，这实际上是可行的。首先，None 成员被引入到 Option 类中，而 Option<T> 中的 None 被更改为私有成员。这是 Option 类的最终结果：

```csharp
public sealed class Option {
    private Option() { }

    public static Option<T> Some<T>(T value) {
        return new Option<T>(value);
    }

    public static readonly Option None = new Option();
}
```

现在必须扩展 `Option<T>` 类，以便 `Option` 可以作为兼容类型使用。这并不难——每个 option 实例都必须转换为相应的 `Option<T>.None`。`Option<T>` 中的这个附加方法负责转换：

```csharp
public static implicit operator Option<T>(Option option) {
    return Option<T>.None;
}
```

为了更好地理解上下文，以下是类 `Option<T>` 的完整最终版本：

```csharp
public sealed class Option<T> {
    private readonly T value;
    public T Value { get { return value; } }

    private readonly bool hasValue;
    public bool HasValue { get { return hasValue; } }

    public bool IsSome { get { return hasValue; } }
    public bool IsNone { get { return !hasValue; } }

    public Option(T value) {
        this.value = value;
        this.hasValue = true;
    }

    private Option() { }

    private static readonly Option<T> None = new Option<T>();

    public static bool operator ==(Option<T> a, Option<T> b) {
        return a.HasValue == b.HasValue &&
            EqualityComparer<T>.Default.Equals(a.Value, b.Value);
    }

    public static bool operator !=(Option<T> a, Option<T> b) {
        return !(a == b);
    }

    public static implicit operator Option<T>(Option option) {
        return Option<T>.None;
    }

    public override int GetHashCode() {
        int hashCode = hasValue.GetHashCode();
        if (hasValue)
            hashCode ^= value.GetHashCode();
        return hashCode;
    }

    public override bool Equals(object obj) {
        return base.Equals(obj);
    }
}
```

C# 不支持元编程，尤其是不支持向语言添加关键字。尽管如此，本章的讨论展示了如何使用现有机制来为新数据类型启用语法。Option 类型是否足够有用，足以取代内置的可空类型，您需要自行决定。在本书的后续代码中，它将很有用，为熟悉函数式编程语言的人提供熟悉的感觉和语法。

FCSlib 包含用于通过扩展方法构造 Option<T> 值的其他辅助方法。以下是一段演示实例化和相等性检查的简单代码：

```csharp
// Instantiate some options:
var intOpt1 = new Option<int>(10);
var intOpt2 = 10.ToOption();
var stringOpt1 = Option.Some("text");
var stringOpt2 = "text".ToOption();
var noneOpt = Option.None;

// Check for equality:
Console.WriteLine(intOpt1 == intOpt2); // True
Console.WriteLine(stringOpt1 == stringOpt2); // True
Console.WriteLine(intOpt1 == noneOpt); // False
Console.WriteLine(stringOpt1 == noneOpt); // False
Console.WriteLine(stringOpt2 == noneOpt); // False
```

Option<T> 相对于 null 和可空类型的一个重要优势是，如果需要，null 可以是一个有效值。与其使用来自与有效值相同值空间的“特殊情况”值来表示无效情况，不如 option<T> 分别提供信息来区分“拥有值”和“没有值”的情况。C# 可空类型的工作方式类似，但仅适用于值类型。另一方面，Option<T> 在所有类型中都采用相同的方法。

FCSlib 允许您区分两种情况：null 既可以是有效值，也可以是特殊情况。

```csharp
// A null value can be a valid value:
string nullString = null;
var nullStringOpt1 = nullString.ToOption();
Console.WriteLine(nullStringOpt1 == noneOpt); // False

// Or it can be considered equal to None:
var nullStringOpt2 = nullString.ToNotNullOption();
Console.WriteLine(nullStringOpt2 == noneOpt); // True
```

为清晰起见，以下是两个扩展方法 ToOption 和 ToNotNullOption：

```csharp
public static Option<T> ToOption<T>(this T val) {
    return Option.Some(val);
}
```

```csharp
public static Option<T> ToNotNullOption<T>(this T val) where T : class {
    return val != null ? val.ToOption() : Option.None;
}
```

## 摘要

使用 Option<T> 类型而非 null 值是处理信息缺失至关重要的情况的一种不同策略。Option<T> 类型比 null 值更清晰，因为它们在值类型和引用类型上的使用没有区别。它们也更强大，因为它们采用“元数据”方法来存储关于值的附加信息，从而能够充分利用类型的值范围，包括 null 本身。

支持 Option<T> 的另一个重要论据是，可以将其视为单子（monad），从而能够对该类型进行操作链，而无需显式处理特殊情况。本主题在第 17 章中有深入讨论。

## 保持数据不变

## 本章内容？

- 为什么变化并不总是好事
- 简单的不可变数据类型
- 带修改的克隆
- 不可变容器数据结构
- 不可变数据类型的替代方案

数据是可变的，而且在现实生活中实际上一直在变化，这在主流命令式编程中通常被视为事实。但数据的可变性会带来许多问题，因此程序员正在质疑这一观点。在函数式编程世界中，数据传统上是不可变的，数据结构倾向于持久化。持久化一词容易被误解，因为它似乎指的是将数据存储在文件系统、数据库或类似存储单元中的持久性。它实际上是 ephemeral 的反义词，意味着短暂或易失性，不应理解为暗示任何数据存储机制。

## 变化是好事——并非如此！

持久化数据结构背后的理念很简单。为了特定目的——也许是执行线程、进程、函数、单个算法实现，换句话说，任何工作单元（按字面意思，而非 Martin Fowler 所指的含义）——了解该工作单元使用的数据不会改变是很有用的。这意味着从该工作单元的角度来看，数据不会改变。从不同角度看，它可能看起来已经改变了；这没关系。但工作单元应该能够从头到尾执行其任务，而无需担心其所处理的数据可能发生的变化。如果数据结构保证这种行为，则称为持久化。




本章介绍泛型，使你了解 C# 中使用的表示法，以及如何使用用泛型编写的类和其他元素。基于泛型创建自己的架构本身是一个复杂的话题，但在本书的其余部分并不十分相关，因此不作详细讨论。

## 泛型函数

任何方法都可以通过向方法签名添加一个或多个类型参数来变为泛型，如下所示：

```
static void OutputThing<T>(T thing) {
    Console.WriteLine("Thing: {0}", thing);
}
```

T 是此示例中的类型变量，它列在方法名称后面的尖括号中。一旦以这种方式声明，它就可以在参数列表中代替类型，也可以在方法体中使用。在示例中，thing 只是被传递给 Console.WriteLine 方法，该方法接受任何类型的参数并调用它们的 ToString 方法以将其格式化为输出。如前所述，该方法并不实际关心元素 thing 或其类型；它只是将值传递给其他方法来处理。

以下是使用显式类型参数调用此函数的示例：

```
OutputThing<string>("A string");
OutputThing<int>(42);
```

使用显式类型参数意味着类型会同时由 Visual Studio IntelliSense 和 C# 编译器检查。类似于以下的调用会在编译时引发错误消息：

```
OutputThing<double>("Hello world");
```

尽管示例非常简单，但它演示了泛型的目的之一：不使用 object 类型的参数，而是在这些调用中明确提及类型，从而实现严格检查。

同时，许多程序员认为实际显式指定类型太过麻烦。OutputThing 方法也可以这样调用：

```
OutputThing("A different string");
OutputThing(52);
```

这里使用类型推断来从文本值推导类型。这不是无类型调用；OutputThing 方法上仍然存在类型变量 T，在这两个调用中，它分别等于 string 和 int，如同前面的示例一样。但编译器会为程序员完成插入这些类型的工作。

当你需要决定是否在泛型方法调用中显式指定类型时，应该牢记，你的代码读者将不得不经历与编译器相同的类型推断步骤，才能完全理解方法是如何被调用的。涉及大量泛型类型参数以及泛型和非泛型方法重载的复杂场景，这可能会变得复杂，明确提及类型可能是更好的策略。许多程序员还将 C# 中的类型推断视为仅在必要时才使用的功能，而不是尽可能使用的通用工具。因此，请确保你的团队成员理解并接受你提及或省略类型的策略。

以下是一个稍微复杂（而且有用）的泛型方法示例：

```
static void Apply<T>(IEnumerable<T> sequence, Action<T> action) {
    foreach (T item in sequence) {
        action(item);
    }
}
```

同样，有一个名为 T 的类型参数，但这次它同时用于方法的两个参数。正在建立一种连接：第一个参数是“事物”序列，第二个参数是一个委托，它具有一个与序列中相同的“事物”类型的参数。泛型在此处证明非常强大，因为没有它们就无法表达相同的内容，同时仍保持方法的灵活性以适用于不同类型。

Apply 方法是另一个很好的例子，说明泛型元素并不真正关心类型本身。在此例中，Apply 提供了某个算法的有用抽象：遍历列表并对每个元素应用一个函数。但给定合适的参数后，方法本身实际上并不关心它正在处理的类型。好处在于方法的使用者，即编译器可以执行的严格类型检查。

以下是对 Apply 的调用：

```
var values = new List<int> { 10, 20, 35 };
Apply(values, v => Console.WriteLine("{0}: {0}", v));
```

花点时间看看此示例中发生的所有有趣的事情。values 是一个 int 值列表，正如 List 类的泛型参数所明确声明的那样。Apply 被调用，但泛型参数被省略了。编译器需要为 Apply 调用推断 T 的类型，它通过查看参数来做到这一点。它找到了 values 参数，类型为 List<int>，该类型实现了 IEnumerable<int>——因此从方法 Apply 的角度来看，类型 T 必须是 int。

接下来，编译器还对作为第二个参数传递的 lambda 表达式执行类型推断。参数 v 必须是 int，因为 Apply 的类型已被推断为 int。编译器检查 lambda 体中的代码是否与 v 为 int 兼容，在此例中确实如此。

由于泛型提供的类型，编译器可以立即发现许多潜在问题。如果你感兴趣，可以在 Visual Studio 中多玩玩，找到基于类型破坏代码的方法——编译器应该能全部捕获。

## 泛型类

也可以向类添加类型信息。在此情况下，类型参数的范围是整个类，但使用方式完全相同；即代替类型。以下是（不完整的）链表实现示例：

```
public class ListItem<T> {
    public ListItem(T value) {
        this.value = value;
    }

    private ListItem(T value, ListItem<T> next) : this(value) {
        this.next = next;
    }

    private readonly T value;
    public T Value {
        get {
            return value;
        }
    }

    private ListItem<T> next;

    public ListItem<T> Prepend(T value) {
        return new ListItem<T>(value, this);
    }
}
```

类 ListItem 有一个泛型类型参数 T。这是封装在 ListItem 容器中的类型，并在整个类中以多种方式使用，这些地方也可以明确提及类型。使用泛型类型使 ListItem 更加灵活，允许它封装任何其他类型的信息。

同时，泛型类型系统使编译时的类型检查更加强大。例如，Prepend 方法的编写方式是只接受类型 T 的值。从 ListItem 类的任何一个实例的角度来看，T 是固定的——换句话说，新值始终需要与当前实例的类型相同。查看使用该类的代码：

```
private static void ListTest() {
    var intItem = new ListItem<int>(10);

    // Prepending further int values is possible
    var secondItem = intItem.Prepend(20);

    // Prepending other types is caught by the compiler
    // var thirdItem = secondItem.Prepend("string");
}
```

语法很简单：使用 new 关键字使用类时，在类名中添加一个类型参数。存储在 intItem 变量中的实例现在被类型为包含 int 类型的值。结果，Prepend 方法预期接受 int 类型的参数——对于此实例，T 现在等于 int。被注释掉的那一行，尝试将字符串值传递给该方法，行不通，并被编译器捕获，因为类型不匹配。

泛型语法的最后一部分是多个类型参数。在任何可以使用类型参数的情况下，都可以拥有一个以上的类型参数。一个简单的示例是以下 Tuple 类，它将两个值组合在一个容器中（.NET 4.0 现在有自己的 Tuple 类，因此此示例仅用于说明）。

```
public class Tuple<T1, T2> {
    private Tuple(T1 val1, T2 val2) {
        this.val1 = val1;
        this.val2 = val2;
    }

    private readonly T1 val1;
    public T1 Val1 {
        get {
            return val1;
        }
    }

    private readonly T2 val2;
    public T2 Val2 {
        get {
            return val2;
        }
    }
}
```

关于拥有多个参数的能力，真的没有什么特别要说的；重要的是要意识到这是可能的。最后一点：类中的类型参数和方法中的类型参数可以同时使用，并且必须确保它们不会冲突。例如，具有两个参数 T1 和 T2 的类 Tuple 可以有一个带有其自身类型参数 T 的方法，但将方法参数命名为 T1 或 T2 显然不是个好主意。从技术上讲，可以通过在类和方法级别使用相同的名称来“覆盖”类型参数，但由于这很少是有意为之，如果你这样做，编译器会发出警告。

## 约束类型

无论在何处使用泛型类型参数，都可以通过 where 子句对其进行约束。以下是使用方法的示例：

```
static void OutputValue<T>(T value) where T : ListItem<string> {
    Console.WriteLine("String list value: {0}", value.Value);
}
```

在此示例中，约束的声明很简单：类型 T 必须与 ListItem<string> 兼容。诱人地说“T 需要派生自 ListItem<string>”，


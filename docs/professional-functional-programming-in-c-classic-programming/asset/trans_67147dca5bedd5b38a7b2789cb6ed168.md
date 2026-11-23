

```csharp
typeAccessors = new ConcurrentDictionary<string, Func<object, object>>();
accessors[type] = typeAccessors;
}
typeAccessors[valueName] = result;
return result;
}
```

```csharp
static MethodInfo getAccessorMethod;
static MethodInfo GetAccessorMethod {
    get {
        if (getAccessorMethod == null) {
            getAccessorMethod = typeof(CloningExtensions).GetMethod(
                "GetAccessor", BindingFlags.Static | BindingFlags.NonPublic);
        }
        return getAccessorMethod;
    }
}
```

```csharp
static Func<object, object> CreateAccessor(Type type, string valueName) {
    var info = type.GetField(valueName);
    var param = Expression.Parameter(typeof(object), "o");
    Expression<Func<object, object>> exp =
        Expression.Lambda<Func<object, object>>(
            Expression.Convert(
                Expression.Field(
                    Expression.Convert(param, type), info), typeof(object)),
            param);
    return exp.Compile();
}
```

这里的机制与之前描述的 GetCreator() 相同。访问器是一种以高效方式访问源对象中特定值的函数。总体而言，创建者是一段已编译的动态生成代码，用于从现有对象构造新对象。它使用构造函数来创建新对象。会检查构造函数的参数，并假设源对象具有与构造函数参数同名的公共字段，从而无需任何进一步的配置数据即可建立连接。

总体而言，这个克隆机制只是一个演示。不幸的是，事实是 C# 没有任何内置语言特性来便于克隆，这是一个主要缺点。手动执行克隆不是一种能产生可读代码的选项，因此自动化该过程是一个有用的想法。前面描述的自动机制带有一些附加条件，例如关注公共字段而不是属性，以及要求这些字段和构造函数参数具有相应名称的有些非传统的要求。

你可以编写实现各种不同选项的自动克隆代码，但这会使自动方法与手动克隆相比的性能开销更加糟糕。更好的想法是将此实现用作模板，根据你的精确需求和/或你自己使用的持久数据类型规范创建自己的实现。

## 实现不可变容器数据结构

本章的其余部分提供了几个示例，并附有说明，用于实现本质上是持久的容器数据结构。这些实现的算法取自 Chris Okasaki 的书《纯函数式数据结构》（Cambridge University Press）。该书包含在 ML 和 Haskell 等函数式语言中实现的这些算法，在翻译到 C# 时不得不做出不少妥协。

### 链表

每个程序员都写过单链表，作为通常交给刚入门者的编程任务，这可能相当令人生畏。部分原因是这些列表通常以可变方式实现，这比持久实现需要付出更多努力。

持久列表类型的算法并不难理解。它基于这样一个理念：如果一个工作单元以列表的“旧”状态引用启动，那么对列表的任何感知更改都不应导致该活动单元的视角发生变化。图 16-1 显示了向列表添加元素过程的三个步骤：

- 1. 应用程序在变量 list 中持有对列表的引用，即其 Head 元素。
- 2. 启动一个独立的工作单元，并根据当前状态获取对列表的引用，该引用保存在其自己的变量 list 中。
- 3. 在外部作用域中，向列表添加了两个新元素。外部作用域的列表引用现在指向一个新的 Head 元素，但从独立工作单元的角度来看，列表没有变化。

![](img/19ce05d83a9118fa54c72204e3284ad6_196_0.png)

持久列表类型的一个非常简单的版本如下：

```csharp
public class MyListStep1<T> {
    public readonly T Head;
    public readonly MyListStep1<T> Tail;
    public readonly bool IsEmpty;

    public static readonly MyListStep1<T> Empty = new MyListStep1<T>();

    private MyListStep1() {
        IsEmpty = true;
    }

    public MyListStep1(T head, MyListStep1<T> tail) {
        this.Head = head;
        if (tail.IsEmpty)
            this.Tail = MyListStep1<T>.Empty;
        else
            this.Tail = tail;
    }

    public MyListStep1(T head) : this(head, MyListStep1<T>.Empty) { }
}
```

![](img/19ce05d83a9118fa54c72204e3284ad6_197_0.png)

列表类是泛型的，因此可以用于存储你想要的任何类型的对象。为了说明此第一个迭代中的 API，这里有一行代码，它将实例化一个包含两个整数项的列表：

```csharp
var list = new MyListStep1<int>(10, new MyListStep1<int>(20,
MyListStep1<int>.Empty));
```

如你所见，列表类本身实际上是存储单个项的类型。它为此目的使用一个名为 Head 的字段，这是函数式编程中的常见命名。列表的其余部分，从每个元素的角度来看，称为 Tail。最终，列表通过将空列表项作为其 Tail 来终止。就是这样！

你可以实现许多扩展来使列表类型更易于使用。第一个是一个通常称为 Cons 的辅助函数（源自 Lisp 语言和术语 "construct"）。Cons 接受列表中存储的数据类型的一个元素，以及同一类型的列表，并将新元素预置到列表中。如下：

```csharp
public static MyListStep2<T> Cons<T>(T element, MyListStep2<T> list) {
    if (list.IsEmpty)
        return new MyListStep2<T>(element);
    else
        return new MyListStep2<T>(element, list);
}
```

你可以添加一个实例方法，以便更轻松地调用 Cons：

```csharp
public MyListStep2<T> Cons(T element) {
    return MyListStep2<T>.Cons(element, this);
}
```

有了这个辅助函数，创建包含两个项的列表的行现在如下所示：

```csharp
var list = new MyListStep2<int>(10).Cons(20);
```

通过支持现有 .NET 集合类型的转换，并将固定值列表传递给构造函数，可以使这变得更加容易。（你可能会好奇为什么第一个构造函数同时具有固定参数和 params 数组——这是因为仅 params 数组会欣然接受空参数列表，而包含一个固定参数则要求总体上有一个或多个参数。）

```csharp
public MyListStep3(T firstValue, params T[] values) {
    Head = firstValue;
    if (values.Length > 0) {
        MyListStep3<T> newtail = MyListStep3<T>.Empty;
        for (int i = values.Length - 1; i > 0; i--)
            newtail = newtail.Cons(values[i]);
        Tail = newtail;
    }
    else
        Tail = MyListStep3<T>.Empty;
}

public MyListStep3(System.Collections.Generic.IEnumerable<T> source) {
    T[] sa = source.ToArray();
    int sal = sa.Length;
    if (sal > 0) {
        Head = sa[0];
        Tail = MyListStep3<T>.Empty;
        for (int i = sal - 1; i > 0; i--)
            Tail = Tail.Cons(sa[i]);
    }
    else
        IsEmpty = true;
}
```

借助这两个额外的构造函数，你现在可以这样创建新列表：

```csharp
var list = new MyListStep3<int>(10, 20, 30, 40);

var normalDotNetList = new List<int> { 10, 20, 30, 40 };
var listFromList = new MyListStep3<int>(normalDotNetList);
```

你可以看出，使用持久数据类型并非非黑即白的决定。使用 .NET Framework 提供的集合接口等标准基础设施，可以轻松地在两种空间之间来回切换。为了便于将信息从你自己的列表类型传输出去，实现 IEnumerable<T> 接口也是合理的：

```csharp
public class MyListStep4<T> : System.Collections.Generic.IEnumerable<T> {
  ...
  public System.Collections.Generic.IEnumerator<T> GetEnumerator() {
    for (var element = this; element != MyListStep4<T>.Empty; element =
    element.Tail)
      yield return element.Head;
  }
  System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() {
    return this.GetEnumerator();
  }
  ...
}
```

这很简单，这使你可以遍历你自己的列表类型，或者将其传递给 .NET 标准列表类型的构造函数：

```csharp
var list = new MyListStep4<int>(10, 20, 30, 40);
foreach (int i in list)
  Console.WriteLine(i);
Console.WriteLine(list);
var normalDotNetList = new List<int>(list);
```

第二行 Console.WriteLine 还利用一个 ToString() 重载来输出整个列表，用于调试目的：

```csharp
public override string ToString() {
  var result = "";
  if (!IsEmpty) {
    result +=
      Functional.Foldl(
        (r, x) => r + " * " + x,
        Functional.Map(x => x.ToString(), this));
    result += "]";
  }
  return result;
}
```

作为列表上更复杂算法的示例，这里是 Append 和 Remove 操作。首先看 Append，在使用递归的实现中：

```csharp
public static List<T> AppendWithRecursion(List<T> one, List<T> other) {
  if (one.IsEmpty)
    return other;
  return Cons(one.Head, AppendWithRecursion(one.Tail, other));
}
```


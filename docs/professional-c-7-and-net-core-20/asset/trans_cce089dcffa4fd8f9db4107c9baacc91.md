

## 代码膨胀

你可能会好奇，在使用不同具体类型实例化泛型时，会生成多少代码。因为泛型类定义会进入程序集，用具体类型实例化泛型类不会在 IL 代码中重复这些类。但是，当泛型类由 JIT 编译器编译为本机代码时，每个特定值类型都会创建一个新类。引用类型共享同一本机类的所有实现代码。这是因为使用引用类型时，只使用一个 4 字节内存地址（在 32 位操作系统中）作为对引用类型的引用。值类型包含在泛型实例化类的内存中，因此每个值类型可能有不同的内存要求，每个值类型都会实例化一个新类。

## 命名准则

如果程序中使用了泛型，当泛型类型能够与非泛型类型区分开时会很有帮助。以下是泛型类型的命名准则：

- 泛型类型名称以字母 T 开头。

- 如果泛型类型可以被任何类替换（因为没有特殊要求），并且只使用一个泛型类型，字符 T 作为泛型类型名称很合适：

```
public class List<T> {
    public class LinkedList<T> { }
}
```

- 如果泛型类型有特殊要求（例如，必须实现某个接口或派生自某个基类），或者使用了两个或更多泛型类型，请为类型名称使用描述性名称：

```
public delegate void EventHandler<TEventArgs>(object sender,
    TEventArgs e);
public delegate TOutput Converter<TInput, TOutput>(TInput from);
public class SortedList<Key, TValue> { }
```

## 创建泛型类

本节示例首先从一个普通的非泛型简化链表类开始，该类可以包含任何类型的对象，然后将此类转换为泛型类。

对于链表，一个元素引用下一个元素。因此，必须创建一个类来封装链表中的对象并引用下一个对象。类 LinkedListNode 包含一个名为 Value 的属性，该属性由构造函数初始化。除此之外，LinkedListNode 类还包含对列表中下一个和前一个元素的引用，这些引用可以通过属性访问（代码文件 LinkedListObjects/LinkedListNode.cs）：

```
public class LinkedListNode
{
    public LinkedListNode(object value) => Value = value;

    public object Value { get; }
    public LinkedListNode Next { get; internal set; }
    public LinkedListNode Prev { get; internal set; }
}
```

LinkedList 类包含类型为 LinkedListNode 的 First 和 Last 属性，用于标记列表的开头和结尾。方法 AddLast 将新元素添加到列表末尾。首先，创建一个类型为 LinkedListNode 的对象。如果列表为空，则将 First 和 Last 属性设置为新元素；否则，将新元素作为最后一个元素添加到列表中。通过实现 GetEnumerator 方法，可以使用 foreach 语句遍历列表。

GetEnumerator 方法使用 yield 语句来创建枚举器类型：

```
public class LinkedList: IEnumerable
{
    public LinkedListNode First { get; private set; }
    public LinkedListNode Last { get; private set; }
    public LinkedListNode AddLast(object node)
    {
        var newNode = new LinkedListNode(node);
        if (First == null)
        {
            First = newNode;
            Last = First;
        }
        else
        {
            LinkedListNode previous = Last;
            Last.Next = newNode;
            Last = newNode;
            Last.Prev = previous;
        }
        return newNode;
    }

    public IEnumerator GetEnumerator()
    {
        LinkedListNode current = First;
        while (current != null)
        {
            yield return current.Value;
            current = current.Next;
        }
    }
}
```

> 注意 yield 语句为枚举器创建状态机。此语句在第 7 章“数组”中解释。

现在可以将 LinkedList 类与任何类型一起使用。以下代码段实例化一个新的 LinkedList 对象，并添加两个整数类型和一个字符串类型。由于整数类型转换为对象，如前一章所述会发生装箱。使用 foreach 语句时会发生拆箱。在 foreach 语句中，列表中的元素被强制转换为整数，因此列表中的第三个元素会发生运行时异常，因为强制转换为 int 失败（代码文件 LinkedListObjects/Program.cs）：

```
Program.cs:
var list1 = new LinkedList();
list1.AddLast(2);
list1.AddLast(4);
list1.AddLast(6);
list1.AddLast(8);
foreach (int i in list1)
{
    Console.WriteLine(i);
}
```

现在来制作链表的泛型版本。泛型类的定义与普通类类似，带有泛型类型声明。然后可以在类中将泛型类型用作字段成员或方法的参数类型。类 LinkedListNode 使用泛型类型 T 声明。属性 Value 现在是类型 T 而不是 object；构造函数也已更改为接受类型 T 的对象。泛型类型也可以返回和设置，因此属性 Next 和 Prev 现在是类型 LinkedListNode<T>（代码文件 LinkedListSample/LinkedListNode.cs）：

```
public class LinkedListNode<T>
{
    public LinkedListNode(T value) => Value = value;
    public T Value { get; }
    public LinkedListNode<T> Next { get; internal set; }
    public LinkedListNode<T> Prev { get; internal set; }
}
```

在以下代码中，类 LinkedList 也更改为泛型类。LinkedList<T> 包含 LinkedListNode<T> 元素。LinkedList 中的类型 T 定义了属性 First 和 Last 的类型 T。方法 AddLast 现在接受类型 T 的参数并实例化 LinkedListNode<T> 对象。

除了接口 IEnumerable 之外，还有一个泛型版本可用：IEnumerable<T>。IEnumerable<T> 派生自 IEnumerable 并添加了 GetEnumerator 方法，该方法返回 IEnumerator<T>。LinkedList<T> 实现泛型接口 IEnumerable<T>（代码文件 LinkedListSample/LinkedList.cs）：

```
public class LinkedList<T> : IEnumerable<T>
{
    public LinkedListNode<T> First { get; private set; }
    public LinkedListNode<T> Last { get; private set; }
    public LinkedListNode<T> AddLast(T node)
    {
        var newNode = new LinkedListNode<T>(node);
        if (First == null)
        {
            First = newNode;
            Last = First;
        }
        else
        {
            LinkedListNode<T> previous = Last;
            Last.Next = newNode;
            Last = newNode;
            Last.Prev = previous;
        }
        return newNode;
    }

    public IEnumerator<T> GetEnumerator()
    {
        LinkedListNode<T> current = First;
        while (current != null)
        {
            yield return current.Value;
            current = current.Next;
        }
    }

    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}
```

> 注意 枚举器以及接口 IEnumerable 和 IEnumerator 在第 7 章中讨论。

使用泛型 LinkedList<T>，可以使用 int 类型实例化它，且不会发生装箱。另外，如果使用方法 AddLast 未传递 int，则会得到编译器错误。使用泛型 IEnumerable<T>，foreach 语句也是类型安全的，如果 foreach 语句中的变量不是 int，则会得到编译器错误（代码文件 LinkedListSample/Program.cs）：

```
var list2 = new LinkedList<int>();
list2.AddLast(1);
list2.AddLast(3);
list2.AddLast(5);
foreach (int i in list2)
{
    Console.WriteLine(i);
}
```

同样，可以将泛型 LinkedList<T> 与 string 类型一起使用，并将字符串传递给 AddLast 方法：

```
var list1 = new LinkedList<string>();
list1.AddLast("two");
list1.AddLast("four");
list1.AddLast("foo");
foreach (string s in list1)
{
    Console.WriteLine(s);
}
```

> 注意 每个处理 object 类型的类都是泛型实现的可能候选者。另外，如果类使用层次结构，泛型在使强制转换不必要方面非常有帮助。

## 泛型特性

创建泛型类时，可能需要一些额外的 C# 关键字。例如，无法将 null 分配给泛型类型。在这种情况下，可以使用关键字 default，如下一节所示。如果泛型类型不需要 object 类的功能，但需要在泛型类中调用某些特定方法，可以定义约束。

本节讨论以下主题：

- 默认值
- 约束
- 继承
- 静态成员

本示例从一个泛型文档管理器开始，用于从队列读取和写入文档。首先创建一个名为 DocumentManager 的新控制台项目，并添加类 DocumentManager<T>。方法 AddDocument 将文档添加到队列。只读属性 IsDocumentAvailable 在队列不为空时返回 true（代码文件 DocumentManager/DocumentManager.cs）：

```
using System;
using System.Collections.Generic;
namespace Wrox.ProCSharp.Generics
{
public class DocumentManager<T>
{
private readonly Queue<T> _documentQueue = new Queue<T>();
private readonly object _lockQueue = new Object();
public void AddDocument(T doc)
{
lock (_lockQueue)
{
_documentQueue.Enqueue(doc);
}
```


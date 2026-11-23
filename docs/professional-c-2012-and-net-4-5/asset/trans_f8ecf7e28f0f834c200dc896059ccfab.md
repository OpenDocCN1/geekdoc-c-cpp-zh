

```csharp
public class LinkedListNode
{
    public LinkedListNode(object value)
    {
        this.Value = value;
    }

    public object Value { get; private set; }

    public LinkedListNode Next { get; internal set; }
    public LinkedListNode Prev { get; internal set; }
}
```

LinkedList 类包含类型为 LinkedListNode 的 First 和 Last 属性，用于标记列表的开头和结尾。AddLast() 方法将新元素添加到列表末尾。首先，创建一个类型为 LinkedListNode 的对象。如果列表为空，则将 First 和 Last 属性设置为新元素；否则，将新元素作为最后一个元素添加到列表中。通过实现 GetEnumerator() 方法，可以使用 foreach 语句遍历列表。GetEnumerator() 方法使用 yield 语句来创建枚举器类型：

```csharp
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

> 注意 yield 语句为枚举器创建一个状态机。该语句在第 6 章“数组和元组”中进行说明。

现在可以将 LinkedList 类与任何类型一起使用。以下代码段实例化一个新的 LinkedList 对象，并添加两个整数类型和一个字符串类型。由于整数类型被转换为对象，如前面所述，会发生装箱操作。使用 foreach 语句时，会发生拆箱操作。在 foreach 语句中，列表中的元素被强制转换为整数，因此列表中的第三个元素会发生运行时异常，因为转换为 int 失败（代码文件 LinkedListObjects/Program.cs）：

```csharp
var list1 = new LinkedList();
list1.AddLast(2);
list1.AddLast(4);
list1.AddLast("6");
foreach (int i in list1)
{
    Console.WriteLine(i);
}
```

现在来创建链表的泛型版本。泛型类的定义方式与普通类类似，使用泛型类型声明。然后可以在类中将泛型类型用作字段成员或方法的参数类型。类 LinkedListNode 使用泛型类型 T 进行声明。属性 Value 现在的类型是 T 而不是 object；构造函数也已更改为接受类型 T 的对象。泛型类型也可以返回和设置，因此属性 Next 和 Prev 现在的类型是 LinkedListNode<T>（代码文件 LinkedListSample/LinkedListNode.cs）：

```csharp
public class LinkedListNode<T>
{
    public LinkedListNode(T value)
    {
        this.Value = value;
    }

    public T Value { get; private set; }

    public LinkedListNode<T> Next { get; internal set; }
    public LinkedListNode<T> Prev { get; internal set; }
}
```

在以下代码中，类 LinkedList 也更改为泛型类。LinkedList<T> 包含 LinkedListNode<T> 元素。LinkedList 中的类型 T 定义了属性 First 和 Last 的类型 T。方法 AddLast() 现在接受类型 T 的参数，并实例化一个 LinkedListNode<T> 对象。

除了接口 IEnumerable 之外，还有一个泛型版本可用：IEnumerable<T>。IEnumerable<T> 派生自接口 IEnumerable，并添加了返回 IEnumerator<T> 的 GetEnumerator() 方法。LinkedList<T> 实现泛型接口 IEnumerable<T>（代码文件 LinkedListSample/LinkedList.cs）：

> **注意** 枚举和接口 IEnumerable 及 IEnumerator 在第 6 章“数组和元组”中进行讨论。

```csharp
public class LinkedList<T>: IEnumerable<T>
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

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

使用泛型 LinkedList<T>，可以使用 int 类型对其实例化，且不会发生装箱。此外，如果使用 AddLast() 方法未传递 int 类型，则会出现编译器错误。使用泛型 IEnumerable<T>，foreach 语句也是类型安全的，如果 foreach 语句中的变量不是 int 类型，也会出现编译器错误（代码文件 LinkedListSample/Program.cs）：

```csharp
var list2 = new LinkedList<int>();
list2.AddLast(1);
list2.AddLast(3);
list2.AddLast(5);

foreach (int i in list2)
{
    Console.WriteLine(i);
}
```

同样，可以将泛型 LinkedList<T> 与 string 类型一起使用，并将字符串传递给 AddLast() 方法：

```csharp
var list3 = new LinkedList<string>();
list3.AddLast("2");
list3.AddLast("four");
list3.AddLast("foo");

foreach (string s in list3)
{
    Console.WriteLine(s);
}
```

> 注意 每个涉及 object 类型的类都是泛型实现的潜在候选者。此外，如果类使用层次结构，泛型在避免不必要的强制转换方面非常有帮助。

## 泛型特性

创建泛型类时，可能需要一些额外的 C# 关键字。例如，无法将 null 分配给泛型类型。在这种情况下，可以使用关键字 default，如下一节所示。如果泛型类不需要 Object 类的功能，但需要在泛型类中调用某些特定方法，则可以定义约束。

本节讨论以下主题：

- 默认值
- 约束
- 继承
- 静态成员

本示例从一个泛型文档管理器开始，用于从队列读取和写入文档。首先创建一个名为 DocumentManager 的新控制台项目，并添加类 DocumentManager<T>。方法 AddDocument() 将文档添加到队列中。只读属性 IsDocumentAvailable 在队列不为空时返回 true（代码文件 DocumentManager/DocumentManager.cs）：

```csharp
using System;
using System.Collections.Generic;

namespace Wrox.ProCSharp.Generics
{
    public class DocumentManager<T>
    {
        private readonly Queue<T> documentQueue = new Queue<T>();

        public void AddDocument(T doc)
        {
            lock (this)
            {
                documentQueue.Enqueue(doc);
            }
        }

        public bool IsDocumentAvailable
        {
            get { return documentQueue.Count > 0; }
        }
    }
}
```

线程和 lock 语句在第 21 章“线程、任务和同步”中进行讨论。

### 默认值

现在向 DocumentManager<T> 类添加一个 GetDocument() 方法。在此方法中，应将类型 T 赋值为 null。但是，无法将 null 分配给泛型类型。这是因为泛型类型也可以实例化为值类型，而 null 仅允许用于引用类型。

为解决此问题，可以使用 default 关键字。使用 default 关键字时，null 会分配给引用类型，0 会分配给值类型：

```csharp
public T GetDocument()
{
    T doc = default(T);
    lock (this)
    {
        doc = documentQueue.Dequeue();
    }
    return doc;
}
```

> 注意 default 关键字具有多种含义，具体取决于上下文或使用位置。switch 语句使用 default 来定义默认情况，而在泛型中，default 用于将泛型类型初始化为 null 或 0，具体取决于它是引用类型还是值类型。

### 约束

如果泛型类需要调用泛型类型的某些方法，则必须添加约束。使用 DocumentManager<T> 时，应在 DisplayAllDocuments() 方法中显示所有文档标题。文档类实现了带有属性 Title 和 Content 的接口 IDocument（代码文件 DocumentManager/Document.cs）：

```csharp
public interface IDocument
{
    string Title { get; set; }
    string Content { get; set; }
}
```

```csharp
public class Document: IDocument
{
    public Document()
    {
    }

    public Document(string title, string content)
    {
        this.Title = title;
        this.Content = content;
    }

    public string Title { get; set; }
    public string Content { get; set; }
}
```

使用 DocumentManager<T> 类显示文档时，可以将类型 T 强制转换为接口 IDocument 以显示标题（代码文件 DocumentManager/DocumentManager.cs）：

```csharp
public void DisplayAllDocuments()
{
    foreach (T doc in documentQueue)
    {
```


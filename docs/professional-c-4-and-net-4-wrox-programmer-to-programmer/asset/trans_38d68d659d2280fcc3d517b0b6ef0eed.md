

## 泛型

### 本章内容

- 泛型概述
- 创建泛型类
- 泛型类的特性
- 泛型接口
- 泛型结构体
- 泛型方法

自 .NET 2.0 发布以来，.NET 便支持泛型。泛型不仅是 C# 编程语言的一部分，还与程序集中的 IL（中间语言）代码深度集成。使用泛型，你可以创建与所包含类型无关的类和方法。无需为不同类型编写大量功能相同的方法或类，只需创建一个方法或类即可。

减少代码的另一种选择是使用 object 类。然而，object 类不是类型安全的。泛型类使用泛型类型，这些类型会根据需要替换为特定类型。这样可以实现类型安全；如果特定类型不受泛型类支持，编译器会报错。

泛型不仅限于类；在本章中，你还将看到泛型接口和方法。关于泛型委托的内容可在第 8 章“委托、Lambda 表达式和事件”中找到。

### 泛型概述

泛型并非全新的结构；其他语言中也存在类似概念。例如，C++ 模板与泛型有一些相似之处。然而，C++ 模板与 .NET 泛型之间存在很大差异。使用 C++ 模板时，实例化特定类型的模板需要模板的源代码。与 C++ 模板不同，泛型不仅是 C# 语言的结构，还由 CLR 定义。这使得即使泛型类是用 C# 定义的，也可以在 Visual Basic 中使用特定类型实例化泛型。

以下部分将探讨泛型的优缺点，特别是关于：

- 性能
- 类型安全
- 二进制代码复用
- 代码膨胀
- 命名准则

### 性能

泛型的一大优势是性能。在第 10 章“集合”中，你将看到来自 System.Collections 和 System.Collections.Generic 命名空间的非泛型和泛型集合类。将值类型与非泛型集合类一起使用时，当值类型转换为引用类型或反之时，会发生装箱和拆箱。

> 装箱和拆箱在第 7 章“运算符和转换”中讨论。这里仅对这些术语做简要回顾。

值类型存储在栈上。引用类型存储在堆上。C# 类是引用类型；结构体是值类型。.NET 使得将值类型转换为引用类型变得很容易，因此你可以在需要 object（引用类型）的地方使用值类型。例如，可以将 int 赋值给 object。从值类型到引用类型的转换称为装箱。如果方法要求 object 作为参数，而传递的是值类型，则会自动发生装箱。另一方面，装箱的值类型可以通过拆箱转换回值类型。使用拆箱时，需要强制转换运算符。

以下示例展示了 System.Collections 命名空间中的 ArrayList 类。ArrayList 存储对象；Add() 方法定义为要求 object 作为参数，因此整数类型会被装箱。当从 ArrayList 读取值时，将对象转换为整数类型时会发生拆箱。这在使用强制转换运算符将 ArrayList 集合的第一个元素赋值给变量 i1 时可能很明显，但也发生在 foreach 语句中，其中类型为 int 的变量 i2 被访问。

```csharp
var list = new ArrayList();
list.Add(44); // boxing – convert a value type to a reference type

int i1 = (int)list[0]; // unboxing – convert a reference type to
// a value type

foreach (int i2 in list)
{
    Console.WriteLine(i2); // unboxing
}
```

装箱和拆箱使用简单，但性能影响很大，尤其是在遍历许多项目时。

与使用对象不同，System.Collections.Generic 命名空间中的 List<T> 类允许你在使用时定义类型。在本示例中，List<T> 类的泛型类型定义为 int，因此 int 类型在由 JIT 编译器动态生成的类中使用。装箱和拆箱不再发生：

```csharp
var list = new List<int>();
list.Add(44); // no boxing – value types are stored in the List<int>

int i1 = list[0]; // no unboxing, no cast needed

foreach (int i2 in list)
{
    Console.WriteLine(i2);
}
```

### 类型安全

泛型的另一个特性是类型安全。与 ArrayList 类一样，如果使用对象，则任何类型都可以添加到此集合中。此示例展示将整数、字符串和 MyClass 类型的对象添加到类型为 ArrayList 的集合中：

```csharp
var list = new ArrayList();
list.Add(44);
list.Add("myString");
list.Add(new MyClass());
```

现在，如果使用以下 foreach 语句遍历此集合，该语句使用整数元素进行遍历，编译器接受此代码。但是，因为集合中不是所有元素都可以转换为 int，因此会发生运行时异常：

```csharp
foreach (int i in list)
{
    Console.WriteLine(i);
}
```

错误应尽可能早地被检测到。使用泛型 List<T> 时，泛型类型 T 定义允许哪些类型。使用 List<int> 定义时，只能向集合中添加整数类型。编译器不会编译此代码，因为 Add() 方法具有无效参数：

```csharp
var list = new List<int>();
list.Add(44);
list.Add("myString"); // compile time error
list.Add(new MyClass()); // compile time error
```

### 二进制代码复用

泛型允许更好的二进制代码复用。泛型类可以定义一次，并可用许多不同的类型实例化。与 C++ 类不同，不需要访问源代码。

例如，此处将 System.Collections.Generic 命名空间中的 List<T> 类分别与 int、string 和 MyClass 类型实例化：

```csharp
var list = new List<int>();
list.Add(44);

var stringList = new List<string>();
stringList.Add("myString");

var myClassList = new List<MyClass>();
myClassList.Add(new MyClass());
```

泛型类型可以用一种语言定义，并从任何其他 .NET 语言中使用。

### 代码膨胀

使用泛型并在使用不同特定类型实例化时，会创建多少代码？

因为泛型类定义会进入程序集，所以使用特定类型实例化泛型类不会在 IL 代码中重复这些类。但是，当泛型类由 JIT 编译器编译为本机代码时，会为每个特定值类型创建一个新类。引用类型共享相同本机类的所有相同实现。这是因为使用引用类型时，在泛型实例化类中只需要一个 4 字节内存地址（在 32 位系统中）来引用引用类型。

值类型包含在泛型实例化类的内存中，并且由于每个值类型可能有不同的内存要求，因此会为每个值类型实例化一个新类。

### 命名准则

如果程序中使用泛型，当泛型类型可以与非泛型类型区分开来时会很有帮助。以下是泛型类型的命名准则：

- 泛型类型名称应以字母 T 开头。

- 如果泛型类型可以被任何类替换（因为没有特殊要求），并且只使用一个泛型类型，则字符 T 是很好的泛型类型名称：

```csharp
public class List<T> { }
```

```csharp
public class LinkedList<T> { }
```

- 如果泛型类型有特殊要求（例如，必须实现接口或从基类派生），或者使用了两个或多个泛型类型，则应为类型名称使用描述性名称：

```csharp
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e);
```

```csharp
public delegate TOutput Converter<TInput, TOutput>(TInput from);
```

```csharp
public class SortedList<TKey, TValue> { }
```

### 创建泛型类

首先从一个普通的非泛型简化链表类开始，该类可以包含任何类型的对象，然后将此类转换为泛型类。

使用链表时，一个元素引用下一个元素。因此，你必须创建一个类，用于包装链表中的对象并引用下一个对象。LinkedListNode 类包含一个名为 Value 的属性，该属性由构造函数初始化。除此之外，LinkedListNode 类还包含对列表中下一个和前一个元素的引用，这些引用可以通过属性访问。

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

代码片段 LinkedListObjects/LinkedListNode.cs

LinkedList 类包括类型为 LinkedListNode 的 First 和 Last 属性，用于标记列表的开头和结尾。AddLast() 方法将新元素添加到列表末尾。首先，创建一个 LinkedListNode 类型的对象。如果列表为空，则将 First 和 Last 属性设置为新元素；否则，将新元素作为最后一个元素添加到列表中。通过实现 GetEnumerator() 方法，可以使用 foreach 语句遍历列表。GetEnumerator() 方法使用 yield 语句来创建枚举器类型。


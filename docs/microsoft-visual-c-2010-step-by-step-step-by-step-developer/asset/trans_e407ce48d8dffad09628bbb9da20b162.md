

Enqueue 方法将对象添加到队列的头部，而 Dequeue 方法移除队列另一端的对象。这些方法的定义如下：

```
public void Enqueue( object item );
public object Dequeue();
```

由于 Enqueue 和 Dequeue 方法操作的是对象，你可以对 Circles、PhoneBooks、Clocks 或本书前面练习中见过的任何其他类的队列进行操作。但是，需要注意的是，你必须将 Dequeue 方法返回的值强制转换为适当的类型，因为编译器不会自动执行从 object 类型的转换。如果不转换返回的值，你将得到编译器错误 "Cannot implicitly convert type 'object' to 'Circle'."。

这种需要执行显式转换的需求在很大程度上削弱了 object 类型所提供的灵活性。很容易编写如下代码：

```
Queue myQueue = new Queue();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
Clock myClock = (Clock)myQueue.Dequeue(); // run-time error
```

虽然这段代码可以编译，但它无效，并在运行时抛出 System.InvalidCastException。错误的原因是尝试将对 Circle 的引用存储在 Clock 变量中，而这两种类型不兼容。此错误直到运行时才会被发现，因为编译器没有足够的信息在编译时执行此检查。被移除对象的实际类型只有在代码运行时才会显现出来。

使用 object 方法创建泛化类和方法的另一个缺点是，如果运行时需要将对象转换为值类型再转换回来，可能会使用额外的内存和处理器时间。请考虑下面操作 int 变量队列的代码示例：

```
Queue myQueue = new Queue();
int myInt = 99;
myQueue.Enqueue(myInt); // box the int to an object
...
myInt = (int)myQueue.Dequeue(); // unbox the object to an int
```

Queue 数据类型期望其持有的项为引用类型。将值类型（例如 int）入队，需要将其装箱以转换为引用类型。同样，将项出队到 int 中，需要将其拆箱以将其转换回值类型。有关更多详细信息，请参阅第 8 章中标题为 "Boxing" 和 "Unboxing" 的部分。虽然装箱和拆箱是透明发生的，但它们会增加性能开销，因为涉及动态内存分配。每个项的开销很小，但当程序创建包含大量值类型的队列时，开销会累积。

## 泛型解决方案

C# 提供泛型，以消除对转换的需求、提高类型安全性、减少所需的装箱量，并使创建泛化类和方法更加容易。泛型类和方法接受类型参数，用于指定它们操作的对象类型。.NET Framework 类库包括 System.Collections.Generic 命名空间中许多集合类和接口的泛型版本。以下代码示例展示了如何使用此命名空间中的泛型 Queue 类来创建 Circle 对象的队列：

```
using System.Collections.Generic;
Queue<Circle> myQueue = new Queue<Circle>();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
myCircle = myQueue.Dequeue();
```

关于前面示例中的代码，有两点需要注意：

- 在声明 myQueue 变量时，在尖括号中使用类型参数 <Circle>
- 执行 Dequeue 方法时没有强制转换

尖括号中的类型参数指定队列接受的对象类型。此队列中对方法的所有引用都会自动期望使用此类型而非 object，因此在调用 Dequeue 方法时无需强制转换为 Circle 类型。编译器会检查以确保类型不会意外混用，如果你尝试将项从 circleQueue 出队到 Clock 对象中，例如，它会在编译时而非运行时生成错误。

如果你查看 Microsoft Visual Studio 2010 文档中泛型 Queue 类的描述，你会发现它定义如下：

```
public class Queue<T> : ...
```

T 标识类型参数，并在编译时作为实际类型的占位符。当你编写代码来实例化泛型 Queue 时，你提供应替换为 T 的类型（前面示例中的 Circle）。此外，如果你接着查看 Queue<T> 类的方法，你会发现其中一些方法（例如 Enqueue 和 Dequeue）将 T 指定为参数类型或返回值：

```
public void Enqueue ( T item );
public T Dequeue();
```

类型参数 T 会在你声明队列时替换为你指定的类型。此外，编译器现在有足够的信息在生成应用程序时执行严格的类型检查，并可以尽早捕获任何类型不匹配错误。

你还应该注意，这种将 T 替换为指定类型的过程并不仅仅是文本替换机制。相反，编译器执行完整的语义替换，因此你可以为 T 指定任何有效类型。以下是更多示例：

```
struct Person
{
    ...
}
...
Queue<int> intQueue = new Queue<int>();
Queue<Person> personQueue = new Queue<Person>();
Queue<Queue<int>> queueQueue = new Queue<Queue<int>>();
```

前两个示例创建值类型的队列，而第三个示例创建队列的队列（int 队列）。例如，对于 intQueue 变量，编译器还会生成以下版本的 Enqueue 和 Dequeue 方法：

```
public void Enqueue( int item );
public int Dequeue();
```

将这些定义与前一节中所示的非泛型 Queue 类的定义进行对比。在从泛型类派生的方法中，传递给 Enqueue 的 item 参数作为值类型传递，不需要装箱。同样，Dequeue 返回的值也是值类型，不需要拆箱。

泛型类也可以拥有多个类型参数。例如，泛型 System.Collections.Generic.Dictionary 类期望两个类型参数：一个用于键，另一个用于值。以下定义展示了如何指定多个类型参数：

```
public class Dictionary<TKey, TValue>
```

字典提供键/值对的集合。你将值（类型 TValue）与关联的键（类型 TKey）一起存储，然后通过指定要查找的键来检索它们。Dictionary 类提供一个索引器，允许你使用数组表示法访问项。它定义如下：

```
public virtual TValue this[ TKey key ] { get; set; }
```

请注意，索引器使用类型 TKey 的键来访问类型 TValue 的值。要创建和使用名为 directory 的字典（包含由 string 键标识的 Person 值），可以使用以下代码：

```
struct Person
{
    ...
}

...

Dictionary<string, Person> directory = new Dictionary<string, Person>();
Person john = new Person();
directory["John"] = john;
...

Person author = directory["John"];
```

与泛型 Queue 类一样，编译器会检测尝试将非 Person 结构的值存储在 directory 中的行为，并确保键始终是 string 值。有关 Dictionary 类的更多信息，你应该阅读 Visual Studio 2010 文档。

> 注意 你也可以使用与泛型类相同的类型参数语法来定义泛型结构和接口。

## 泛型与泛化类

需要注意的是，使用类型参数的泛型类与设计为接受可强制转换为不同类型的参数的泛化类不同。例如，System.Collections.Queue 类是一个泛化类。此类只有一个实现，其方法接受 object 参数并返回 object 类型。你可以将此类用于 int、string 和许多其他类型，但在每种情况下，你使用的是同一个类的实例，并且必须将使用的数据转换为 object 类型并从中转换回来。

将此与 System.Collections.Generic.Queue<T> 类进行比较。每次使用带类型参数的此类（例如 Queue<int> 或 Queue<string>）时，你实际上会导致编译器生成一个全新的类，该类碰巧具有由泛型类定义的功能。这意味着 Queue<int> 是与 Queue<string> 完全不同的类型，但它们碰巧具有相同的行为。你可以将泛型类视为定义模板的类，编译器随后按需使用该模板生成新的类型特定类。泛型类的类型特定版本（Queue<int>、Queue<string> 等）称为构造类型，你应该将它们视为截然不同的类型（尽管它们具有一组相似的方法和属性）。


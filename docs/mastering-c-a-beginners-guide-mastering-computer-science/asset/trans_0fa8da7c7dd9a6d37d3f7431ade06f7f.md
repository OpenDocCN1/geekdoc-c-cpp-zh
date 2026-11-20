

构建自己的函数的能力在你需要创建新函数时可能很有用。例如，你可以创建一些不属于 Math 类但必须使用的数学函数。其中一些函数是

```
asinh(x) = log(x + sqrt(x2 + 1))
acosh(x) = log(x + sqrt(x2 - 1))
atanh(x) = (log(1+x) - log(1-x)) / 2
```

## 函数运算

你可以在表达式中添加或减去函数（委托）。如果添加两个函数值，当调用生成的函数变量时，两个函数都会被执行。这也就是所谓的多播委托。你也可以从多播委托中移除一些函数。在以下示例中，我们添加了两个与 Action<string> 类型匹配的函数：

```
static void Hello(string s)
{
    System.Console.WriteLine("Hello, {0}!", s);
}
static void Goodbye(string s)
{
    System.Console.WriteLine("Goodbye, {0}!", s);
}
```

这些方法接受一个字符串参数且不返回任何内容。在以下代码中，演示了如何应用委托运算来操作多播委托：

```csharp
Action<string> action = Console.WriteLine;
Action<string> hello = Hello;
Action<string> goodbye = Goodbye;
action += Hello;
action += (x) => { Console.WriteLine(
    "Greeting {0} from lambda expression", x); };
action("First"); // called WriteLine,
Hello, and lambda expression
```

```csharp
action -= hello;
action("Second"); // called WriteLine, and
lambda expression
```

```csharp
action = Console.WriteLine + goodbye
    + delegate(string x) {
    Console.WriteLine(" Greeting {0} from
    delegate", x);
};
```

```csharp
action("Third"); // called WriteLine,
Goodbye, and delegate
(action - Goodbye)("Fourth"); // called
WriteLine and delegate
```

首先，我们创建了三个指向 WriteLine、Hello 和 Goodbye 函数的委托。然后，我们将 Hello 函数和一个新的 lambda 表达式添加到第一个委托中。运算符 += 用于附加将由多播委托调用的新函数。最终，它将创建一个多播委托，一旦被调用就会调用所有三个函数。最后，你可以看到如何创建表达式并实现它。在最后一条语句中，表达式 action - goodbye 的结果是一个不包含 Goodbye 函数的 action 函数组合。

## C# 函数式编程

现在，我们可以继续学习一些函数式编程示例。函数可以作为参数传递这一事实使我们能够开发非常通用的结构。例如，假设你想创建一个通用函数，用于确定数组中满足某些条件的对象数量。以下示例展示了如何实现此函数。6

```csharp
public static int Count<T>(T[] arr,
Predicate<T> condition)
{
    int counter = 0;
    for (int i = 0; i < arr.Length; i++)
    if (condition(arr[i]))
        counter++;
    return counter;
}
```

在此函数中，我们正在统计数组中满足条件的元素。确定条件是否满足的代码没有硬编码在函数中，而是作为参数（谓词）传递。此函数可用于各种情况，例如统计标题长度超过十个字符的书籍数量，或价格低于二十的书籍数量，或统计数组中的负数。

此外，你还可以使用函数式编程来替换一些标准的 C# 结构。一个典型示例是使用以下清单中所示的块：

```csharp
using (obj)
{
    obj.DoAction();
}
```

using 块应用于可释放对象。在 using 块中，你可以操作对象、调用一些方法等。当 using 块结束时，对象将被简单地移除。或者，你可以不使用 using 块，而是创建自己的函数来包装将应用于对象的操作：

```csharp
public static void Use<T>(this T obj,
    Action<T> action) where T : IDisposable
{
    using (obj)
    {
        action(obj);
    }
}
```

## 高阶函数

将函数作为常规对象使用，使我们能够将它们作为其他函数的参数和结果来应用。管理其他函数的函数称为高阶函数。

在使用 LINQ 库时，高阶函数很常见。例如，如果你想使用某个函数将序列转换为新序列，你会使用类似于 Select LINQ 函数的东西：

```csharp
// Apply a function f T1 -> T2 to each
// element of data using a List
public static IEnumerable<T2> MySelect<T1,
    T2>(this IEnumerable<T1> data, Func<T1,
    T2> f)
{
    List<T2> retVal = new List<T2>();
    foreach (T1 x in data) retVal.
        Add(f(x));
    return retVal;
}
```

在此示例中，函数遍历列表，将函数 f 应用于每个元素，将结果放入新列表，并返回集合。通过修改函数 f，你可以使用相同的通用高阶函数创建原始序列的各种转换。

## 异步函数

函数的基本特性之一是它们可以异步调用，这意味着你可以启动一个函数，继续工作，然后在需要结果时等待函数结束。C# 中的每个函数对象都有以下方法：

- BeginInvoke 启动函数执行但不等待函数完成。
- IsCompleted 检查执行是否完成。
- EndInvoke 阻塞当前线程的执行，直到函数完成。

函数异步执行示例：

```csharp
Func<int, int, int> f = Klass.SlowFunction;
//Start execution
IAsyncResult async = f.BeginInvoke(5, 3,
null, null); //calls function with
arguments (5,3)
//Check is function completed
if(async.IsCompleted) {
int result = f.EndInvoke(async);
}
//Finally - demand result
int sum = f.EndInvoke(async);
```

在此示例中，变量 f 提供了对某个计算两个数字之和的慢函数的引用。或者，你可以分别启动调用并传递参数，检查计算是否完成，并显式请求结果。此类函数的示例在以下清单中显示：

```csharp
public class Klass{
public static int SlowFunction(int x,
int y) {
    Thread.Sleep(10000);
    return x+y;
}
}
```

## 带回调的异步函数

在前面的示例中，你了解到参数被传递给函数，但还有其他设置为 null 的参数。这些参数是：

- 函数完成时将被调用的回调函数。
- 将传递给回调函数的一些对象。

这样一来，你不需要显式检查函数是否已执行——只需传递将在函数完成执行时被调用的回调函数。带回调的调用示例在以下代码中显示：⁸

```csharp
Func<int, int, int> f = Klass.SlowFunction;
//Start execution
f.BeginInvoke(5, 3, async => {
    string arguments = (string)async.AsyncState;
    var ar = (AsyncResult)async;
    var fn = (Func<int, int, int>)ar.AsyncDelegate;
    int result = fn.EndInvoke(async);
    Console.WriteLine("f({0}) = {1}", arguments, result);
},
"5,3"
);
```

回调函数（或本示例中的 lambda 表达式）接受一个名为 async 的参数，该参数包含有关异步调用的信息。当你将 lambda 表达式的参数强制转换为 AsyncResult 时，可以找到原始函数并调用其 EndInvoke 方法。结果，你可以在控制台窗口中打印它。此外，不需要在主代码中显式检查函数是否已完成——只需让它知道完成时应该做什么即可。

## 元组

元组是动态形成所需数据结构的绝佳方式。你可以通过将属于元组的一组字段传递给 Tuple 来创建元组。下面展示了一个使用元组的函数示例：

```csharp
Random rnd = new Random();
Tuple<double, double> CreateRandomPoint()
{
    var x = rnd.NextDouble() * 10;
    var y = rnd.NextDouble() * 10;
    return Tuple.Create(x, y);
}
```

此函数在 10x10 区域内创建一个随机的 2D 点。


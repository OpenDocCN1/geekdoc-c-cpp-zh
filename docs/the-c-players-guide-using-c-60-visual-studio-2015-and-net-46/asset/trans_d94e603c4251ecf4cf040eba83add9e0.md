

新的、稍大的数组。我们最终将新值放入新数组的最后一个位置，并更新我们的 **items** 实例变量以使用这个新的、稍长的数组。

我们完成的类看起来大致如下：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Generics
{
    public class PracticeList<T>
    {
        private T[] items;

        public PracticeList()
        {
            items = new T[0];
        }

        public T GetItem(int index)
        {
            return items[index];
        }

        public void Add(T newItem)
        {
            T[] newItems = new T[items.Length + 1];
            for (int index = 0; index < items.Length; index++)
                newItems[index] = items[index];

            newItems[newItems.Length - 1] = newItem;

            items = newItems;
        }
    }
}
```

## 类型参数约束

对于任何泛型类型参数，你可以对实际可用于它的类型施加约束或限制。例如，你可以声明泛型类型必须派生自特定的基类，或者必须实现特定的接口。

虽然这些约束限制了可用于泛型类型占位符的实际类型，但这也使得 C# 编译器和 CLR 能够了解更多关于你实际使用的类型的信息。如果 C# 编译器可以确定泛型类型将派生自特定的基类，它就知道你可以调用属于该基类的方法。

简而言之，虽然约束限制了你可以使用的类型，但它让你在使用类型参数时拥有更大的能力。

要指定约束，你使用 *where* 关键字和冒号（":”）运算符：

```
public class PracticeList<T> where T : IComparable
{
    //...
}
```

现在，既然我们知道 **T** 必须使用 **IComparable** 接口，我们就可以在类中的任何地方使用 **IComparable** 接口的方法。无论我们最终为泛型类型参数 **T** 提供什么类型，都必须实现 **IComparable** 接口（尽管它做更多也是可以的）。这些约束指定了所需的 *最低* 要求。

可以通过用逗号分隔来为单个类型添加多个约束，如果你有多个泛型类型，可以为每个类型使用新的 **where** 关键字来指定类型约束。

```
public class PracticeDictionary<K, V> where K : SomeRandomInterface, SomeBaseClass
    where V : SomeOtherInterface
{
    //...
}
```

你还可以指定无参数构造函数约束，这要求所使用的类型具有公共无参数构造函数。这是通过添加 **new()** 作为约束来完成的：

```
public class PracticeList<T> where T : new()
{
    //...
}
```

有了这个，我们知道我们的类型参数 **T** 具有无参数构造函数，我们可以利用这一点：

```
T newObject = new T();
```

有趣的是，你不能添加“有参数”的构造函数约束。（你不能说 **where T : new(int)**，或者类似的东西。）

你还可以使用 **struct** 或 **class** 约束来指定类型必须是值类型或引用类型：

```
public class PracticeList<T> where T : class // Must be a reference type.
{
    //...
}
```

或者：

```
public class PracticeList<T> where T : struct // Must be a value type.
{
    //...
}
```

你还可以指示一个类型参数必须派生自另一个类型参数：

```
public class GenericClass<T, U> where T : U
{
    //...
}
```

## 泛型方法

除了泛型类之外，你还可以有使用泛型的单个方法。这些可以是任何类或结构体的一部分，无论是泛型还是常规。与泛型类一样，当你想要一组方法，除了它们操作的类型之外完全相同时，这很有用。要做到这一点，你只需在方法名之后、括号之前列出泛型类型参数，如下所示：

```
public T LoadObject<T>(string fileName) { ... }
```

与类一样，你可以使用任意数量的泛型类型参数，应用泛型约束，并且还可以在方法的参数列表和返回类型中使用泛型类型参数：

```
public T Convert<T, U>(T item) where T : class
{
    // ...
}
```

要使用泛型方法，你会执行以下操作：

```
Person person = LoadObject<Person>("person1.txt");
```

## 试一试！

泛型测验。回答以下问题以检查你的理解。完成后，将你的答案与下面的答案进行核对。如果有遗漏，请回去复习讨论该内容的章节。

- 1. 描述泛型解决的问题。
- 2. 如何使用泛型 List 类创建一个字符串列表？
- 3. 如何指示一个类具有泛型类型参数？
- 4. 判断题。泛型类只能有一个泛型类型参数。
- 5. 判断题。泛型类型约束限制了可用于泛型类型的内容。
- 6. 判断题。约束允许你使用你所约束的事物的方法。

答案：(1) 在不创建大量仅因所用类型不同而相异的类型的情况下实现类型安全。 (2) List<string> strings = new List<string>(); (3) 在类名后的尖括号中。 (4) 错误。 (5) 正确。 (6) 正确。

## 第 4 部分

## 高级主题

我们已经涵盖了 C# 语言的大部分内容。到这个时候，你很可能能够制作大部分你想要制作的程序，并理解其他人编写的大部分代码。但还有更多需要学习。

请随意继续阅读；这些都是有价值的信息。但如果你想现在就去写自己的酷程序，并在需要或有空时回来阅读第 4 部分的章节，那也没问题。

在第 4 部分中，我们将逐主题地探讨 C# 语言的更多高级功能，并处理一些你很快可能需要执行的常见任务。这包括：

- 关于命名空间和 using 指令的更多内容（第 26 章）。
- 关于方法的更多内容（第 27 章）。
- 从文件读取和写入文件（第 28 章）。
- 使用异常处理错误（第 29 章）。
- 委托（第 30 章）。
- 事件（第 31 章）。
- 重载运算符（第 32 章）和创建索引器（第 33 章）。
- 为现有类型创建扩展方法（第 34 章）。
- Lambda 表达式（第 35 章）和查询表达式（第 36 章）。
- 为你的应用程序进行多线程处理（第 37 和 38 章）。
- 简要了解 C# 中值得了解的其他一些功能（第 39 章）。

## 命名空间和 Using 指令

- **概要**
- 命名空间只是被集体赋予一个名称的类型集合。它们通常是相关代码的集合。
- 类型的完全限定名称是命名空间名称和类型名称的组合。你始终可以使用类型的完全限定名称。
- using 指令告诉编译器，如果它找到一个不是完全限定的名称，应该在特定的命名空间中查找。
- 名称冲突是指编译器知道两个同名的不同类型。可以通过使用完全限定名称或使用别名来解决。
- 可以为任何静态类添加 using static 指令，允许你在不需要类名的情况下使用该方法：using static System.Console；稍后：WriteLine(x)；

回到第 3 章，当我们制作 Hello World 程序时，我们第一次看到了 using 指令和 namespace 关键字。当时，我提到理解这两个密切相关的概念还有更多内容，但那是另一天的讨论。那一天终于到来了！

在本章中，我们将了解什么是命名空间，并深入探讨程序中散布的类型名称的使用。然后我们将看看 using 指令实际上做什么。所有这些都会让你对代码中这两个重要部分的运作方式有更好的了解。

## 命名空间

在程序中，有可能存在两个完全同名的类型。想想看：你认为世界上存在多少个 Point 类？非常多。



using System.Threading.Tasks;

namespace Generics // Your namespace might be different.
{
    public class PracticeList<T>
    {
    }
}

你可以看到，这与一个普通的类是一样的，唯一的区别是里面多了那个 **<T>**。正是它让这个类能够使用泛型。

这为我们的泛型类型参数起了一个名字（**T**）。随后，这个类型就可以在整个类型中使用，用作返回类型、方法参数类型、实例变量类型、属性类型等等。在接下来的几节中，我们很快就会看到这方面的例子。

泛型类型名可以是任何合法的标识符，但有两种常见模式：使用单个大写字母（**T**、**K**、**V** 等），以及使用某个简单名称并在前面加上一个 **T**（比如 **TKey** 和 **TValue**）。在只需要单个泛型参数的地方，大多数人往往就直接用 **T**。

如果你想要多个泛型类型参数，只需把它们放在同一个位置，在尖括号内为它们命名，并用逗号分隔即可。例如：**<TKey, TValue>**。

## 在类中使用你的泛型类型

既然我们已经创建了一个带有泛型类型参数的类，我们就可以在整个类中使用这个类型。例如，既然这是一个列表，我们可能想把列表中的项存放在某个地方。因此我们可以把下面这段作为实例变量添加进去：

```
private T[] items;
```

我们创建了一个名为 **items** 的 **private** 数组，但你会看到该数组的类型是 **T**——我们的泛型参数类型，而不是某个“真实”的类型。因此，每当有人使用我们的 **PracticeList** 类时，他们会选择要使用的类型，而他们选择的类型就会填入这里。如果他们创建的是 **new PracticeList<int>()**，那么对于这个实例来说，它就会变成一个 **ints** 数组（**private int[] items**）。

我们可能还想要一个构造函数，让数组一开始就有 0 个项：

```
public PracticeList()
{
    items = new T[0];
}
```

这已经足够直白了。我们创建了一个使用泛型类型参数 **T** 的新数组，其中包含 0 个项。是的，一个包含 0 个项的数组基本上没什么用，但我们会随着添加项而不断扩展它。那么，一个返回列表中特定索引处的项的方法怎么样？

```
public T GetItem(int index)
{
    return items[index];
}
```

在这种情况下，返回类型就是我们的泛型类型参数 **T**。如果我们有一个 **PracticeList<int>**，那么它就会返回一个 **int**。如果它是 **PracticeList<double>**，它就会返回一个 **double**。

那么，一个向列表中添加项的方法呢？这稍微复杂一些，因为它需要调整数组的大小（严格来说，是创建一个稍大一点的新数组，然后把各项复制到新数组中）。

```
public void Add(T newItem)
{
    // Make a new bigger array with room to store the new item.
    T[] newItems = new T[items.Length + 1];

    // Copy all of the old items over to the new array.
    for (int index = 0; index < items.Length; index++)
        newItems[index] = items[index];

    // Put the new item at the end.
    newItems[newItems.Length - 1] = newItem;

    // Update our instance variable to hold this new array instead of the old array.
    items = newItems;
}
```

我们又一次让泛型类型参数派上了用场。这一次，它被用作方法的输入（我们只希望能添加与列表类型相匹配的项），同时也用于创建那个我们要把所有内容复制过去的新数组。

我们完成的类大致如下所示：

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

## 泛型类型约束

到目前为止，我们的泛型类型参数为另一个要使用的类型预留了一个位置，而且字面上任何类型都可以放进去。这使得人们可以随意使用他们想要的类型作为相关的泛型类型。这通常是一件好事。

但它确实有一个问题：在泛型类型内部，你几乎对它所使用的对象一无所知。你唯一能保证的是它是一个 **object**，因此你在泛型类型的实例上唯一能使用的成员，就是属于 **object** 的那些成员（*Equals*、*ToString*、*GetHashCode* 等）。

许多场景并不要求我们对泛型类型参数做任何特定的事情。例如，一个集合只需要跟踪它即可，并不需要与它交互。在这些情况下，上述限制并不是问题。

但如果你确实需要能够对泛型类型参数做一些操作，你可能会发现，你想要限制哪些实际类型可以用于该泛型类型参数。如果你这样做，就限制了使用时可以填入的类型，但你也对自己的泛型类型了解得更多了。

举个例子，下面展示了如何要求泛型类型参数必须由实现了 **IComparable** 接口的东西来填充：

```
public class PracticeList<T> where T : IComparable
{
  ///...
}
```

如果我们像这样加上泛型类型约束，我们就再也无法创建类型参数被填充为未实现 **IComparable** 的东西的 **PracticeList** 实例了。但作为交换，我们现在可以在类中使用 **IComparable** 的方法，因为我们可以确定 **T** 至少是那样的。

可以通过逗号分隔来为单个类型添加多个约束，如果你有多个泛型类型，可以使用新的 **where** 关键字为它们各自指定类型约束。

```
public class PracticeDictionary<K, V> where K : SomeBaseClass, SomeRandomInterface
                                        where V : SomeOtherInterface
{
  ///...
}
```

你还可以指定无参构造函数约束，它要求所使用的类型具有一个公共的无参构造函数。这可以通过添加 **new()** 作为约束来实现：

```
public class PracticeList<T> where T : new()
{
  ///...
}
```

这样一来，我们就知道类型参数 **T** 有一个无参构造函数，并且可以调用它：

```
T newObj = new T();
```

有趣的是，你不能添加“带参数”的构造函数约束。（你不能写 **where T : new(int)** 之类的东西。）

你还可以使用 struct 或 class 约束来指定某个类型必须是值类型或引用类型：

```
public class PracticeList<T> where T : class   // Must be a reference type.
{
  ///...
}
```

或者：

```
public class PracticeList<T> where T : struct   // Must be a value type.
{
  ///...
}
```

你还可以指明一个类型参数必须派生自另一个类型参数：

```
public class GenericClass<T, U> where T : U
{
    // ...
}
```

## 泛型方法

除了泛型类之外，你还可以有使用泛型的独立方法。它们可以是任何类或结构体的一部分；无论是泛型的还是普通的。与泛型类一样，当你想要一组除了所操作的类型之外完全相同的方法时，这很有用。要做到这一点，你只需把泛型类型参数列在方法名之后、括号之前，像这样：

```
public T LoadObject<T>(string fileName) { ... }
```

与类一样，你可以使用任意多个泛型类型参数，应用泛型约束，还可以在方法的参数列表和返回类型中使用泛型类型参数：

```
public T Convert<T, U>(T item) where T : class
{
    // ...
}
```

要使用泛型方法，你可以这样做：

```
Person person = LoadObject<Person>("person1.txt");
```

## default 运算符

C# 包含一个运算符，它可以产生任何特定类型的默认值。它看起来像这样：

```
int value = default(int);
```

简而言之，某个类型的默认值在含义上尽可能接近 0。具体来说：

-   对于所有整数类型和浮点类型，就是值 0。
-   对于 **bool**，是 false。
-   对于 `char`，是数值为 0 的字符——也就是 NULL 控制字符。
-   对于枚举，它会是 0。即使你为所有枚举成员都赋了非零值，这一点也成立。
-   对于类（包括 `string` 和数组），它会是 `null`。
-   对于结构体，每个元素都会取其类型的默认值。

当你使用泛型并需要为某个泛型类型的变量赋值时，default 运算符就很有用。如果你对泛型类型了解不多，那么这件事就很难做到。例如，如果你不知道某个东西是值类型还是引用类型，那么你就不能这样做：

```
T returnValue = null;
```

你不能给它赋 null，因为它可能不是引用类型。同样，你也不能给它赋 0 或任何其他值。

在这些情况下，你唯一能做的就是给它赋默认值：

```
T returnValue = default(T);
```

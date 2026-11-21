

- 2. 在“项目”菜单上，单击 **添加引用**。在 **添加引用** 对话框中，单击 **浏览** 选项卡。移到文件夹 Microsoft Press\\Visual CSharp Step By Step\\Chapter 18\\BinaryTree\\BinaryTree\\bin\\Debug，单击 **BinaryTree.dll**，然后单击 **确定**。

**BinaryTree** 程序集已添加到 **解决方案资源管理器** 中显示的引用列表。

- 3. 在显示 **Program.cs** 文件的 **代码和文本编辑器** 窗口中，将以下指令添加到 Program.cs 文件的顶部：

```
using BinaryTree;
```

此命名空间包含 **Tree<TItem>** 类。

- 4. 在 **Main** 方法之后向 **Program** 类添加一个名为 **InsertIntoTree** 的方法。这应该是一个 **static** 方法，它接受一个 **Tree<TItem>** 变量和一个名为 **data** 的 **TItem** 元素 **params** 数组。

方法定义应如下所示：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data)
{
}
```

> **提示** 实现此方法的另一种方法是为 **Tree<TItem>** 类创建扩展方法，方法是将 **this** 关键字作为前缀添加到 **Tree<TItem>** 参数，并在静态类中定义 **InsertIntoTree** 方法，如下所示：
> 
> ```csharp
> public static class TreeMethods
> {
>     public static void InsertIntoTree<TItem>(this Tree<TItem> tree,
>         params TItem[] data)
>     {
>         ...
>     }
>     ...
> }
> ```
> 
> 此方法的主要优点是，你可以直接在 **Tree<TItem>** 对象上调用 **InsertIntoTree** 方法，而不是将 **Tree<TItem>** 作为参数传递。但是，为了本练习，我们将保持简单。

- 5. 用于插入到二叉树中的元素的 **TItem** 类型必须实现 **IComparable<TItem>** 接口。修改 **InsertIntoTree** 方法的定义并添加适当的 **where** 子句，如下面代码中加粗部分所示：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
}
```

- 6. 将下面加粗显示的语句添加到 InsertIntoTree 方法中。这些语句检查用户是否确实向方法传递了一些参数（数据数组可能为空），然后遍历 params 列表，使用 Insert 方法将每个项添加到树中。树作为返回值传回：

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
    if (data.Length == 0)
        throw new ArgumentException("Must provide at least one data value");
    foreach (TItem datum in data)
    {
        tree.Insert(datum);
    }
}
```

## 测试 InsertIntoTree 方法

- 1. 在 Program 类的 Main 方法中，添加下面加粗显示的语句，这些语句创建一个用于保存字符数据的新 Tree，使用 InsertIntoTree 方法用一些示例数据填充它，然后使用 Tree 的 WalkTree 方法显示它：

```
static void Main(string[] args)
{
    Tree<char> charTree = new Tree<char>('M');
    InsertIntoTree<char>(charTree, 'X', 'A', 'M', 'Z', 'Z', 'N');
    charTree.WalkTree();
}
```

- 2. 在“生成”菜单上，单击“生成解决方案”。验证解决方案是否编译通过，如有必要，更正任何错误。

- 3. 在“调试”菜单上，单击“启动但不调试”。

程序运行并按以下顺序显示字符值：
A, M, M, N, X, Z, Z

- 4. 按 Enter 键返回到 Visual Studio 2010。

## 协变和泛型接口

在第 8 章中，你学习过可以使用 object 类型来保存任何其他类型的值或引用。例如，下面的代码完全合法：

```
string myString = "Hello";
object myObject = myString;
```

请记住，从继承角度来看，String 类派生自 Object 类，因此所有字符串都是对象。

现在考虑以下泛型接口和类：

```
interface IWrapper<T>
{
    void SetData(T data);
    T GetData();
}
```

```
class Wrapper<T> : IWrapper<T>
{
    private T storedData;
    void IWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }
    T IWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

Wrapper<T> 类围绕指定类型提供一个简单的包装器。IWrapper 接口定义了 Wrapper<T> 类用于存储数据的 SetData 方法以及 Wrapper<T> 类用于检索数据的 GetData 方法。你可以创建此类的实例并用它来包装字符串，如下所示：

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
Console.WriteLine("Stored value is \"{0}\"", storedStringWrapper.GetData());
```

该代码创建 Wrapper<string> 类型的实例。它通过 IWrapper<string> 接口引用对象以调用 SetData 方法。（Wrapper<T> 类型显式实现其接口，因此你必须通过适当的接口引用调用方法。）该代码还通过 IWrapper<string> 接口调用 GetData 方法。如果运行此代码，它将输出消息“Stored value is Hello”。

现在看下面这行代码：

```
IWrapper<object> storedObjectWrapper = stringWrapper;
```

此语句与前面代码示例中创建 IWrapper<string> 引用的语句类似，区别在于类型参数是 object 而不是 string。此代码合法吗？请记住，所有字符串都是对象（你可以将字符串值赋给对象引用，如前面所示），因此从理论上讲，此语句看起来很有希望。

但是，如果你尝试，该语句将无法编译，并显示消息 "Cannot implicitly convert type 'Wrapper<string>' to 'Wrapper<object>'."。

你可以尝试显式转换，如下所示：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
```

此代码可以编译，但在运行时会因 InvalidCastException 异常而失败。问题在于，虽然所有字符串都是对象，但反之则不然。如果允许此语句，你可以编写如下代码，该代码最终试图将 Circle 对象存储在字符串字段中：

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
Circle myCircle = new Circle();
storedObjectWrapper.SetData(myCircle);
```

IWrapper<T> 接口据说是不变的。你不能将 IWrapper<A> 对象赋给类型为 IWrapper<B> 的引用，即使类型 A 派生自类型 B。默认情况下，C# 实现此限制以确保代码的类型安全。

## 协变接口

假设你定义了接下来显示的 IStoreWrapper<T> 和 IRetrieveWrapper<T> 接口来替代 IWrapper<T>，并在 Wrapper<T> 类中实现了这些接口，如下所示：

```
interface IStoreWrapper<T>
{
    void SetData(T data);
}
```

```
interface IRetrieveWrapper<T>
{
    T GetData();
}
```

```
class Wrapper<T> : IStoreWrapper<T>, IRetrieveWrapper<T>
{
    private T storedData;

    void IStoreWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }

    T IRetrieveWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

从功能上讲，`Wrapper<T>` 类与之前相同，只是你通过不同的接口访问 `SetData` 和 `GetData` 方法：

```
Wrapper<string> stringwrapper = new Wrapper<string>();
IStoreWrapper<string> storedStringWrapper = stringwrapper;
storedStringWrapper.SetData("Hello");
IRetrieveWrapper<string> retrievedStringWrapper = stringwrapper;
Console.WriteLine("Stored value is {0}", retrievedStringWrapper.GetData());
```

现在，下面的代码合法吗？

```
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

简短的回答是“不”，它会像之前一样无法编译。但是，如果你仔细想想，虽然 `C#` 编译器认为此语句不类型安全，但做出此假设的理由不再有效。`IRetrieveWrapper<T>` 接口允许你使用 `GetData` 方法读取 `IWrapper<T>` 对象中保存的数据，并且它不提供任何更改数据的方式。在这种情况下，类型参数仅作为泛型接口中方法的返回值出现，你可以告知编译器某些隐式转换是合法的，并且它不必强制执行严格的类型安全。你可以在声明类型参数时指定 `out` 关键字来实现此目的，如下所示：

```
interface IRetrieveWrapper<out T>
{
    T GetData();
}
```

此功能称为协变。只要类型 `A` 到类型 `B` 存在有效转换，或者类型 `A` 派生自类型 `B`，你就可以将 `IRetrieveWrapper<A>` 对象赋给 `IRetrieveWrapper<B>` 引用。下面的代码现在可以编译并按预期运行：

```
// string derives from object, so this is now legal
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

只有当类型参数作为方法的返回类型出现时，才能为类型参数指定 `out` 修饰符。如果使用类型参数来指定任何方法参数的类型，则 `out` 修饰符是非法的，代码将无法编译。此外，协变仅适用于引用类型。这是因为值类型无法形成继承层次结构。

下面的代码无法编译，因为 `int` 是值类型：

```
Wrapper<int> intwrapper = new Wrapper<int>();
IStoreWrapper<int> storedIntWrapper = intwrapper; // this is legal
...
// the following statement is not legal - ints are not objects
IRetrieveWrapper<object> retrievedObjectWrapper = intwrapper;
```

.NET Framework 定义的几个接口表现出协变，包括你将在第 19 章“枚举集合”中遇到的 `IEnumerable<T>` 接口。




基于你对对象和类的理解，你可能会对自己说：“我可以创建一个类来处理这个。然后每当需要时，我就可以使用这个类而不是数组，集合的增长和缩减将自动发生。” 确实，这将是一个很棒的可重用类。多么绝妙的主意！你从这个开始：

```csharp
public class ListOfNumbers
{
    private int[] _numbers = new int[0];

    public int GetItemAt(int index) => _numbers[index];
    public void SetItemAt(int index, int value) => _numbers[index] = value;

    public void Add(int newValue)
    {
        int[] updated = new int[_numbers.Length + 1];
        for (int index = 0; index < _numbers.Length; index++)
            updated[index] = _numbers[index];

        updated[^1] = newValue;
        _numbers = updated;
    }
}
```

这个 ListOfNumbers 类具有一个 int 数组字段。它包含在列表中获取和设置特定索引处项目的方法。此外，它还包含一个 Add 方法，该方法将一个新 int 追加到集合末尾，将所有内容复制到一个稍长的新数组中，并将新值放在末尾。Add 中的代码基本上与我们之前的 AddToArray 方法相同。我不会添加删除项目的代码，但你可以做类似的事情。

现在我们可以这样使用这个类：

```csharp
ListOfNumbers numbers = new ListOfNumbers();
numbers.Add(1);
numbers.Add(2);
numbers.Add(3);
Console.WriteLine(numbers.GetItemAt(2));
```

这是一个更好的解决方案，因为它是面向对象的。与其拥有一个散乱的数组和一个散乱的方法来处理它，不如将两者合并。该类按需处理集合的增长，外部世界可以自由地假设它完成了分配给它的任务。而且它是可重用的！定义了这个类后，每当我们想要一个可增长的 int 集合时，我们就创建一个 ListOfNumbers 的新实例，然后就可以开始了。

我确实有一个抱怨。使用数组时，你可以使用索引运算符。numbers[0] 比 numbers.GetItemAt(0) 更简洁。我们可以用在第 41 级学到的工具来解决这个问题。目前，我们就先将就着用吧。

然而，还有一个更严重的问题。我们可以随时创建 ListOfNumbers 的实例，但如果我们需要的是字符串怎么办？ListOfNumbers 是围绕 int 构建的。如果我们需要字符串类型，它就没用了。

仅使用我们已知的工具，我们有两种选择。我们可以直接创建一个 ListOfStrings 类：

```csharp
public class ListOfStrings
{
    private string[] _strings = new string[0];

    public string GetItemAt(int index) => _strings[index];
    public void SetItemAt(int index, string value) => _strings[index] = value;
    public void Add(string newValue) { /* Details skipped */ }
}
```

这有潜力，虽然不太好。如果我们需要一个 `bools` 列表怎么办？一个 `doubles` 列表？一个点列表？一个 `int[]` 列表？我们要做多少个这样的类？我们将不得不反复复制粘贴这段代码，每次都要做微小的调整来更改类型。在第 23 级，我们说过带有重复代码的设计比没有重复代码的设计更差。这种方法会产生大量重复代码。想象一下，做了 20 个这样的类，却发现它们中有个 bug！

第二种方法就是使用 `object`。使用 `object`，我们可以用它来处理任何东西：

```csharp
public class List
{
    private object[] _items = new object[0];

    public object GetItemAt(int index) => _items[index];
    public void SetItemAt(int index, object value) => _items[index] = value;

    public void Add(object newValue) { /* Details skipped */ }
}
```

可以这样使用：

```csharp
List numbers = new List();
numbers.Add(1);
numbers.Add(2);

List words = new List();
words.Add("Hello");
words.Add("World");
```

不幸的是，这也有几个重大缺点。第一个是 `GetItemAt` 方法（以及其他方法）返回一个 `object`，而不是 `int` 或 `string`。我们必须强制转换它：

`int first = (int)numbers.GetItemAt(0);`

第二个缺点是，我们抛弃了编译器通常会帮助我们进行的所有类型检查。考虑一下这段代码，它可以编译但并不好：

```csharp
List numbers = new List();
numbers.Add(1);
numbers.Add("Hello");
```

你看到问题了吗？从它的名字来看，`numbers` 应该只包含数字。但我们刚刚往里面丢了一个 `string`。编译器无法检测到这一点，因为我们使用的是 `object`，而 `string` 是一个 `object`。这段代码直到你强制转换为 `int`，期望它是一个 int，却发现它是一个 `string` 时才会失败。

这两种解决方案都不完美。但泛型正是拯救局面的地方。

## 定义泛型类型

泛型类型是一种类型定义（类、结构体或接口），它为所使用的一些类型留出了占位符。这在概念上类似于创建带有参数的方法，允许外部世界提供一个值。展示泛型类型的最简单方法是通过一个泛型 `List` 类的示例：

```csharp
public class List<T>
{
    private T[] _items = new T[0];

    public T GetItemAt(int index) => _items[index];
    public void SetItemAt(int index, T value) => _items[index] = value;

    public void Add(T newValue)
    {
        T[] updated = new T[_items.Length + 1];

        for (int index = 0; index < _items.Length; index++)
            updated[index] = _items[index];

        updated[^1] = newValue;

        _items = updated;
    }
}
```

在继续之前，我要插入一个重要说明。上面的代码定义了我们自己的自定义泛型 `List` 类。你可能会想，“我可以使用这样的东西！” 但已经有一个现成的泛型 `List` 类，它能做到这一切及更多，经过了充分测试，并且经过优化。这段代码说明了泛型类型，但一旦我们了解了官方的 `List<T>` 类（第 32 级），我们应该改用那个。现在回到我们的讨论。

在定义类时，我们可以在尖括号中（即那个 `<T>`）标识一个类型占位符。这个占位符类型称为 *泛型类型参数*。它类似于方法参数，只是它在更高级别工作，并代表稍后将选择的特定类型。它可以在整个类中使用，如上述代码中的几个地方所示。当使用这个 `List<T>` 类时，该代码将提供它需要的特定类型，而不是 `T`。例如：

```csharp
List<int> numbers = new List<int>();
numbers.Add(1);
numbers.Add(2);
```

在这种情况下，`int` 被用作 *泛型类型参数*（类似于调用方法时传递参数）。在这里，`int` 将在所有列出 `T` 的地方使用。这意味着 `Add` 方法将有一个 `int` 参数，而 `GetItemAt` 将返回一个 `int`。

无需定义其他类型，我们可以使用不同的类型参数，例如 `string`：

```csharp
List<string> words = new List<string>();
words.Add("Hello");
words.Add("World");
```

重要的是，这个潜在问题现在会被编译器捕获：

```csharp
words.Add(1); // ERROR!
```

变量 **words** 是一个 `List<string>`，而不是 `List<int>`。编译器可以识别类型相关问题并将其标记。我们创造了两全其美的局面：我们只需要创建一个类型，但仍然可以保持类型安全。

顺便说一句，许多 C# 程序员会将 `List<T>` 读作或发音为“list of T”，将 `List<int>` 发音为“list of **int**。”

名称 T 本身并没有什么神奇之处。我们本可以称其为 **M**、**Type** 或 **_wakawaka**。但是，类型名称有两种约定：单个大写字母（**T**、**K**、**V** 等）或大写 **T** 后跟一些更具描述性的单词或短语，例如 **TItem**。如果你只有一个泛型类型参数，**T** 几乎是通用的。

### 多个泛型类型参数

你也可以通过在尖括号中列出多个泛型类型参数，并用逗号分隔：

```csharp
public class Pair<TFirst, TSecond>
{
    public TFirst First { get; }
    public TSecond Second { get; }

    public Pair(TFirst first, TSecond second)
    {
        First = first;
        Second = second;
    }
}
```

可以这样使用：

```csharp
Pair<string, double> namedNumber = new Pair<string, double>("pi", 3.1415926535);
Console.WriteLine($"{namedNumber.First} is {namedNumber.Second}");
```

泛型类型可能会有相当复杂的名称。`Pair<string, double>` 是一个很长的名称，而且情况可能更糟。而不是 `string`，它可能是一个 `List<string>`，甚至是另一个 `Pair<int, int>`。这会导致嵌套泛型类型，名称极其冗长：`Pair<Pair<int, int>, double>`。虽然我在本书中一直避免使用 **var** 以保持清晰，但像这样的长而复杂的名称正是有些人更喜欢使用 **var** 或 **new()**（不列出类型）的原因；如果没有它，这个复杂的名称会出现两次，使代码难以理解。

### 继承和泛型类型

泛型类和继承可以结合使用。泛型类可以从普通非泛型类或其他泛型类派生，普通类也可以从泛型类派生。在这样做时，你有几种处理基类中泛型类型的选项。最简单的方法就是保持泛型类型参数 *开放*：

```csharp
public class FancyList<T> : List<T>
{ ... }
```

基类的泛型类型参数在派生类中仍然作为泛型类型参数保留。或者，派生类可以 *关闭* 泛型类型参数，从而产生一个不再是泛型的派生类：


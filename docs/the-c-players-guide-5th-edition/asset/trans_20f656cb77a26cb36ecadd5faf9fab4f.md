

```
#elif LINUX
Console.WriteLine("Hello Linux!");
#else
Console.WriteLine("Hello mystery operating system!");
#endif
```

`#if` 和 `#elif` 指令也可以使用 `&&` 和 `||` 检查多个符号。

符号通常在项目的配置文件 (`.csproj`) 中定义，但 `#define` 允许你为单个文件定义特定符号：

```
#define WINDOWS
```

同样，`#undef` 为单个文件取消定义符号：

```
#undef DEBUG
```

`#define` 和 `#undef` 指令必须位于文件开头。

## 命令行参数

Main 方法有一个 `string[] args` 参数。使用顶级语句，即使在代码中看不到它，你也可以在 Main 方法中访问这个变量。如果你显式编写 `Main` 方法（第 33 级中描述的传统模型），则会显式写出此参数。`args` 包含从命令行启动程序的人提供的命令行参数。命令行参数允许他人决定你的程序应该做什么，而无需通过 `Console.WriteLine` 和 `Console.ReadLine` 进行交互式来回。这使得人们可以从脚本中运行你的程序，或无需人类持续交互。

你可以通过 `args` 参数访问这些命令行参数，它们全都是字符串，可能需要解析：

```
int a = Convert.ToInt32(args[0]);
int b = Convert.ToInt32(args[1]);
Console.WriteLine(a + b);
```

我们可以这样从命令行运行此程序：

```
C:\Users\RB\Documents>Add.exe 3 5
```

历史上许多程序都会生成一个 `int` 值来指示成功或失败。如果你想模拟这种行为，也可以将 `Main` 更改为返回 `int`。如果这样做，悠久的传统是：返回 `0` 表示成功，其他任何值都表示失败，具体数字代表特定类型的错误。

## 部分类

你可以使用 `partial` 关键字将类、结构或接口的定义拆分到多个文件或部分中：

```
public partial class SomeClass
{
    public void DoSomething() { }
}
```

```
public partial class SomeClass
{
    public void DoSomethingElse() { }
}
```

这种分离允许两方（例如程序员和自动代码生成器）在类的各自部分中工作，而无需担心破坏对方的工作。例如，在 GUI 应用程序中，你通常会使用设计器工具在屏幕上拖放控件。设计器可以相应地编辑类的一部分，而程序员可以手动编辑第二部分，互不干扰。设计器永远不会破坏你编写的内容，你也不会破坏设计器生成的内容。

## 部分方法

使用部分类时，一部分有时需要依赖另一部分中预期已定义的方法。部分方法允许一部分定义不带方法体的方法签名，同时希望另一部分填充其余内容：

```
public partial class SomeClass
{
    public partial void Log(string message);
    public void DoStuff() => Log("I did stuff.");
}

public partial class SomeClass
{
    public partial void Log(string message) => Console.WriteLine(message);
}
```

上半部分知道 Log 方法会存在并将其使用，但定义在另一部分中提供。如果从未定义方法体，编译器会捕获它并生成编译器错误。

如果部分方法是 void 且隐式为私有（未声明可访问性级别），编译器会允许你（如果愿意）跳过定义。相反，它会移除对未定义方法的调用。由于该方法既是私有的也是 void 的，这种移除没有任何后果。

## 臭名昭著的 GOTO 关键字

C# 有一个 goto 语句，允许你在方法中跳转到任意位置。教授 goto 语句的正确用法很简单：不要使用！这有些夸张，但这是给新 C# 程序员的最佳建议。（现在可以随意跳过。）

C# 中的许多结构都会导致执行流在各处跳转。if 语句、循环、continue、break 和 return 都会这样做。但这些结构都有特定的结构，使程序员容易分析和理解。goto 语句则不然。事实上，goto 通常会导致代码极其混乱，几乎不可能在确信逻辑保持不变的同时移除 goto。

然而，其机制很简单。在方法中，你可以放置标签或带标签的语句。在方法的其他位置，你可以放置 goto 语句，它会调用要跳转到的标签。例如：

```
int number = 0;
Top:
Console.WriteLine(number);
number++;
if (number < 10)
goto Top;
```

**Top** 是一个标签，而 **goto Top**; 是一个 **goto** 语句，会导致执行流跳回到该标签。然而，此代码在机制上与以下代码相同：

```
for (int number = 0; number < 10; number++)
Console.WriteLine(number);
```

哪个更容易让你理解？

这段代码是 **goto** 能达到的最简单形式，实际情况可能更糟糕。即使是简单的逻辑，使用 **goto** 也容易迅速变得一团糟。如果你考虑使用 **goto**，请先穷尽所有其他可能的方案。通常，代码的其他安排能更简洁地解决问题。

## 泛型协变和逆变

使用继承时，只要期望基类，就可以随时用派生类替换。假设我们在一个小型继承层次结构中有以下两个类：

```
public class GameObject // Any object in the game world.
{
 public float X { get; set; }
 public float Y { get; set; }
}

public class Ship : GameObject
{
 public string? Name { get; set; }
}
```

由于继承，你可以在任何期望 GameObject 的地方使用 Ship 对象：

```
GameObject newObject = new Ship();
```

或者，对于签名为 void Add(GameObject toAdd) 的方法，你可以使用 Add(new Ship()) 调用它。

Ship 可以替换 GameObject，因为它只是一种特殊的 GameObject。

这种可替换性不会自动转移到使用它们的泛型类型。Ship 派生自 GameObject，但 List<Ship> 并未派生自 List<GameObject>。以下是这会带来问题的原因：

```
List<GameObject> objects = new List<Ship> { new Ship(), new Ship(), new Ship() };
objects.Add(new Asteroid());
```

objects 的类型是 List<GameObject>，但它目前包含一个 List<Ship>，只能容纳 Ship 实例。在第二行，我们尝试添加一个新的 Asteroid 对象。这看起来合理，因为变量的类型是 List<GameObject>。但 objects 当前引用的是更具体的 List<Ship>，无法处理 Asteroids。这就是为什么泛型不会自动支持类似继承的关系。

虽然一般情况禁止普遍应用类似继承的关系，但某些特定情况给了我们一线希望。想象一下，如果 List<T> 仅将 T 对象用作输出而从不用作输入——也就是说，我们从不将其用作参数类型或属性设置器等，而仅将其用于返回类型和属性获取器。我们描述的问题情况将不存在。

如果类型参数仅用于输出（返回类型和属性获取器），你可以将类型参数标记为如此，并支持这种类似继承的结构。IEnumerable<T> 通过其 T 参数满足这些条件。它使用 out 关键字标记了 T：

```
public interface IEnumerable<out T> { /* ... */ }
```

由于 IEnumerable 的 T 参数标记了 out，以下是允许的：

```
IEnumerable<Ship> ships = new List<Ship>();
IEnumerable<GameObject> objects = ships;
```

objects 将持有对 List<Ship> 的引用。这与我们之前看到的危险场景很接近，但通过 IEnumerable<T> 接口，我们无法尝试向其中添加其他子类型。我们是安全的。

out 只能应用于接口和委托上的泛型类型参数，不能应用于类或结构。当类型参数标记了 out 时，编译器确保它永远不会用作输入（参数或属性设置器）。

决定泛型类型如何处理其类型参数的规则称为变体规则。正如我们最初看到的 List<T>，默认是不变性（或者说它是不变的），这意味着根本没有关系。当仅用作输出时，正如我们看到的 IEnumerable<T>，这称为协变（或者说 IEnumerable<T> 对 T 是协变的）。

相反的情况也存在，称为逆变（或者说是逆变的）。假设一个接口仅将泛型类型参数用于输入。在这种情况下，你可以在泛型类型参数上放置 in 关键字：

```
public interface IStringMaker<in T>
{
    string MakeString(T value);
}
```

你可以实现以下两个实现：

```
public class ShipStringMaker : IStringMaker<Ship>
{
    public string MakeString(Ship ship) => $"Ship named {ship.Name}.";
}
```

```
public class GameObjectStringMaker : IStringMaker<GameObject>
{
    public string MakeString(GameObject g) => $"Object at ({g.X}, {g.Y}).";
}
```

由于 IStringMaker<T> 是逆变的，你可以这样做：

```
IStringMaker<Ship> stringMaker1 = new ShipStringMaker();
IStringMaker<Ship> stringMaker2 = new GameObjectStringMaker();
Console.WriteLine(stringMaker1.MakeString(new Ship { Name = "USS Enterprise" }));
Console.WriteLine(stringMaker2.MakeString(new Ship { Name = "USS Enterprise" }));
```


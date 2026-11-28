

}
}
}

事实上，较新的顶级语句风格编译成的代码几乎完全相同。假设你写了以下代码：

```csharp
Faction faction = PickFaction();
Console.WriteLine($"You've chosen to join the {faction} Faction.");

Faction PickFaction()
{
    Console.WriteLine("What faction do you want to be?");
    string? choice = Console.ReadLine();
    return choice switch
    {
        "Federation" => Faction.Federation,
        "Klingon" => Faction.Klingon,
        "Romulan" => Faction.Romulan,
    };
}

public enum Faction { Federation, Klingon, Romulan }
```

编译器将此代码转换为以下内容：

```csharp
internal class Program
{
    static void <Main>(string[] args)
    {
        Faction faction = PickFaction();
        Console.WriteLine($"You've chosen to join the {faction} faction.");

        Faction PickFaction()
        {
            Console.WriteLine("What faction do you want to be?");
            string? choice = Console.ReadLine();
            return choice switch
            {
                "Federation" => Faction.Federation,
                "Klingon" => Faction.Klingon,
                "Romulan" => Faction.Romulan,
            };
        }
    }
}
public enum Faction { Federation, Klingon, Romulan }
```

几个值得注意的点：(1) 它不再称为 Main，而是称为 <Main>$，这是一个“难以言说”的名称，你的代码无法按名称引用它。(2) 你的语句被放置在这个生成的 main 方法中。(3) 你的方法也作为局部函数放入 main 方法中。(4) 你定义的任何类型都放置在 main 方法和 Program 类之外。

通过以下问题检查你的知识：

- 1. 判断题。using 指令使得你不需要使用完全限定名称。
- 2. 以下每个类型位于哪个命名空间中？(a) Console (b) List<T>，(c) StringBuilder。
- 3. 声明命名空间使用什么关键字？
- 4. 判断题。你永远不应该编写自己的 Program 类和 Main 方法。

答案：(1) 正确。(2) (a) System (b) System.Collections.Generic (c) System.Text (3) namespace。(4) 错误。

## 挑战：世仇之争 75 XP

在命名空间之岛上，两个牧场主家族是命名空间勋章的看护者。他们正处于世仇之中。他们是 iFields 家族和 McDroids 家族。iFields 家族饲养羊和猪，而 McDroids 家族饲养猪和牛。由于两家都有猪，他们不断发生冲突。如果你能解决争端并帮助他们追踪动物，这两个家族就会把命名空间勋章交给你。

## 目标：

- 在 IField 命名空间中创建 Sheep 类（完全限定名称为 IField.Sheep）。
- 在 IField 命名空间中创建 Pig 类（完全限定名称为 IField.Pig）。
- 在 McDroid 命名空间中创建 Cow 类（完全限定名称为 McDroid.Cow）。
- 在 McDroid 命名空间中创建 Pig 类（完全限定名称为 McDroid.Pig）。
- 在 main 方法中，为 IField 和 McDroid 命名空间添加 using 指令。创建所有四个类的新实例。Sheep 和 Cow 没有冲突，因此请确保可以使用 new Sheep() 和 new Cow() 创建新实例。使用别名或完全限定名称解决冲突的 Pig 类。

## 挑战：决斗传统 100 XP

Programmain 的居民，组织勋章的守护者，似乎在躲避你，透过百叶窗窥视着你，将你独自留在尘土飞扬的街道上。路上唯一的其他人站在你面前——一位灰发皱脸的妇女和两个站在她身后的壮汉。“我们听说可能有程序员要来这边。但你不是真正的程序员。在远古时代，程序员会声明他们的 Main 方法，使用命名空间，并将程序拆分为多个文件。你可能甚至不知道那些东西是什么。呸！”她朝地上吐口水，命令你离开，但你知道，如果你能展示自己掌握她提到的工具，就能赢得她和镇民的认可——并获得组织勋章。请使用你在其他挑战中创建的较大程序之一，完成以下任务。

## 目标：

- 为你的程序提供传统的 Program 类和 Main 方法，而不是顶级语句。
- 将每个类型放在命名空间中。
- 将每个类型放在其自己的文件中。（小类型如枚举或记录可以作为例外。）
- 回答这个问题：在使用过顶级语句和传统入口点后，你更喜欢哪种，为什么？

## 第 34 级

### 方法再探

### 速成

- 参数可以赋予默认值，从而在调用时变为可选：void DoStuff(int x = 4) 可以作为 DoStuff(2) 或 DoStuff() 调用，后者使用默认值 4。
- 调用方法时可以命名参数：DoStuff(x: 2)。这样可以按任意顺序提供参数。
- params 允许使用可变数量的参数调用方法：DoStuff(params string[] words) 可以像 DoStuff("a") 或 DoStuff("a", "b", "c") 这样调用。
- 使用 ref 或 out 按引用传递，允许方法与另一个方法共享变量的内存并防止复制数据：void PassByReference(ref int x) { ... } 然后 PassByReference(ref a);。当被调用的方法初始化变量时，使用 out。
- 通过定义 Deconstruct 方法（例如，void Deconstruct(out float x, out float y) { ... }），你可以将对象解包为多个变量：(float x, float y) = point;
- 扩展方法允许你定义静态方法，这些方法看起来像是另一种类型的方法：static string Extension(this string text) { ... }

第 13 级介绍了方法的基础知识。但那只是冰山一角。让我们深入了解所有 C# 开发者都应该知道的一些高级方法用法。

### 可选参数

可选参数允许你为参数定义默认值。如果你对默认值满意，调用方法时不需要提供参数。假设你编写了以下方法来模拟掷骰子：

```csharp
private Random _random = new Random();
public int RollDie(int sides) => _random.Next(sides) + 1;
```

这段代码让你可以掷任意面数的骰子：传统的 6 面骰子、20 面骰子，或者 107 面骰子。这种灵活性很好，但如果 99% 的时间你都想要 6 面骰子怎么办？

你的代码会到处都是 `RollDie(6)` 调用。这不一定不好，但它会让你想知道是否有更好的方法。

你可以定义一个无参数的重载，然后像上面那样用 `6` 调用它：

```csharp
public int RollDie() => RollDie(6);
```

使用可选参数，你可以在方法定义处指定默认值：

```csharp
public int RollDie(int sides = 6) => _random.Next(sides) + 1;
```

只定义了一个 `RollDie` 方法，但它可以以以下两种方式之一调用：

```csharp
RollDie(); // 使用默认值 6。
RollDie(20); // 使用 20 而不是默认值。
```

你可以有多个带有可选值的参数，并可以将它们与普通非可选参数混合使用，但可选参数必须放在最后。

只有在存在明显的值选择或通常使用相同值时，才应使用可选参数。如果不存在标准或明显的值，通常最好跳过默认值。

默认值必须是编译时常量。你可以使用任何字面量或由字面量组成的表达式，但不允许其他表达式。例如，你不能将 `new List<int>()` 用作默认值。如果你需要这样做，请使用重载。

### 命名参数

当方法有许多参数或多个相同类型的参数时，有时很难记住它们出现的顺序。Math 的 Clamp 方法就是一个很好的例子，因为它有三个相同类型的参数：

```csharp
Math.Clamp(20, 50, 100);
```

这是将值 20 限制在 50 到 100 的范围内，还是将值 100 限制在 20 到 50 的范围内？

当有疑问时，C# 允许你为每个传入的参数写出参数名：

```csharp
Math.Clamp(min: 50, max: 100, value: 20);
```

这能立即明确哪个参数是哪个，还允许你按任意顺序提供它们。Math.Clamp 期望 `value` 排在第一位，但这里它排在最后。

使用此功能时，你不必命名每个参数，可以选择性地命名。但是，一旦开始按任意顺序排列，就不能再使用未命名的参数了。

### 可变数量的参数

看一下这个计算两个数平均值的方法：

```csharp
public static double Average(int a, int b) => (a + b) / 2.0;
```

如果你想计算三个数的平均值怎么办？我们可以这样做：

```csharp
public static double Average(int a, int b, int c) => (a + b + c) / 3.0;
```


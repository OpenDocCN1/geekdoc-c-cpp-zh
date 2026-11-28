
如前所述，在本章中，当你在文件顶部放置 using 指令时，你允许代码仅使用类名来访问命名空间中包含的所有类型。

使用静态类时（我们在第18章中讨论过），你还可以使用一种特殊的 using 指令，称为 using static 指令。静态类是指标记为 static 的类。这会强制其所有成员都为静态。静态类主要用于实用工具类，或者你想将一堆相关方法归类到共享名称下的情况。两个非常常见的例子是 Console 和 Math 类，我们花了很多时间讨论过它们。

对于这些静态类，你可以为这些类添加带有 static 关键字的 using 指令，这样你就可以访问其方法，而无需甚至命名它所属的类：

```
using static System.Math;
using static System.Console;

namespace StaticUsingDirectives
{
    public static class Program
    {
        public static void Main(string[] args)
        {
            double x = PI;
            WriteLine(Sin(x));
            ReadKey();
        }
    }
}
```

上述代码说明，一旦为静态类添加了 using 指令，你就可以直接引用其成员。不再使用 Math.PI 和 Math.Sin，我们可以直接使用 PI 和 Sin。不再使用 Console.WriteLine 和 Console.ReadKey，我们可以直接使用 WriteLine 和 ReadKey。

像大多数语言特性一样，这有点两面性。代码更加简洁固然很好。但与此同时，你也剥离了关于每个静态方法、属性或变量来自哪个类型的有意义信息。有可能会过度使用此功能。当额外的简洁性能让事情更清晰时使用它，当它让事情更模糊时则避免使用。

## 试一试！

命名空间测验。回答以下问题以检查你的理解。完成后，将你的答案与下面的答案对照。如果有遗漏，请回去复习讨论该部分的章节。

- 1. 判断题。using 指令使先前不可访问的代码可访问。
- 2. 判断题。using 指令使你不需要使用完全限定名。
- 3. 判断题。允许两个类型具有相同的名称。
- 4. 判断题。名称冲突是指两个类型具有相同的名称。
- 5. 列出解决名称冲突的两种方法。
- 6. 需要添加什么 using 指令，才能将 System.Math 的 Abs（绝对值）方法用作 Abs(x) 而不是 Math.Abs(x)？

答案：(1) 错误。(2) 正确。(3) 正确。(4) 正确。(5) 使用完全限定名或别名。(6) using static System.Math;

## 方法重访

### 一句话概要

- 可以通过为参数提供默认值来使参数可选：`public void DoSomething(int x = 6) { ... }`
- 调用方法时，可以为参数命名：`DoSomethingElse(x: 4, z: 2, y:1);` 这样做时，可以按任何顺序放置参数。
- 通过使用 `params` 关键字，方法可以具有可变数量的参数。
- `ref` 和 `out` 关键字可用于方法参数，以传递实际变量，而不仅仅是变量的内容，允许被调用的方法修改调用方法中变量的内容。

我们最初在第15章中介绍了方法。现在我们将再次探讨方法，并讨论一些更高级的功能，因为现在我们已经准备好了。

## 可选参数

假设你正在编写一个方法来模拟掷骰子，即在1到骰子面数之间选择一个随机数。类似这样：

```
private Random random = new Random();

public int RollDie(int sides)
{
    return random.Next(sides) + 1;
}
```

有99%的时间，你可能会为 `sides` 参数传入6。每次都要说 `RollDie(6)` 会有点烦人。C# 提供了一种为参数指定默认值的方法，使其成为可选参数，只要你接受默认值即可。这样做非常简单：

182 ■ 第27章 方法重访

```
public int RollDie(int sides = 6)
{
    return random.Next(sides) + 1;
}
```

使用此代码，你现在可以调用 **RollDie()**，将使用值6，或者如果你愿意，仍然可以回退到传入一个值：

```
RollDie(); // Uses the default value of 6.
RollDie(20); // Uses 20 instead of the default.
```

虽然你可以拥有任意数量的可选参数，并可以将它们与非可选参数混合使用，但所有可选参数都必须位于末尾，在所有“正常”参数之后。

## 命名参数

偶尔，你会想使用一个方法，但不记得参数的顺序。当方法需要多个相同类型的参数时，这尤其如此。例如，请看下面的方法，它接受一个输入值并将其限制在特定范围内，然后返回结果：

```
public int Clamp(int value, int min, int max)
{
    if(value < min) { return min; } // Bump the value up to the min if too low.
    if(value > max) { return max; } // Move the value down to the max if too high.
    return value; // Otherwise, we're good with the original value.
}
```

当你使用此方法时，可能会看到类似这样的内容：

```
Clamp(20, 50, 100);
```

当你看到这个时，你总是需要做一些挖掘来弄清楚发生了什么。它是将值100限制在20到50的范围内？还是将值20限制在50到100的范围内？

为避免这种歧义，C# 允许你为参数提供名称。方法是写上参数名，后跟冒号，并且每个变量只能赋值一次。

```
Clamp(min: 50, max: 100, value: 20);
```

使用命名参数后，非常清楚哪个值属于哪个参数。此外，只要编译器能弄清楚每个东西放在哪里，这就允许你按任何顺序放置参数，因此你不需要担心官方顺序，只要它们都有值即可。

调用方法时，可以使用常规未命名参数或命名参数，但所有常规参数必须排在前面，并且每个变量只能赋值一次。

你还可以将可选参数与命名参数结合使用。

此功能的一个副作用是，参数名现在是程序公共接口的一部分。更改参数名可能会破坏使用命名参数调用该方法的代码。

## 可变数量的参数

假设你想对一些数字求平均值。编写一个求两个数平均值的方法很容易：

```
public static double Average(int a, int b)
{
    return (a + b) / 2.0;
}
```

如果你想求三个数的平均值呢？你可以为其编写一个类似的方法：

```
public static double Average(int a, int b, int c)
{
    return (a + b + c) / 3.0;
}
```

如果你想要5个？或者10个？你可以想象你可以不断添加更多方法，但最终这会变得难以管理。

C# 提供了一种向方法提供可变数量参数的方法，即使用带有数组变量的 params 关键字：

```
public static double Average(params int[] numbers)
{
    double total = 0;

    foreach (int number in numbers)
        total += number;

    return total / numbers.Length;
}
```

对外部而言，params 关键字使其看起来你可以提供任意数量的参数：

```
Average(2, 3);
Average(2, 5, 8);
Average(41, 49, 29, 2, -7, 18);
```

然而，在幕后，C# 编译器会将这些转换为数组以用于方法调用。

还值得指出的是，你可以直接将数组传递给此类方法：

```
int[] numbers = new int[]{ 5, 4, 3, 2, 1 };
Average(numbers);
```

你可以将 params 参数与其他参数结合使用，但 params 参数必须是最后一个，且只能有一个。

## 'out' 和 'ref' 关键字

回到第16章，我们讨论了值语义和引用语义。我们了解到，每当将某物作为参数传递给方法时，变量的内容都会被复制。对于值类型，这意味着我们得到了原始数据的完整副本。对于引用类型，我们得到了引用的副本，该引用仍然指向堆中的同一个对象。

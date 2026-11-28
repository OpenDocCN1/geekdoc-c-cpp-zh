

你可以通过定义一个返回类型为 void 且包含一组输出参数的 Deconstruct 方法，为你的类型赋予此能力。以下内容可以添加到我们定义的各种 Point 类型中：

```
public void Deconstruct(out float x, out float y)
{
    x = X;
    y = Y;
}
```

虽然你可以直接调用 Deconstruct 方法（就像调用其他方法一样），但也可以使用如下代码调用它：

```
(float x, float y) = p;
```

通过添加 Deconstruct 方法，你可以为任何类型赋予此解构能力。这对于以数据为中心的类型尤其有用。（记录类型会自动具备此能力。）

你可以定义具有不同参数列表的多个 Deconstruct 重载。

## 扩展方法

扩展方法是一种静态方法，可以使其看起来像是作为实例方法附加到另一个类型（类、枚举、接口等）上。当你想要为不拥有的类添加功能时，扩展方法非常有用。它们还允许你为那些无法或通常不具备方法的事物添加方法，例如接口或枚举。

例如，string 类具有 ToUpper 和 ToLower 方法，分别生成字符串的大写和小写版本。如果我们想要一个 ToAlternating 方法，使其在每个字母之间交替大小写，通常就无能为力了。我们不拥有 string 类，因此无法将此方法添加到其中。但扩展方法允许我们在其他地方将 ToAlternating 定义为静态方法，然后像它是 string 类的自然组成部分一样使用它：

```
public static class StringExtensions
{
    public static string ToAlternating(this string text)
    {
        string result = "";
        bool isCapital = true;
        foreach (char letter in text)
        {
            result += isCapital ? char.ToUpper(letter) : char.ToLower(letter);
            isCapital = !isCapital;
        }
        return result;
    }
}
```

如上所示，扩展方法必须是静态的，并且位于静态类中。但将其转换为扩展方法的关键是方法第一个参数前的 this 关键字。你只能在第一个参数上这样做。

当你这样定义扩展方法时，可以像调用第一个参数类型的实例方法一样调用它：

```
string message = "Hello, World!";
Console.WriteLine(message.ToAlternating());
```

通常（但不是必须的）将任何给定类型的扩展方法放在名为 [Type]Extensions 的类中。我们为 string 类定义了一个扩展方法，因此该类名为 StringExtensions。

扩展方法可以在 this 参数之后拥有其他参数。调用方法时，这些参数被视为普通参数。因此 ToAlternating(this string text, bool startCapitalized) 可以通过 text.ToAlternating(false) 来调用；

扩展方法只能定义新的实例方法。你不能使用它们来创建扩展属性或扩展静态方法。

## 知识检查

通过以下问题检查你的知识：

问题 1-3 使用以下代码：void DoSomething(int x, int y = 3, int z = 4) { ... }

- 1. 哪些参数是可选的？
- 2. 如果使用 DoSomething(1, 2) 调用，x、y 和 z 的值分别是多少？
- 3. 如果使用以下代码调用：DoSomething(x: 2, z: 9)，x、y 和 z 的值分别是多少？
- 4. **正确/错误。** 必须在所有必需参数之后定义所有可选参数。
- 5. **正确/错误。** 带有 params 关键字的参数必须是最后一个。
- 6. 向参数添加什么关键字可以创建扩展方法？
- 7. 什么关键字表示参数是按引用传递的？
- 8. 给定方法 void DoSomething(int x, params int[] numbers) { ... }，以下哪些是允许的？（a）DoSomething();（b）DoSomething(1);（c）DoSomething(1, 2, 3, 4, 5);（d）DoSomething(1, new int[] { 2, 3, 4, 5 });

答案：（1）y 和 z。（2）x=1,y=2,z=4。（3）x=2,y=3,z=9。（4）正确。（5）正确。（6）this。（7）ref 或 out（8）b、c、d。

## 挑战

Randentheren 的村民经常使用 Random 类，但为其功能有限而苦恼。他们请求你帮助改进 Random，作为交换，他们将赠予你强大方法勋章。他们的抱怨如下：

- Random.NextDouble() 仅返回 0 到 1 之间的值，他们通常需要能够生成 0 到另一个数字（例如 0 到 10）之间的随机 double 值。
- 他们需要从多个字符串中随机选择一个，例如 "up"、"down"、"left" 和 "right"，每个字符串被选中的概率相等。
- 他们需要进行抛硬币操作，随机选择一个 bool 值，通常希望是公平的抛硬币（50% 正面和 50% 反面），但偶尔也需要不等概率。例如，75% 的概率为 true，25% 的概率为 false。

## 目标：

- 如上所述，添加一个 `NextDouble` 扩展方法，为随机生成的 **double** 提供最大值。
- 为 `Random` 添加一个 `NextString` 扩展方法，允许传入任意数量的 `string` 值（使用 `params`）并随机选择其中一个。
- 添加一个 `CoinFlip` 方法，随机选择一个 `bool` 值。它应该有一个可选参数，表示正面出现的频率，默认值应为 0.5，即 50% 的时间。
- **回答这个问题：** 在你看来，是创建一个添加这些方法的派生 `AdvancedRandom` 类更好，还是使用扩展方法更好，为什么？

## 第 35 级

## 错误处理和异常

### 速通

- 异常是 C# 的主要错误处理机制。
- 异常是 `Exception` 类型（或派生类型）的对象。
- 将可能抛出异常的代码放在 `try` 块中，并在 `catch` 块中放置处理程序：`try { Something(); } catch (SomeTypeOfException e) { HandleError(); }`
- 使用 `throw` 关键字抛出新异常：`throw new Exception();`
- `finally` 块标识无论 `try` 块如何退出（异常、提前返回或执行完成）都会运行的代码：`try { ... } finally { ... }`
- 本级包含几条关于抛出和捕获异常的准则。

我们一直假装程序中永远不会出问题，是时候面对现实了。当事情出错时，我们应该怎么做？考虑这段从用户处获取 1 到 10 之间数字的代码。

```
int GetNumberFromUser()
{
    int number = 0;

    while (number < 1 || number > 10)
    {
        Console.Write("Enter a number between 1 and 10: ");
        string? response = Console.ReadLine();
        number = Convert.ToInt32(response);
    }

    return number;
}
```

如果他们输入 "asdf" 会怎样？`Convert.ToInt32` 无法转换此内容，我们的程序就会崩溃。在实际情况下，程序会崩溃并终止。如果你在附加调试器的 Visual Studio 中运行，调试器足够智能，能够识别即将发生崩溃并暂停程序，以便你在其垂死挣扎时检查其状态。

在 C# 中，当一段代码意识到自己遇到了死胡同且无法继续时，检测到问题的代码可以生成一种称为异常的错误。异常会从一个方法冒泡到其调用者，再到该方法的调用者，查看是否有任何代码知道如何解决问题，以便程序能够继续运行。将控制权进一步传递到调用栈上方的此过程称为抛出异常。对抛出的异常做出反应的代码部分称为异常处理程序。或者你可以说，异常处理程序捕获异常以防止其继续传播。

## 处理异常

我们的大部分代码可以处理所有场景而没有失败的可能——例如，**Math.Sqrt** 可以安全地处理所有平方根。（尽管它对负数会生成 **double.NaN** 值。）这是理想的情况。成功是有保证的。

另一方面，**Convert.ToInt32** 不做此类保证。当用 "asdf" 调用时，我们会遇到问题。文本无法转换，该方法无法继续执行其既定工作。我们以前处理此类错误的方法归结为：“亲爱的用户：请不要做蠢事。当你做蠢事时，我无法处理。”然后交叉手指，穿上幸运袜子，抓住你的 **Minecraft 海之眷顾** 附魔。

与其抱有希望，不如直面这个问题。我们首先必须认识到一段代码可能会失败，并且要有恢复计划。有问题的代码放在 **try** 块中，紧随其后的是异常处理程序：

```
try
{
    number = Convert.ToInt32(response);
}
catch (Exception)
{
    number = -1;
    Console.WriteLine($"I do not understand '{response}'.");
}
```

**catch** 块将捕获 **try** 块中出现的任何异常，其中包含的代码将运行，以便你可以从问题中恢复。在这种情况下，如果出于任何原因无法转换为 **int**，我们将显示文本 "I do not understand..." 并将 **number** 设置为 -1。

让我们更具体一点。当代码检测到失败条件——即某种异常或超出寻常或预期的情况时，该代码会创建 **System.Exception** 类（或从 **Exception** 派生的某个类）的新实例。此异常对象表示发生的问题，不同的派生类表示特定的错误类别。然后会**抛出**此异常对象，这开始了在调用栈更上方查找处理程序的过程。在上面的代码中，**Convert.ToInt32** 包含检测此错误、创建异常并抛出它的代码。我们很快就会看到如何自己这样做。

程序首先会在 **Convert.ToInt32** 方法中查找处理此错误的适当 **catch** 块。它不存在，因此搜索继续到调用方法，即我们的代码。如果我们的代码没有能够处理该问题的 **catch** 块，则


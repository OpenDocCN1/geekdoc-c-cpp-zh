

```
namespace CreatingClasses
{
    #region Any region name you want here
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
    #endregion
}
```

您可以嵌套区域。

## #if, #else, #elif, #endif, #define, and #undef

还有许多其他有用的编译器指令，但在深入探讨它们之前，我需要简要讨论一下编译符号。编译符号是可以定义（打开）或未定义（关闭——默认值）的特殊名称。例如，DEBUG 符号在调试模式下编译时会被定义，但在发布模式下编译时不会。您可以定义自己的符号，我稍后会解释。

#if、#else、#elif 和 #endif 指令的工作方式很像 if 语句，只不过它们是编译器要遵循的指令，并且不会出现在最终程序中。例如，您可以将以下内容添加到程序中，#if #endif 块内的部分只有在定义了 DEBUG 时才会被包含在程序中并编译：

```
public static void Main(string[] args)
{
#if DEBUG
    Console.WriteLine("Running in debug mode.");
#else
    Console.WriteLine("Running in release mode.");
#endif
}
```

如果您在调试模式下运行，编译后的程序将等效于：

```
public static void Main(string[] args)
{
    Console.WriteLine("Running in debug mode.");
}
```

当然，如果您在发布模式下运行，则是：

```
public static void Main(string[] args)
{
    Console.WriteLine("Running in release mode.");
}
```

请注意，尽管有这个示例，但最终发布版本与测试时运行方式不同始终有点危险，因为您可能直到程序发布后才会发现所有 bug。

#elif 是 'else if' 的缩写，可用于将一系列条件块链接在一起。

您也可以将 && 和 || 运算符与符号一起使用。

您也可以在文件顶部使用 #define 定义符号，并使用 #undef 取消定义：

```
#undef DEBUG
#define MAGIC
```

这个小块会取消定义或重置 DEBUG 符号，并定义您自己的特殊 MAGIC 符号。需要指出的是，由于您无法确定文件的顺序，使用 #undef 和 #define 仅适用于单个文件。

或者，您可以为整个编译过程定义符号（类似于 DEBUG 会在每个文件中被设置，除非您使用 #undef 将其关闭）。为此，在解决方案资源管理器中右键单击项目并选择“属性”。选择“生成”选项卡，在顶部的“条件编译符号”下，输入您希望为所有文件定义的符号列表，用空格分隔。

## 隐式类型局部变量和匿名类型

到目前为止，每次创建变量时，我们都会指定变量的类型。C# 提供了一种在编译时推断变量类型的方法。过去，我们一直这样做：

```
int a = 3;
```

您也可以创建隐式类型的局部变量。这是通过使用 var 关键字而不是任何特定类型来完成的：

```
var a = 3;
```

非常重要的是要理解，正在使用的类型是在编译时根据分配给它的内容确定的。这与没有类型或任何类型不同。有些语言被称为弱类型语言，变量可以包含您放入的任何类型的信息。var 关键字不会这样做。当编译器查看此内容时，它将使用类型推断将其转换为 int 类型。

类型推断仅适用于局部变量。实例变量或静态类变量必须始终具有显式类型。

尽管这是一个选项，但在大多数情况下，我选择像一贯所做的那样使用显式类型。我这样做是为了清晰起见。仅仅因为编译器可以推断类型，并不意味着您也应该强迫人类这样做。

不同的程序员对 var 关键字有不同的看法。有些人广泛使用它。有些人从不使用它。我让您自己判断何时使用它，但我认为举例说明几种情况以帮助您理解权衡是有用的。从简单的情况开始：

```
var number = 0;
```

由于变量名和整数字面量，人类很容易推断出该 number 变量的类型（int）。

这里还有另一个：

```
var names = new List<string>();
```

这里的类型也非常直观。这是一个泛型 List 类，类型参数是 string（字符串列表）。这是另一种容易确定类型的情况；您甚至节省了几次按键。

现在考虑一下：

```
var results = SendDataToServer(42);
```

祝你好运。除非知道 `SendDataToServer` 的返回类型（最好在文件的其他位置，否则在完全不同的文件中，可能甚至不是您自己的代码），否则无法知道 **results** 的类型。在 Visual Studio 中将鼠标悬停在 **var** 关键字上会显示类型。如果您此刻没有使用 Visual Studio，或者只能查看部分代码（例如在网上查看他人代码），那这就没有帮助了。在这种情况下，要弄清楚类型就变得不可能了。

我不是要说服你选择哪一方。只是要理解使用 **var** 的权衡很重要，这样你就能理解为什么有些程序员非常喜欢它而另一些人非常讨厌它。有了这些信息，你现在可以自己决定何时使用它、何时不使用。

说了这么多，至少有一种情况使用隐式类型很有用，那就是匿名类型。在第 30 章中，我们简要讨论了匿名方法。除了匿名方法，我们还可以创建匿名类型。这意味着您可以在不实际创建类的情况下定义类型。当然，匿名类型的用途有限制，我们稍后会讨论。要跟踪匿名类型，我们 **必须** 使用 **var** 关键字。

其工作原理如下：

```
var anonymous = new { Name = "Steve", Age = 34 };
Console.WriteLine($"{anonymous.Name} is {anonymous.Age} years old.");
```

基本上，在不为其定义特定类型的情况下，我们创建了一个具有两个属性的新类型：一个用于 **Name**，一个用于 **Age**。在第二行，您可以看到我们可以使用该类型并访问其属性。像这样使用匿名类型时，我们 **不能** 使用显式类型，因为我们从未为它创建过类。

出现这种情况的场景很少，但确实会发生。例如，某些 LINQ 查询很好地利用了此功能。

## 可空类型

值类型不允许赋值为 **null**。这是值类型的基本特性，但有时您希望能稍微打破规则。例如，**bool** 是值类型，只能存储 **true** 和 **false**。但有时，我们会遇到某个值可能为真、假或未知的情况。

可空类型的概念解决了这个问题。**可空类型**只是使用 **Nullable<T>** 泛型类型的一种类型：

```
Nullable<bool> nullableBool = true; // We can assign true or false...
nullableBool = null; // but also null.
```

更好的是，C# 提供了一种简写方式：

```
bool? nullableBool = true;
```

您可以使用 **HasValue** 属性来判断可空类型是 **null** 还是包含真实值，并可以使用 **Value** 属性获取值，前提是 **HasValue** 为 true：

```
if (nullableBool.HasValue)
    bool actualValue = nullableBool.Value;
```

您也可以使用 null 合并运算符 (??) 在可空类型为 null 时分配默认值：

```
bool actualValue = nullableBool ?? false;
```

如果 nullableBool 有值，actualValue 变量将包含 nullableBool 的值；如果为 null，则为 false。

(null 合并运算符也可用于任何可能出现 null 的其他情况。它不仅对可空类型有用。)

不能从引用类型创建可空类型，但这没关系，因为它们已经支持 null。

值得注意的是，虽然 Nullable<T> 名义上使值类型能够具有 null 值，但 Nullable<T> 本身仍然是值类型，甚至不能包含 null 引用。相反，它基本上将额外的 bool 值与其余数据关联起来。如果此额外值为 true，则假设正常值有效。如果为 false，则在尝试访问数据时 Nullable<T> 会抛出异常。能够将其视为实际上可以采用 null 值的能力是编译器为您处理的“魔法”。

## 简单的 null 检查：null 传播运算符

C# 6.0 引入了另一个名为 null 传播、简洁 null 检查或 null 传播运算符的强大新功能。

在许多编程语言（尤其是像 C# 这样的面向对象语言）中编程时，最大的烦恼之一就是 null 检查。

假设我们有一个 HighScoreManager 类，它具有一个 Scores 属性，其中包含按从高到低排序的项数组。每个分数都用 HighScore 类的实例表示，该实例引用获得该分数的玩家，而玩家具有玩家姓名。（我知道，这有点拗口。）要获取得分最高的玩家姓名，您的代码可能如下所示：

```
private string GetTopPlayerName()
{
    return highScoreManager.Scores[0].Player.Name;
}
```

这一切看起来都很好，直到您意识到该语句中有五个东西可能为 null。如果其中任何一部分为 null，您将面临 null 引用异常，这可能会导致程序崩溃，并收到愤怒用户关于他们在 KGB、黑帮中的朋友，或者关于他们将您送往“凯塞尔香料矿”度假的含蓄威胁。（有些人非常重视他们的 NullReferenceException。）

重点是，在代码中检查 null 是个好主意。如果有任何东西可能为 null，检查确保它不为 null 是良好的防御性编码实践。

那么这对我们的代码意味着什么？

```
private string GetTopPlayerName()
{
    if (highScoreManager == null) { return; }
    if (highScoreManager.Scores == null) { return; }
```


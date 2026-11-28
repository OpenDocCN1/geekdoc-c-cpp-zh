

## 动态类型检查

使用 C# 的标准静态类型检查，编译器可以检查代码并确保只有正确类型的对象或值被放入变量中，并且只使用该类型拥有的成员。例如，在下面的代码中，编译器可以确保 text 只被赋予字符串值，验证 string 具有 Length 属性，并检查 Console 是否具有一个单 int 参数的 WriteLine 方法：

```
string text = "Hello, World!";
Console.WriteLine(text.Length);
```

你可以通过使用 dynamic 类型让 C# 对变量执行动态类型检查：

```
dynamic text = "Hello, World!";
Console.WriteLine(text.Length);
```

任何变量都可以使用此类型。它告诉编译器跳过静态类型检查，而是在程序运行时进行这些检查。下面的示例滥用了这一点，尝试我们知道 string 对象不会有的操作：

```
dynamic text = "Hello, World!";
text += Math.PI;
text *= 13;
Console.WriteLine(text.PurpleMonkeyDishwasher);
```

这些操作在程序运行时都会失败并抛出 RuntimeBinderException。另一方面，这将会工作：

```
dynamic mystery = "Hello, World!";
Console.WriteLine(mystery.Length);
mystery = 2;
mystery += 13;
mystery *= 13;
Console.WriteLine(mystery);
```

mystery 的内容从字符串变成了 int！我们尝试的所有操作对于 mystery 在操作使用时所包含的任何对象都是合法的。

幕后，mystery 变成了一个对象。编译器会记录关于方法调用的元数据，并在程序运行时使用该元数据来查找正确的成员。请记住，如果你将值类型视为对象，它会被装箱（第 28 级）。这会影响你使用 dynamic 与值类型的方式。

## 动态对象

动态对象是其结构在程序运行时确定的对象。在某些情况下，这些动态对象甚至可以在对象的生命周期内改变结构，添加和删除成员。这不是 C# 设计的初衷，但 C# 支持它，以便在该模型可以产生更简单代码的情况下使用。这主要发生在使用动态编程语言或动态数据格式制作的东西时。

动态对象是通过实现 IDynamicMetaObjectProvider 接口来构建的。实现此接口告诉运行时如何动态查找属性、方法和其他成员。但是 IDynamicMetaObjectProvider 极其底层，既繁琐又容易出错。幸运的是，在大多数情况下，你可以使用一些其他工具。我们将专注于那些其他选项，并跳过 IDynamicMetaObjectProvider 的细节，它值得一整本书来讲解。

## 使用字典模拟动态对象

在开始构建动态对象之前，让我们谈谈如何使用字典来模拟具有灵活成员的动态对象。我提到这一点有两个原因。首先，有时，普通字典比动态对象更直接。其次，大多数动态对象在幕后会使用字典或类似字典的结构来表示自己，因此了解这种模式很有帮助。

下面创建了一个 Dictionary<string, object> 作为动态对象的模拟。键充当属性的名称，值是该属性的内容：

```
Dictionary<string, object> flexible = new Dictionary<string, object>();
flexible["Name"] = "George";
flexible["Age"] = 21;
```

你可以想象设计一个具有 Name 和 Age 属性的类。那会是更干净的代码，但在这种情况下，我们可以在程序运行时根据需要添加更多内容。你无法使用类做到这一点。

添加方法更笨拙，但委托（第 36 级）可以使这成为可能：

```
flexible["HaveABirthday"] = new Action(() => flexible["Age"] = (int)flexible["Age"] + 1);
```

调用这个伪方法也很笨拙，但它确实有效：

```
((Action)flexible["HaveABirthday"])();
```

这段代码从字典中检索 Action 对象，将其强制转换为 Action，然后调用它（末尾的括号）。

我们甚至可以使用 Remove 方法动态删除元素。

语法不方便，尤其是对于方法调用，但它有效。我们将要看的另外两种方法在这方面更加精炼。

## 使用 EXPANDOOBJECT

动态对象的第二个选择是 System.Dynamic 命名空间中的 ExpandoObject 类。ExpandoObject 本质上就是我们刚才看到的字典方法，但语法更好：

```
using System.Dynamic; // This namespace is not automatically included. Add it.

dynamic expando = new ExpandoObject();
expando.Name = "George";
expando.Age = 21;
expando.HaveABirthday = new Action(() => expando.Age++);

expando.HaveABirthday();
```

这里的语法得到了极大的改进。添加属性就像为其赋值一样简单。添加和调用方法的语法也好得多。对于调用方法，它与常规方法调用完全相同！这种更清晰的语法是因为 dynamic 类型，以及 ExpandoObject 实现 IDynamicMetaObjectProvider 来定义其成员应如何被查找和使用。

有趣的是，ExpandoObject 实现了 IDictionary<string, object>，尽管是显式实现的。如果你将 ExpandoObject 强制转换为 IDictionary<string, object>，你可以将其用作字典来执行诸如枚举所有成员或删除属性等操作：

```
var expandoAsDictionary = (IDictionary<string, object>)expando;
foreach(string memberName in expandoAsDictionary.Keys)
    Console.WriteLine(memberName);
expandoAsDictionary.Remove("Age"); // Remove the Age property.
```

## 扩展 DYNAMICOBJECT

动态对象的第二个选项是从 DynamicObject 类派生。从 DynamicObject 派生比使用 ExpandoObject 更棘手，但它也让你对细节有更多控制。它是一个带有大量可重写虚方法的抽象类。你通过创建派生类并重写你想要动态访问的任何类型成员的方法来使用它。例如，如果你想动态获取属性值，则重写 TryGetMember；如果你想动态设置属性值，则重写 TrySetMember；如果你想能够动态调用方法，则重写 TryInvokeMember。重写你想要动态控制的每种类型的成员。

下面的示例在极度简单的一端。它创建一个动态对象，其中属性及其字符串类型的值在构造函数中提供，并重写 TryGetMember 和 TrySetMember 以允许类的用户将它们用作属性：

```
public class CustomObject : DynamicObject
{
    private Dictionary<string, string> _data;

    public CustomObject(string[] names, string[] values)
    {
        _data = new Dictionary<string, string>();

        for (int index = 0; index < names.Length; index++)
            _data[names[index]] = values[index];
    }

    public override bool TryGetMember(GetMemberBinder binder, out object? result)
    {
        if (_data.ContainsKey(binder.Name))
        {
            result = _data[binder.Name];
            return true;
        }
        else
        {
            result = null;
            return false;
        }
    }

    public override bool TrySetMember(SetMemberBinder binder, object? value)
    {
        if (!_data.ContainsKey(binder.Name)) return false;

        // ToString(), in case it isn't already a string.
        _data[binder.Name] = value.ToString();

        return true;
    }
}
```

如这里所示，使用字典是动态对象的常见趋势。

构造函数相对简单，只接受属性名称及其值并将它们存储在字典中。

**TryGetMember** 和 **TrySetMember** 的重写更有趣。每个都有一个 **binder** 参数，提供调用代码试图使用的内容的信息。特别是，`binder.Name` 是他们正在搜索的特定名称。我们在 **TryGetMember** 和 **TrySetMember** 中都使用它来在字典中查找具有该名称的属性。如果存在，我们在 **TryGetMember** 中返回其关联值，并在 **TrySetMember** 中更新它。这两者都预期返回访问成员的尝试是否成功。在 C# 中，失败会导致 **RuntimeBinderException**。

使用这个对象，你可以动态使用其属性：

```
dynamic item = new CustomObject(new string[] { "Name", "Age" },
    new string[] { "HAL", "9000" });
Console.WriteLine($"{item.Name} is {item.Age} years old.");
```

**TryGetMember** 和 **TrySetMember** 动态获取和设置属性。重写 **DynamicObject** 的其他成员以获得其他成员类型的动态行为，包括方法（**TryInvokeMember**）、运算符（**TryUnaryOperation** 和 **TryBinaryOperation**）、索引器（**TryGetIndex** 和 **TrySetIndex**）等。

## 何时使用动态对象变体

C# 倾向于静态类型。当可以时，请选择使用常规类和结构体的静态类型。不要忘记，字典也是一种选择，而且通常是一个更简单的选择。

使用动态对象时，尽可能使用 **ExpandoObject**。它是最简单的使用。

当这还不够时，从 **DynamicObject** 派生一个新类。

| 挑战 | Adds 的统一者 | 75 XP |
|---|---|---|
| "这座城市已经使用了四大添加一百万个时钟周期。但传说预言了一位真正的程序员能够统一他们，"动纳克城的摄政对你说。她向你展示了四大添加： | | |

```
public static class Adds
{
    public static int Add(int a, int b) => a + b;
    public static double Add(double a, double b) => a + b;
    public static string Add(string a, string b) => a + b;
    public static DateTime Add(DateTime a, TimeSpan b) => a + b;
}
```


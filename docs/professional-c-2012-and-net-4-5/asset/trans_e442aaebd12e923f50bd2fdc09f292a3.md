

从语法上不允许这种直接方法。相反，如果你想传递方法，就必须将方法的细节封装在一种新的对象中，即委托。委托，简单来说，是一种特殊的对象——特殊之处在于，目前为止定义的所有对象都包含数据，而委托包含的是方法的地址，或多个方法的地址。

## 声明委托

在 C# 中使用类时，需要分两个阶段进行。首先，你需要定义类——也就是说，需要告诉编译器哪些字段和方法构成了该类。然后（除非你只使用静态方法），你需要实例化该类的一个对象。委托的过程也是一样的。你首先声明要使用的委托。声明委托意味着告诉编译器，该类型的委托将代表哪种方法。然后，你需要创建一个或多个该委托的实例。在幕后，编译器会创建一个代表该委托的类。

声明委托的语法如下：

```
delegate void IntMethodInvoker( int x );
```

这声明了一个名为 IntMethodInvoker 的委托，并表示该委托的每个实例都可以持有一个方法的引用，该方法接受一个 int 参数并返回 void。关于委托需要理解的关键点是，它们是类型安全的。当你定义委托时，必须提供它所代表的方法的完整签名和返回类型细节。

> 注释 理解委托的一个好方法是，将委托视为为方法签名和返回类型命名的东西。

假设你想定义一个名为 TwoLongsOp 的委托，它将代表一个接受两个 long 作为参数并返回 double 的方法。你可以这样做：

```
delegate double TwoLongsOp( double first, long second );
```

或者，若要定义一个代表不接受参数并返回 string 的方法的委托，你可以这样写：

```
delegate string GetString();
```

该语法与方法定义类似，区别在于没有方法体，并且定义前加上了关键字 delegate。因为你在这里基本上是在定义一个新类，所以可以在定义类的任何位置定义委托——也就是说，可以在另一个类内部、任何类之外，或在命名空间中作为顶级对象定义。根据你希望定义的可见性以及委托的作用域，可以将任何常规访问修饰符应用于委托定义——public、private、protected 等等：

> 注释 当我们将定义委托描述为定义新类时，我们是认真的。委托被实现为派生自 System.MulticastDelegate 类的类，而该类又派生自基类 System.Delegate。C# 编译器了解这个类，并使用其委托语法来隐藏该类操作的细节。这是 C# 与基类协同工作以使编程尽可能简单的又一个好例子。

```
public delegate string GetAString();
```

定义委托后，你可以创建其实例，以便用它来存储关于特定方法的详细信息。

> 注释 这里存在一个不幸的术语问题。在谈论类时，有两个不同的术语——class，表示更广泛的定义；object，表示类的实例。不幸的是，对于委托只有一个术语；delegate 既可以指类，也可以指对象。当你创建委托实例时，所创建的东西也被称为委托。你需要注意上下文，以了解在谈论委托时使用的是哪种含义。

## 使用委托

以下代码片段演示了委托的使用。这是一种相当啰嗦的在 int 上调用 ToString 方法的方式（代码文件 GetAStringDemo/Program.cs）：

```
private delegate string GetAString();

static void Main()
{
    int x = 60;
    GetAString firstStringMethod = new GetAString(x.ToString);
    Console.WriteLine("String is {0}", firstStringMethod());
    // With firstStringMethod initialized to x.ToString(),
    // the above statement is equivalent to saying
    // Console.WriteLine("String is {0}", x.ToString());
}
```

这实例化了一个 GetAString 类型的委托，并将其初始化为引用整数变量 x 的 ToString 方法。在 C# 中，委托在语法上始终采用一个一参数构造函数，该参数是委托所引用的方法。该方法必须与最初定义委托时的签名匹配。在这种情况下，如果你尝试用一个不接受任何参数并返回 string 的方法来初始化变量 firstStringMethod，则会得到编译错误。请注意，因为 int.ToString 是一个实例方法（与静态方法相对），你需要指定实例（x）以及方法名才能正确初始化委托。

下一行实际使用委托来显示字符串。在任何代码中，提供委托实例的名称，后跟包含任何参数的括号，其效果与调用委托所包装的方法完全相同。因此，在前面的代码片段中，Console.WriteLine 语句与被注释掉的行完全等效。

实际上，向委托实例提供括号与调用委托类的 Invoke 方法相同。因为 firstStringMethod 是委托类型的变量，C# 编译器会将 firstStringMethod 替换为 firstStringMethod.Invoke：

```
firstStringMethod();
firstStringMethod.Invoke();
```

为了减少输入，在每个需要委托实例的地方，你可以直接传递地址的名称。这被称为委托推断。只要编译器能够将委托实例解析为特定类型，此 C# 功能即可工作。该示例使用委托 GetAString 的新实例初始化了类型为 GetAString 的变量 firstStringMethod：

```
GetAString firstStringMethod = new GetAString(x.ToString);
```

你可以直接将带有变量 x 的方法名传递给变量 firstStringMethod，写出相同的内容：

```
GetAString firstStringMethod = x.ToString;
```

C# 编译器生成的代码是相同的。编译器检测到 firstStringMethod 需要委托类型，因此它创建委托类型 GetAString 的实例，并将对象 x 的方法地址传递给构造函数。

> 注释 请注意，你不能将 x.ToString() 这样的带括号的方法名传递给委托变量。这将是对方法的调用。x.ToString() 的调用返回一个 string 对象，无法赋值给委托变量。你只能将方法的地址赋值给委托变量。

委托推断可以在任何需要委托实例的地方使用。委托推断也可以与事件一起使用，因为事件基于委托（你将在本章后面看到）。

委托的一个特点是，它们是类型安全的，以确保被调用方法的签名正确。然而，有趣的是，它们不关心方法被调用的对象类型，甚至不关心该方法是静态方法还是实例方法。

> 注释 给定委托的实例可以引用任何类型的任何对象上的任何实例或静态方法，前提是该方法的签名与委托的签名匹配。

为了演示这一点，以下示例扩展了前面的代码片段，以便使用 firstStringMethod 委托在另一个对象上调用几个其他方法——一个实例方法和一个静态方法。为此，你使用 Currency 结构。Currency 结构有其自己的 ToString 重载和一个具有相同签名的静态方法 GetCurrencyUnit。这样，同一个委托变量可以用于调用这些方法（代码文件 GetAStringDemo/Currency.cs）：

```
struct Currency
{
   public uint Dollars;
   public ushort Cents;

   public Currency(uint dollars, ushort cents)
   {
      this.Dollars = dollars;
      this.Cents = cents;
   }

   public override string ToString()
   {
      return string.Format("${0}.{1,2:00}", Dollars, Cents);
   }
}
```


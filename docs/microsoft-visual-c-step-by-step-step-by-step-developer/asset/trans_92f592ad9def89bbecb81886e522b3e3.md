
class Horse : Mammal
{
    ...
}

class Whale : Mammal
{
    ...
}
...
Horse myHorse = new Horse(...);
Whale myWhale = myHorse; // error - different types

但是，只要所使用的类型是继承层次结构中更高层的类，就可以使用不同类型的变量来引用对象。因此，以下语句是合法的：

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse; // legal, Mammal is the base class of Horse
```

从逻辑上思考，所有的马都是哺乳动物，因此可以安全地将类型为 Horse 的对象赋值给类型为 Mammal 的变量。继承层次结构意味着，你可以将 Horse 对象简单地视为一种特殊的 Mammal 对象；它拥有 Mammal 对象的所有内容，再加上你在 Horse 类中添加的任何方法和字段所定义的少量额外内容。你也可以让 Mammal 变量引用 Whale 对象。

但是，有一个重大限制：当使用 Mammal 变量引用 Horse 或 Whale 对象时，只能访问由 Mammal 类定义的方法和字段。Horse 或 Whale 类定义的任何其他方法都不通过 Mammal 类可见。

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse;
myMammal.Breathe(); // OK - Breathe is part of the Mammal class
myMammal.Trot(); // error - Trot is not part of the Mammal class
```

> 注意 前面的讨论解释了为什么你可以将几乎任何内容赋值给对象变量。请记住，object 是 System.Object 的别名，所有类都直接或间接地继承自 System.Object。

请注意，相反的情况并不成立。你不能毫无保留地将 Mammal 对象赋值给 Horse 变量：

```
Mammal myMammal = new Mammal(...);
Horse myHorse = myMammal; // error
```

这看起来像是一个奇怪的限制，但请记住，并非所有 Mammal 对象都是 Horse 对象。有些可能是 Whale 对象。只要你先检查 Mammal 对象确实是 Horse 对象，就可以将 Mammal 对象赋值给 Horse 对象，方法是使用 as 或 is 运算符，或者使用强制转换。（第 7 章“创建和管理类和对象”讨论了 is 和 as 运算符以及强制转换。）

接下来的代码示例使用 as 运算符来检查 myMammal 是否引用 Horse 对象，如果是，则对 myHorseAgain 的赋值会导致 myHorseAgain 引用同一个 Horse 对象。如果 myMammal 引用 Mammal 类中的其他类型的对象，则 as 运算符返回 null：

```
Horse myHorse = new Horse(...);
Mammal myMammal = myHorse; // myMammal refers to a Horse
...
Horse myHorseAgain = myMammal as Horse; // OK - myMammal was a Horse
...
Whale myWhale = new Whale(...);
myMammal = myWhale;
...
myHorseAgain = myMammal as Horse; // returns null - myMammal was a Whale
```

## 声明新方法

在计算机编程领域，最困难的任务之一是为标识符构思独特且有意义的名称。如果你正在为一个类定义方法，而该类是继承层次结构的一部分，迟早你会尝试重用层次结构中更高层某个类已经使用的名称。如果基类和派生类恰好声明了两个具有相同签名的方法，编译应用程序时你会收到一条警告。

> 注意 方法签名是指方法的名称及其参数的数量和类型，但不包括返回类型。两个名称相同且接受相同参数列表的方法具有相同的签名，即使它们返回的类型不同。

派生类中的方法会掩盖（或隐藏）基类中具有相同签名的方法。例如，如果你编译以下代码，编译器会生成一条警告消息，告知你 Horse.Talk 隐藏了继承的方法 Mammal.Talk：

```
class Mammal
{
...
public void Talk() // assume that all mammals can talk
{
... 
}
}

class Horse : Mammal
{
...
public void Talk() // horses talk in a different way from other mammals!
{
... 
}
}
```

虽然你的代码可以编译和运行，但你应该认真对待此警告。如果另一个类从 Horse 派生并调用 Talk 方法，它可能期望调用 Mammal 类中实现的方法。但是，Horse 类中的 Talk 方法隐藏了 Mammal 类中的 Talk 方法，因此会改为调用 Horse.Talk 方法。

大多数情况下，这种巧合最多只是造成混淆，你应该考虑重命名方法以避免冲突。但是，如果你确定希望两个方法具有相同的签名，从而隐藏 Mammal.Talk 方法，可以通过使用 new 关键字来禁用警告，如下所示：

```
class Mammal
{
    ...
    public void Talk()
    {
        ...
    }
}
```

```
class Horse : Mammal
{
    ...
    new public void Talk()
    {
        ...
    }
}
```

像这样使用 new 关键字并不会改变两个方法完全无关且仍然存在隐藏这一事实。它只是关闭了警告。实际上，new 关键字的意思是：“我知道我在做什么，所以不要再显示这些警告了。”

## 声明虚方法

有时，你确实想要隐藏基类中方法的实现方式。例如，考虑 System.Object 中的 ToString 方法。ToString 的目的是将对象转换为其字符串表示形式。由于此方法非常有用，它是 System.Object 类的成员，从而自动为所有类提供一个 ToString 方法。但是，System.Object 实现的 ToString 版本如何知道如何将派生类的实例转换为字符串呢？派生类可能包含任意数量的字段，这些字段具有有趣的值，应该成为字符串的一部分。答案是，System.Object 中的 ToString 实现实际上有点简单。它所能做的全部就是将对象转换为包含其类型名称的字符串，例如“Mammal”或“Horse”。归根结底，这并不十分有用。那么，为什么要提供一个如此无用的方法呢？回答这个第二个问题需要仔细思考。

显然，ToString 在概念上是个好主意，所有类都应该提供一个可用于将对象转换为字符串以供显示或调试的方法。只是其实现需要关注。事实上，你不应该调用 System.Object 定义的 ToString 方法；它只是一个占位符。相反，你可能会发现，在定义的每个类中提供自己的 ToString 版本，覆盖 System.Object 中的默认实现更有用。System.Object 中的版本仅作为安全网存在，以防某个类没有实现或不需要其自己的特定版本的 ToString 方法。

> 注意 你应该清楚覆盖方法和隐藏方法之间的区别。覆盖方法是为同一方法提供不同实现的机制；这些方法都是相关的，因为它们旨在执行相同的任务，但以类特定的方式。隐藏方法是用另一个方法替换一个方法的手段；这些方法通常无关，可能执行完全不同的任务。覆盖方法是一个有用的编程概念；隐藏方法通常是一个错误。

一个旨在被覆盖的方法称为虚方法。你可以使用 virtual 关键字将方法标记为虚方法。例如，System.Object 类中的 ToString 方法定义如下：

```
namespace System
{
    class Object
    {
        public virtual string ToString()
        {
            ...
        }
        ...
    }
    ...
}
```

> 注意 如果你有 Java 开发经验，应该注意 C# 方法默认不是虚方法。

## 声明覆盖方法

如果基类声明某个方法是虚方法，派生类可以使用 override 关键字声明该方法的另一个实现，如下所示：

```
class Horse : Mammal
{
    ...
    public override string ToString()
    {
        ...
    }
}
```

派生类中方法的新实现可以使用 base 关键字调用基类中方法的原始实现，如下所示：

```
public override string ToString()
{
    string temp = base.ToString();
    ...
}
```

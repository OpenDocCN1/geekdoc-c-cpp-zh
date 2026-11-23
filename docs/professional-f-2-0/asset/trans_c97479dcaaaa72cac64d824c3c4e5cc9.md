

当然，类型不必是编译器推断的唯一事物；因为 public 是方法、构造函数和属性最常见的访问修饰符，而 private 是字段最常见的访问修饰符，让这些成为推断的默认值。

```
// This is not legal C# 3.0
class Person
{
    Person(firstName, lastName, age : int)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }
    FirstName ( get; set; )
    LastName ( get; set; )
    Age ( get; set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

在语法受到审视时，构造函数语法有点奇怪——为什么重复类型名称是必要的？而且，因为大多数类型都有一个主构造函数，所有其他构造函数（如果有多个构造函数的话）都会委托给它，那么该构造函数在类型声明中应该占据更突出的位置：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    FirstName ( get; set; )
    LastName ( get; set; )
    Age ( get; set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

问题是，构造函数体现在缺失，构造函数参数到相应属性的赋值也丢失了，除非以某种方式类的主体可以充当构造函数的主体，并且属性声明知道如何与这些参数“对齐”：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    FirstName ( get { firstName } set; )
    LastName ( get { lastName } set; )
    Age ( get { age } set; )
    FullName ( )
    get ( return FirstName + " " + LastName; )
}
```

不幸的是，语法变得难以解析，特别是当构造函数体现在隐式地“在”类内部时。它将难以知道什么表示类的成员，什么表示构造函数体内的局部变量。即使编译器能做到，程序员可能也做不到，因此明确声明什么是成员、什么不是成员将很有帮助。

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName { get { firstName } set; }
    member LastName { get { lastName } set; }
    member Age { get { age } set; }
    member FullName {
        get { return FirstName + " " + LastName; }
    }
}
```

如果编译器要推断属性，就让它推断默认属性实现，即针对字段背景的 get/set 对，并赋予其第一个值：

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    member Age = age;
    member FullName = FirstName + " " + LastName;
}
```

## 当然，方法也会有类似的推断处理：

```csharp
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    member Age = age;
    member FullName = FirstName + " " + LastName;
    override ToString() {
        return String.Format("{0} {1} {2}",
            FirstName, LastName, Age);
    }
}
```

语言范围的类型推断证明是一件相当有益的事情。幸运的是，编译器仍然完全了解这些构造的类型，因此静态类型安全仍然可行。但是，如果这个编译器要继续减轻程序员的负担，那么某种设施来解决并发安全编程的负担是必要的。

除此之外，语言可以开始使早期 C# 操作中的显式“泛型”声明变得不那么必要，因为现在编译器将有能力推断参数的实际类型，并随之推断它们作为泛型类型参数：

```
var swap = delegate (l, z) {
    var temp = r; r = l; l = temp;
};
```

在这里，编译器可以推断 l 和 z 是相同的类型，但该实际类型完全无关紧要，因为任何类型（类或结构体，用户定义或 BCL）都可以满足 l 和 z 的推断类型参数。

这将使早期关于柯里化的大量代码变得容易写和理解得多。

## 不可变性

正如一个老笑话所说，一个人走进医生的办公室说：“医生，我每次这么做都疼”，然后用拇指戳自己的眼睛。医生毫不迟疑地说：“好吧，别这么做，你就会没事了。”并发专家长期有一个类似的笑话：如果在程序每次更改状态时编写锁定代码很痛苦，那就不要更改状态，你就会没事了。毕竟，如果变量从不更改其状态，那么就不可能进行更新操作，因此围绕这些更新的锁定代码也是不必要的。

尽管完全不可变变量状态（也称为“纯函数式语言”）的支持者继续对那些偏爱部分可变变量状态（即“非纯语言”）优点的人进行喧嚣且详尽的争论，但 .NET 生态系统中太多系统和库依赖于在运行程序中更改变量状态的能力，以至于无法完全放弃可变状态的想法。话虽如此，.NET 程序中的许多对象在初始化时仍然是不可变的，许多其他类型也可以在很少关注或更改其用法的情况下做到这一点：

```
Person talbott = new Person("Talbott", "Crowell", 29);
Person olderTalbott = new Person(talbott.FirstName,
    talbott.LastName, talbott.Age + 1);
```

然而，强制执行这一点要求编写类类型的开发人员确保无法修改这些实例的内容。这意味着字段必须标记为只读，并且属性只有“get”处理程序。

然而，如果假设大多数对象在创建后将保持不变，那么与其假设对象默认应为可变的，不如语言做出相反的假设，并要求使用关键字来指示可变性。

多亏了推断的强大功能，程序员不再需要为代码如何投影到底层 CLR 的低级物理细节而烦恼。此外，也许令人惊讶的是，之前的语法都不需要更改——编译器只是选择以不同的方式生成代码，即默认不可变而不是可变。

当然，现在情况已经反过来了，如果程序员确实想要修改对象内部的能力，程序员必须明确标记类中需要可变的部分：

```
// This is not legal C# 3.0
class Person(firstName, lastName, age : int)
{
    member FirstName = firstName;
    member LastName = lastName;
    mutable member Age = age;
    member FullName = FirstName + " " + LastName;
    override ToString() {
        return String.Format("{0} {1} {2}",
            FirstName, LastName, Age);
    }
}
```

这不足以使多线程执行的世界安全，但它将减少编写线程安全代码所需的思考量。

## 表达式，而非语句

虽然语言语法和语义仍在讨论中，但传统命令式语言中的一个不一致之处呈现出来，可能予以纠正：命令式语言中的某些构造是表达式，产生一个结果值，而其他构造是语句，根本不产生任何值。在某些语言中，特别是那些源自 C++ 语系分支的语言中，终极的不一致呈现出来：两个几乎做同一件事的不同语言构造，除了一个是语句而另一个是表达式之外：

```
var anotherResult = false;
if (x == 2)
    anotherResult = true;
else
    anotherResult = false;
var yetAnotherResult = (x == 2) ? true : false;
```

这种不一致令人恼火。特别是当它可以应用于各种其他构造时——为什么 switch/case 没有类似的表达式构造？

```
var thirdResult =
switch (x)
{
    case 0: "empty"; break;
    case 1: "one"; break;
    case 2: "two"; break;
    default: "many"; break;
};
```


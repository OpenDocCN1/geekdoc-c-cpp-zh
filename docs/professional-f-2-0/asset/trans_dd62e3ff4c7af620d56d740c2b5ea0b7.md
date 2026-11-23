

with get(id) =
    match id with
    | 1 -> "Ba-dump*"
    | 2 -> "Growl!"
    | 3 -> "Chomp chomp swallow"
    | 4 -> "Crackle crackle"
    | _ -> "*"

请注意，对于任何给定的索引器属性（无论是否命名），其 get/set 子句必须为任何给定定义指定匹配的参数列表；换句话说，get 子句的参数列表必须与 set 子句的参数列表匹配。

## 方法

从概念上讲，方法与函数（参见第 13 章）并无太大区别，因为两者都模拟某种行为，并且经常可以互换。作为工作定义，我们将“作为类一部分定义的行为”定义为方法，将“在类外部定义的行为”定义为函数，尽管这些定义并非绝对。不过，为了充分披露，请注意，尽管函数和方法在概念上相似——两者都模拟行为，两者都接受若干参数并产生一个值，等等——F# 语言有时确实将两者视为截然不同的实体，因此虽然两者经常可以互换，但并非总是如此，而且函数能做而方法不能做的事情有很多，反之亦然。

类上方法的定义可以采用两种形式：如果方法仅用于内部定义，可以通过 let 绑定引入；而如果方法旨在作为公共定义，则通常通过成员定义来实现。

定义成员方法与定义属性并无显著区别，只不过方法的参数在方法名称后立即以括号中的参数列表形式捕获，这与 C# 中看到的风格类似：

![](img/1a8325e3442402ea66a50047eacf6e46_143_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

调用方法与任何其他 .NET 语言非常相似，使用对象引用、方法的点限定名称以及要作为参数传递给方法的值列表：

```
p1.Greet(p2, "Howdy!")
```

方法参数列表中的参数可以推断，也可以通过类型注释显式指定，或者两者混合，如所示。方法的返回类型从方法体中定义的最后一个表达式推断得出，无需声明显式返回类型。

![](img/1a8325e3442402ea66a50047eacf6e46_144_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

到目前为止，方法与它们的 C# 表亲并无太大区别。

然而，方法也可以采用 F# 所称的“柯里化”形式编写（因为这种格式看起来就像我们在第 13 章讨论柯里化函数时的样子），其中方法后的参数可以在方法名称后列出，无需括号：

![](img/1a8325e3442402ea66a50047eacf6e46_144_1.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.CurriedGreet target message =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, target)
```

这种形式仅在参数被推断时才被接受；使用这种风格时，不能存在类型描述符。从风格上讲，许多 F# 方法都采用这种方式编写，尤其是因为这样做时，方法可以像函数一样被柯里化，而使用带括号的风格则需要完整的参数集（标记为可选的参数除外）。

由于 F# 元组与 C# 方法之间的语法相似，重要的是要指出，这两个方法是合法的重载，因为它们代表两个完全不同的方法签名：

```
member p.Greet(target : Person, message) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
// ...
member p.Greet(target : Person, message : string) =
    System.Console.WriteLine("{0} says {1} to {2}",
        p.FullName, message, target.FullName)
```

第一个是接受单个参数（即一个双参数元组（Person * string））的方法。第二个是接受两个参数（一个是 Person，另一个是 string）的方法。在大多数直接调用情况下，F# 可以静默“转换”或接受任一语法，但重要的是要意识到两者不同：只有第一种形式会被柯里化，而第二种形式将支持方法重载（因为元组参数的类型不同）。因此，在单个类中混合使用这两种风格是极不推荐的。

> 上面的段落略具误导性。虽然 F# 语言允许开发者定义同时使用柯里化和元组参数的重载方法，但调用它们则是另一回事。尝试编写 p1.Greet(p2)（假设 p1 和 p2 是 Person 对象）会导致编译器禁止该调用，并指出“此方法的一个或多个重载具有柯里化参数。请考虑重新设计这些成员以采用元组形式的参数。”因此，再次强调，虽然基于柯里化与元组风格参数进行重载在理论上是可能的，但这确实是极其不推荐的。

## 重载方法

与其他 .NET 语言一样，F# 环境支持重载方法：名称相同，但签名在参数数量（即方法的 arity）、参数类型或两者上有所不同的方法：

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
```

代码片段 Class.fs

与 C# 或 Visual Basic 一样，F# 不允许基于返回类型进行重载——重载方法的参数列表必须以某种方式不同，以便根据方法调用中传递的参数选择正确的方法。此外，F# 在处理重载方法和柯里化风格方法时极其困难；因此，作为一般规则，对于给定的方法名称，应选择柯里化风格或重载风格，但不能两者兼用。

因为 F# 不会像 C# 或 Visual Basic 那样进行那么多隐式转换（例如自动将 int 扩展为 float 或 double），所以希望避免进行显式扩展转换的 F# 开发者会发现重载方法很有用。然而，总体而言，目前社区 F# 代码中创建的重载方法不如 C# 或 Visual Basic 代码中那么多，因此新 F# 开发者在创建大量重载方法时应谨慎行事。

## 命名参数

在调用时，F# 允许使用命名参数以无序方式指定方法参数，这与 Visual Basic 支持的方式类似，适用于那些参数调用顺序难以记忆的方法：

![](img/1a8325e3442402ea66a50047eacf6e46_146_0.png)

```
[<Class>]
type Person(fn : string, ln : string, a : int) =
    let mutable age = a
    let fullName = fn + " " + ln
    member p.FullName with get() = fullName
    member p.Greet(otherPerson : Person, message) =
        System.Console.WriteLine("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.Greet(otherPerson : Person) =
        System.Console.WriteLine("{0} says 'Howdy!' to {1}",
            p.FullName, otherPerson.FullName)
    member p.CreateGreeting(otherPerson : Person, message) =
        System.String.Format("{0} says {1} to {2}",
            p.FullName, message, otherPerson.FullName)
    member p.WhoWhatWhereWhenWhy(what,
        where,
        whenn : System.DateTime,
        why) =
        System.String.Format("({0} is doing {1} at {2} on {3} " +
            "because {4})",
            p.FullName, what, where, whenn, why)
```

代码片段 Class.fs


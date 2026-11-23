

我们可以通过在派生定义的开头引用该基类型来定义一个从该基类型继承的新类型：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member p.Subject = sub
    member p.School = sch
```

这在派生类型和基类型之间建立了 IS-A 关系，因此基类型上定义的任何成员在派生类型中也可访问，此外还可以访问派生类型上定义的成员，如预期所示：

```fsharp
let s = new Student("Ted", "Pattison", 50, "Beer",
    "DeveloperMentor")
System.Console.WriteLine("{0} {1} attends {2} and studies {3}",
    s.FirstName, s.LastName, s.School, s.Subject)
```

默认情况下，与任何在 .NET 框架之上运行的语言一样，如果类没有显式定义继承关系，则它继承自终极基类 System.Object。这意味着 F# 中的每个类型，就像在 C# 或 Visual Basic 中定义的每个类型一样，最终都会扩展该核心基类，要么直接，要么通过其父类型间接扩展。

任何从基类型派生的类型都可以在期望基类型的地方传递，这构成了经典面向对象多态的基础。通常，F# 类型推断会使其不如在其他面向对象语言中看到的那么明显，但类型描述符可以使这种关系变得明显：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

将 Student 传递给期望的 Person 按预期工作：

```fsharp
let s = new Student("Ted", "Pattison", 50, "Beer",
    "DeveloperMentor")
let p = new Person("Ted", "Neward", 38)
p.Greet(s)
```

请注意，如前所述，基类型很容易是在 C# 或 Visual Basic 中定义的，而派生类型在 F# 中，或者反之。几乎没有限制，继承可以在 CLR 上跨语言边界自由运作。

## 字段和构造函数

通常，派生类型不仅引入新方法和属性，还引入要存储在对象实例中的新数据元素。在 F# 中，因为数据元素通常通过主构造函数引入，所以在派生类型上引入新数据元素的语法非常简单，如下所示：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member p.Subject = sub
    member p.School = sch
```

代码片段 Inheritance.fs

就像基类中的主构造函数会悄悄引入字段来保存这些构造函数值，以贯穿对象实例的整个生命周期一样，派生类中的主构造函数也会引入字段。但是，对于通过 inherit 子句传递给基类构造函数的那些数据元素，F# 编译器足够智能，不会重复引入相同的字段；换句话说，在前面的示例中，F# 编译器知道前三个参数是用于基类的，因此 Student 类型中定义了两个字段，而不是五个。

但是，如果派生类型引用了构造函数中定义的任何参数，情况就不同了：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member s.FullName = fn + " " + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

代码片段 Inheritance.fs

在这里，因为主构造函数中定义的数据元素在派生类的定义中被直接引用，F# 编译器会在派生类中创建一个新字段来保存该数据。这意味着数据现在被复制了一次——一次在对象基部分的字段中，一次在对象派生部分的字段中。

为避免这种情况，派生类可以使用基类上定义的属性：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person(fn, ln, a)
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

这还会产生良好的副作用，即确保调用属性-get 子句中定义的字段周围的任何额外逻辑，例如任何计算、惰性解析或缓存行为。

与 .NET 中的任何继承关系一样，派生类必须调用基类构造函数，但任何此类构造函数都可以使用：

```fsharp
[<Class>]
type Person(fn, ln, a) =
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
```

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

当然，派生类型可以自由定义主构造函数之外的自己的构造函数，委托给派生类型的主构造函数（然后再推迟到基类型构造函数，以此类推，沿着继承链向上）：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    new() = Student("", "", 0, "", "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    member s.FormalName = s.FirstName + " of " + sch
    member s.Subject = sub
    member s.School = sch
```

如果派生类型想要任何私有 let 绑定或 do 表达式，它们出现在 inherit 子句之后，但在任何成员声明之前：

```fsharp
[<Class>]
type Student(fn, ln, a, sub, sch) =
    inherit Person()
    let y = 0.0
    do System.Console.WriteLine("Whoo-hoo! College!")
    new() = Student("", "", 0, "", "")
    new(fn, ln, a) = Student(fn, ln, a, "", "")
    member s.FormalName = s.FirstName + " " + s.LastName
    member s.School = sch
```

如果派生类型提供主构造函数，则派生类型构造函数无法直接调用基类型构造函数——所有调用都必须通过派生类型上的主构造函数进行，然后再推迟到所选的基构造函数。

但是，在派生类型缺少或省略主构造函数的情况下，派生类型必须在其自己的构造函数中指定要调用哪个基类型构造函数：

![](img/1a8325e3442402ea66a50047eacf6e46_167_0.png)

```fsharp
[<Class>]
type Person2 =
    val firstName : string
    val lastName : string
    val age : int32
    new(fn, ln, a) = ( {FirstName=fn; lastName=ln; age=a} )
    new() = ( {FirstName = ""; lastName = ""; age = 0} )
    member p.FirstName = p.firstName
    member p.LastName = p.lastName
    member p.Age = p.age
```

```fsharp
[<Class>]
type Student2 =
    inherit Person2
    val subject : string
    val school : string
    new(fn, ln, a, subj, sch) =
        ( inherit Person2(fn, ln, a) ; subject = subj; school = sch )
    new() =
        ( inherit Person2() ; subject = "" ; school = "" )
    member s.Subject = s.subject
    member s.School = s.school
```

请注意，基类型中是否存在主构造函数对派生类型没有影响：

![](img/1a8325e3442402ea66a50047eacf6e46_167_1.png)

```fsharp
[<Class>]
type Person2(fn, ln, a) =
    let firstName = fn
    let lastName = ln
    let age = a
    new() = Person2("", "", 0)
    member p.FirstName = firstName
    member p.LastName = lastName
    member p.Age = age
```

但是，考虑到主构造函数的普遍性和实用性，F# 开发者不太可能经常看到这种形式被使用。

## 重写

如前所述，当类型从基类型继承时，它会继承该基类型的所有行为。例如，F# 中定义的每个类型都会自动从 `System.Object` 基类型继承 `ToString()` 方法（以及其他方法），因为 .NET 生态系统中的每个类最终都继承自 `System.Object`。但是，`ToString()` 的默认行为对大多数类型来说不尽如人意，因为它通常只是打印出类型名称：

```fsharp
let p = new Person("Ken", "Sipe", 40)
let p_str = p.ToString()
System.Console.WriteLine(p_str)
// prints "Inheritance+Person"
```

这种行为虽然无需我们额外工作就能获得，但还不够好，不值得保留。

幸运的是，大多数 C# 或 Visual Basic 开发者都知道，.NET 环境允许派生类通过在派生类型上定义相同的方法来重写（替换）基类型方法的行为，而 `F#` 也不例外：

![](img/1a8325e3442402ea66a50047eacf6e46_168_0.png)

```fsharp
[<Class>]
type Person(fn, ln, a) =
    new() = Person("", "", 0)
    member p.FirstName = fn
    member p.LastName = ln
    member p.Age = a
    member p.Greet(other : Person) =
        System.Console.WriteLine("Howdy, {0}, from {1}!",
            other.FirstName, p.FirstName)
    override p.ToString() =
        System.String.Format("Person: {0} {1} {2}",
            fn, ln, a)
```

试图重写基类型方法的方法与定义新方法成员之间的关键区别在于使用关键字 `override` 代替 `member`。编译器随后确保


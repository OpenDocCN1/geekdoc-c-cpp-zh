

直截了当地说，任何传统面向对象开发者会考虑使用组合模式（Composite pattern，来自 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 合著的《可复用面向对象软件的基础：面向对象设计模式》，也称为 GoF 书籍）的场景，大多可以用判别联合（discriminated union）来替换，并得到更小的代码库。

判别联合也让状态模式（State pattern，同样来自 GoF 书籍）的编码和实现变得简单：

```
type State =
  | New
  | Opened
  | Closed
member s.Open() =
  match s with
  | New => Opened
  | Opened => Opened
      failwith "Error to Open an Opened state"
  | Closed => Opened
member s.Close() =
  match s with
  | New =>
      failwith "Error to Close a New state"
  | Opened => Closed
  | Closed => Closed
```

同样，得益于 F# 编译器在模式匹配构造中能进行的编译器检查，如果向判别联合中添加了新状态，任何未能包含该新状态的模式匹配代码都会立即触发编译器错误。

## 结构体

结构体，在 .NET 术语中也称为“值类型”，并非传统意义上的对象。相反，值类型是旨在托管在其他对象内部，或足够简单以表示真实、可触摸值（如数字）的类型。所有 .NET 原始类型都是值类型——这是 .NET 团队的一个刻意设计决策，专门为了让 .NET 环境避免 Java 所具有的两极分化的类型系统，同时仍能避免完整对象所伴随的开销（例如垃圾回收）。

> 有关 .NET 值类型的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/34dy8tws(VS.71).aspx。

在 F# 中创建值类型时，type 关键字再次派上用场，如下所示，用于表示 2D 图表上笛卡尔点的值类型：

```
[<Struct>]
type Point =
  member this.X = 0
  member this.Y = 0
```

这里需要强调几点。首先，应用于类型声明的 F# 自定义特性 `Struct` 才是将其定义为 .NET 值类型的关键——如果省略它，该类型将被定义为一个完整的类，隐式继承自 `System.Object`（正如所有优秀的类所做的那样），而不是作为值类型隐式继承自 `System.ValueType` 并拥有必要的 CLR 支持来将其视为值类型（例如，当作为方法中的局部变量声明时，它存储在堆栈上，等等）。

其次，此类型有两个可用成员 `X` 和 `Y`，在此情况下，它们被定义为返回常量值 `0`。这些将被编译为值类型上的只读属性，F# 开发者无需进行任何额外工作——这支持 F# 的愿望，即让 .NET 开发者无需担心字段与属性等低级“物理”细节（在该等细节无关紧要时）。还要注意两个成员声明中的 `this` 前缀——这个自我标识符的作用与 C# 中的 this 或 Visual Basic 中的 `Me` 相同，只不过 `F#` 允许开发者选择该前缀的样式。因此，如果我们认为这样能让代码更易读，可以将前面的代码重写如下：

```
[<Struct>]
type Point =
    member pt.X = 0
    member p.Y = 0
```

重要的是要认识到，F# 编译器将自我标识符名称“限定”在成员声明本身，因此如果为不同成员使用不同的自我标识符名称有意义，大可放心这么做。（不过，你很难说服其他 F# 开发者这是个好主意。）来自 C# 背景的开发者建议继续使用 this 作为常见的自我标识符前缀，而来自 Visual Basic 背景的开发者建议继续使用 me。（来自 Perl 背景的开发者大概就无可救药了。）

使用 Point 值类型很简单：

```
let origin = new Point()
System.Console.WriteLine("Point = {0}, {1}", origin.X, origin.Y)
```

然而，目前的 Point 并不是一个有用的值类型，因为它在构造时缺乏设置图表 X 和 Y 坐标值的方法。通常，这是通过构造函数完成的：

```
[<Struct>]
type Point(x : int, y : int) =
    member pt.X = x
    member pt.Y = y
```

现在，事情开始与其他 .NET 语言真正分道扬镳；在此例中，“主构造函数”在类型名称旁内联声明，并接受两个参数，两者均为 32 位有符号整数值。请注意，这些参数随后在各自的属性成员中被使用；默默地，F# 编译器已捕获构造函数的参数，并将值存储为同名字段（分别为 `x` 和 `y`），以便在类型中稍后使用。

使用带有新构造函数的 Point 类型很简单：

```
let notOrigin = new Point(12, 12)
System.Console.WriteLine("Point = {0}, {1}", notOrigin.X, notOrigin.Y)
```

请注意，因为这是一个值类型，且 CLR 要求如此，值类型始终会定义一个无参数构造函数：

```
let origin = new Point()
System.Console.WriteLine("Point = {0}, {1}", origin.X, origin.Y)
```

这有两个含义——这意味着每个创建的值类型都有一个无参数构造函数，无论我们是否定义过一个；同时也意味着我们无法定义自己的无参数构造函数，即使我们想要。（CLR 坚持要求值类型的无参数构造函数对值类型的全部内容执行零位模式初始化。如果我们能定义自己的无参数构造函数，该约束可能会被违反。）

迄今为止尝试使用 Point 类型的开发者会注意到，Point 类型是一个只读值；尝试更改 X 或 Y 的值会导致编译器错误。通常，这对值类型来说是更可取的，因为这不仅有助于强制实施一定程度的线程安全，而且坦率地说，这也很合理——我们不会改变数字 1 来保存新值，而是以某种方式操作它并存储那个新值：

```
let newPoint = new Point(notOrigin.X - 6, notOrigin.Y - 6)
System.Console.WriteLine("Point = {0}, {1}", newPoint.X, newPoint.Y)
```

然而，有时 .NET 开发者坚持要求值类型必须具有可变语义，F# 通过使用 mutable 修饰符支持这一点：

```
[<Struct>]
type MutPoint =
    val mutable X : int
    val mutable Y : int
```

然而，这样做意味着值类型不能有自定义构造函数。F# 还会通过强制开发者在构建可变 Point 实例时使用 mutable 关键字，以及要求使用不同的语法来执行破坏性更新（C# 和 Visual Basic 开发者称之为“赋值”）以设置值类型 X 和 Y 成员的值，来惩罚偏好可变性的开发者：

```
let mutable mutPt = new MutPoint()
mutPt.X <- 10
mutPt.Y <- 10
System.Console.WriteLine("Point = {0}, {1}",
    mutPt.X, mutPt.Y)
```

请注意，使用这种形式时，F# 编译器生成的代码会大不相同——x 和 y 成员现在将生成为公共可访问的字段，而不是读/写属性。（将 x 和 y 显式定义为读/写属性的语法在第 8 章中给出。）

这一切旨在帮助 F# 开发者“默认”使用不可变对象和类型，如第 14 章中更详细所述，同时仍允许访问 .NET 中“旧式”的做法。一般来说，初学者 F# 开发者最好尽早尽可能地采用不可变方法。

顺便说一句，从技术上讲，我们之前关于自定义特性 `[<Struct>]` 使此类型声明成为值类型的话并不完全准确；如果你选择，可以使用替代的 F# 语法：

```
type AnotherPoint(x : int, y : int) =
    struct
        member pt.X = x
        member pt.Y = y
    end
```

一些开发者可能认为这比带特性注解的版本更易读，而另一些人则更喜欢之前的语法。使用哪种在审美上更吸引人即可；不过，就撰写本文时而言，基于特性的版本似乎在 F# 开发者中更为广泛接受。

结构体可以在其上定义方法、属性、静态成员和其他成员类型，如第 8 章所述，不过一般来说，值类型应相对“轻量”，仅支持那些使使用值类型更加容易的操作。此外，虽然结构体不能从其他基类继承（这是底层 CLR 强制执行的限制），但它们可以重写基类中定义的方法；鉴于 F# 已经对 Equals() 和 GetHashCode() 做得不错，剩下唯一可重写的成员就是 ToString()，其语法在第 9 章中有描述。不过，作为预览，它出现在这里，并附带 Point 的完整定义：

```
[<Struct>]
type Point(x : int, y : int) =
    struct
        member pt.X = x
        member pt.Y = y
    override pt.ToString() =
        System.String.Format("({0},{1})", x, y)
```

### 值类型的隐式成员

经验丰富的 .NET 开发者可以回想，值类型有一些它从 System.Object 通过 System.ValueType 继承的成员；尽管我们将继承和重写方法的完整讨论推迟到第 9 章，但重要的是要注意，F# 创建的值类型遵循值类型的一般契约，并定义一个 Equals() 方法，该方法自动执行结构相等性比较：

```
let a = new Point(12, 12)
let b = new Point(12, 12)
System.Console.WriteLine("a = b? {0}",
    if (a = b) then "yes" else "no")
System.Console.WriteLine("a.Equals(b)? {0}",
    if (a.Equals(b)) then "yes" else "no")
```

由此可知，F# 也能像确定相等性一样轻松地确定不等性：

```
System.Console.WriteLine("a <> b? {0}",
    if (a <> b) then "yes" else "no")
```

不过，F# 还可以进行一些推断的关系性比较：

```
let c = new Point(6, 12)
let d = new Point(18, 12)
let e = new Point(12, 6)
let f = new Point(12, 18)
System.Console.WriteLine("a > c? {0}",


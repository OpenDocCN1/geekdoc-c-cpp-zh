

```
p.Age > 35
let isTed (p : Person) =
    p.FirstName = "Ted" && p.LastName = "Neward"
let isAaron (p : Person) =
    p.FirstName = "Aaron" && p.LastName = "Ericsson"
match p with
    | _ when isOld p || isTed p || isAaron p ->
        true
    | _ ->
        false
System.Console.WriteLine("(0) is an old fogey: (1)",
    p, isOldFogey p)
```

但应该指出，可以完全重写 match 以更有效地利用模式匹配，并将 when 的使用减少到最小情况：

```
let isOldFogey' (p : Person) =
    match p.Age, p.FirstName, p.LastName with
    | _, "Ted", "Neward" -> true
    | _, "Aaron", "Ericsson" -> true
    | a, _, _ when a > 35 -> true
    | _ -> false
System.Console.WriteLine("(0) is an old fogey: (1)",
    p, isOldFogey' p)
```

大多数情况下，当 F# 新手开发人员想要使用 when 子句时，应该多花一点时间看看是否有其他模式匹配结构可以实现相同的效果。

> 上述两个重构中使用的撇号和双撇号，源自数学中的“素”和“双素”，可能会让资深 C# 开发人员感到困惑（书中的一位审阅者也是如此）。虽然合法，但使用撇号可能会让 F# 新手难以理解语法，并且肯定会让其他 .NET 语言难以消费在名称中使用它的函数或成员。因此，F# 开发人员可能应该考虑将其使用限制在局部作用域的成员（代码的外部用户看不到）和临时重构中。

## 主动模式

如果对模式匹配有任何批评，那就是目前模式匹配至少局限于 F# 编译器理解的类型——这意味着像业务对象类型这样的复杂组合类型不符合条件。这在历史上意味着函数式语言避免了传统面向对象意义上的“抽象”，而是倾向于通过简单地将数据元素捆绑在一起并将其称为数据类型来实现“轻量级抽象”。

借助 F#，通过引入 *主动模式*，这一限制或多或少消失了。本质上，主动模式是可从模式匹配规则内部使用的函数，提供了迄今所描述的模式匹配之外的灵活性和可扩展性。

主动模式可以分为三种一般形式：单情况主动模式，用于在模式匹配中将一种数据类型转换为另一种；部分情况主动模式，在数据转换可能或很可能失败时有助于匹配；以及多情况主动模式，它可以获取输入数据并将其分解为几种不同的分组之一。

### 单情况

单情况主动模式在概念上最容易理解：它允许 F# 开发人员指定一个从模式匹配内部（而不是在匹配之前）调用的函数，以便对数据进行处理或转换。

例如，当开发人员开始习惯使用模式匹配时，很常见的是想要用它来处理各种多情况逻辑，例如我们想要确定文本是否匹配特定输入模式的情况。在 Web 应用程序中，可以想象开发人员想要确定文本字符串是否包含“危险”输入（例如某种形式的嵌入式 HTML 标签）的验证场景：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (inStr : string) =
    inStr.Contains "<script>"
System.Console.WriteLine("Does the text contain bad data? " +
    (contains inputData).ToString())
```

显然，实际实现会筛选远超 <script> 标签的内容，因此需要改进：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (archStr : string) (inStr : string) =
    inStr.Contains archStr
System.Console.WriteLine("Does the text contain bad data? " +
    (contains "<script>" inputData).ToString())
```

但使用此方法需要列出用户输入字符串中可能出现的所有“坏标签”，这会变得乏味：

```
let inputData = "This is some <script>alert( )</script> data"
let contains (inStr : string) =
    inStr.Contains archStr
let goodInput inStr =
    contains "<script>" inStr ||
    contains "<body>" inStr ||
    contains "<embed>" inStr ||
    contains "<applet>" inStr
System.Console.WriteLine("Does the text contain bad data? " +
    (goodInput inputData).ToString())
```

坦率地说，这正是模式匹配最初意图建模的事物，以避免编写此类代码。不幸的是，在模式匹配中尝试使用 contains() 会导致模式匹配对 contains() 调用的结果进行匹配，这并不完全是这里所需要的，特别是因为我们需要反复调用 contains()（每个潜在的“坏”输入调用一次）。

单情况主动模式登场了。通过定义主动模式——一个周围带有“香蕉夹”的函数——该函数可以作为模式匹配的一部分被调用，如下所示：

```
let (|Contains|) archStr (inStr : string) =
    inStr.Contains archStr
let isSafeHtml inputData =
    match inputData with
    | Contains "<script>" true -> false
    | Contains "<object>" true -> false
    | Contains "<embed>" true -> false
    | Contains "<applet>" true -> false
    | _ -> true
```

从这个角度看，主动模式似乎并没有节省太多时间或空间，但其逻辑等价物写出来后，将是一系列嵌套的“if”或模式匹配语句，逐个测试每种可能性，然后才最终得出结果。

传递给 Contains 模式函数的参数似乎与模式匹配内部的使用不完全匹配。这是因为第一个参数（Contains() 示例中的 archStr）来自匹配子句（<script>），而第二个参数（inStr）来自被匹配的值（inputData）。无论主动识别器（F# 语言用于 Contains() 函数的术语）有多少个参数，函数定义中的最后一个参数始终是被匹配的值。匹配子句末尾的 true 是实际测试——如果 Contains() 调用返回 true，它将与测试中的值（文本“true”）匹配，因此匹配子句成功。

### 部分情况

部分情况主动模式在很多方面是单情况主动模式的变体，因为它允许可能成功也可能不成功的匹配；换句话说，它能够将输入空间“分区”为一个或多个可能的变体。要理解这意味着什么，让我们回到之前的输入验证场景。如果我们能将正则表达式纳入其中，输入验证本身将变得更容易——换句话说，如果我们能将输入“分区”为要么匹配给定正则表达式，要么不匹配。为此，我们可以编写一个部分情况主动模式——再次使用“香蕉夹”表示法——来定义它：

```
let inputData = "This is some <script>alert()</script> data"
let (|Contains|_) pat inStr =
    let results =
        System.Text.RegularExpressions.Regex.Matches(inStr, pat)
    if results.Count > 0
    then Some [ for m in results -> m.Value ]
    else None
```

```
let matchStuff inputData =
    match inputData with
    | Contains "http://*/*" -> *Contains urls*
    | Contains "^[^@]+\\.[^@]+\\..*" -> *Contains emails*
    | Contains "<script>" -> *Found script*
    | Contains "<object>" -> *Found object*
    | _ -> Didn't find what we were looking for
System.Console.WriteLine(matchStuff inputData)
```

部分情况模式匹配的定义特征有两点；首先，函数名称中定义的“通配符”字符（如前面代码中的 (|Contains|_|)）旨在传达这样一个概念：这不一定总能产生成功的结果；其次，函数的返回值是 Option 类型，Some 返回结果（在我们的示例中我们忽略了它），而 None 表示匹配不成功。

请注意，我们可以有多个部分情况模式匹配；事实上，可以有尽可能多的来帮助完成匹配。因此，举一个不同的例子（借用第 8 章中定义的 Person 类），我们可以编写多个部分情况模式匹配结构，以便更轻松地使用 Reflection 查找类型的特定部分：

```
let AllBindingFlags =
    BindingFlags.NonPublic ||| BindingFlags.Public |||
    BindingFlags.Instance ||| BindingFlags.Static
let (|Field|_|) name (t : System.Type) =
    match t.GetFields(AllBindingFlags) with
    | fi :: _ when fi.Name = name -> Some fi
    | fi <> null then Some(fi) else None
let (|Method|_|) name (t : System.Type) =
    let fi = t.GetMethod(name, AllBindingFlags)
    if fi <> null then Some(fi) else None
let (|Property|_|) name (t : System.Type) =
    let fi = t.GetProperty(name, AllBindingFlags)
    if fi <> null then Some(fi) else None
let matchPerson =
    let message =
        match pt with
        | Property "FirstName" pi ->
            "Found property " + pi.ToString()
        | Property "LastName" pi ->
            "Found property " + pi.ToString()
        | _ -> "There's other stuff, but who cares?"
    System.Console.WriteLine(message)
```

> 请注意，此示例假设 System.Reflection 命名空间已按第 11 章所述打开。

与基于 Reflection 的示例可能暗示的，以及前面的语法似乎强调的相反，这段代码不会找到传入类型上的所有不同属性、字段和方法；相反，与模式匹配的情况一致，它找到第一个成功的匹配，并将其作为模式匹配表达式的结果返回。这意味着部分情况模式适合在从对象中提取其值之前找到特定元素（例如任何传入对象上的 FirstName 属性）：

```
let AllBindingFlags =
    BindingFlags.NonPublic ||| BindingFlags.Public |||
    BindingFlags.Instance ||| BindingFlags.Static
let (|Field|_|) name (inst : obj) =
    let fi = inst.GetType().GetField(name, AllBindingFlags)
    if fi <> null


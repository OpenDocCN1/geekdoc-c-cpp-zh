

某个委托，然后将它们添加到定义为接受其共享基础类型的泛型集合中。然后可以遍历此集合，依次将每个转换应用于前一个转换的结果。

这种方法的巨大好处在于，一系列操作可以在运行时动态定义。然而，这种方法有一个严重的限制。使用这种方法，每个转换都必须接受并返回相同的类型。类型的单一更改意味着处理类或委托无法添加到您的集合中。

另一种方法可能是像之前看到的管道那样执行操作。每个函数调用的结果直接传递给下一个，最终为您提供所需的结果。在面向对象语言中，这相当于对许多静态方法的结果进行链式调用。

使用这种方法，您解决了组合不同类型操作的问题。然而，由于每个管道步骤或静态方法调用都被编译到位且无法更改，您放弃了在运行时定义使用哪些操作的能力。

在 F# 中，您可以通过一种称为函数组合的功能同时拥有这两个特性。组合运算符允许您将任何两个具有兼容类型签名的函数组合成一个，而无需执行其中任何一个。除此之外，这还允许您在运行时构建大量数据转换函数集合，并使用许多不同的中间类型。

## 正向组合 (=>)

正向组合运算符接受两个函数并将它们组合成一个单一函数，其中左侧函数首先应用于输入，然后右侧函数应用于该结果。尽管概念简单，但此运算符可以深刻改变您的代码能做什么。

看看正向组合如何在正向管道示例中使用。

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.filter (fun p -> p.Population > 5000000)
    >> List.map (fun p -> p.Name.ToUpper());;

val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)

> findNamesOfPlacesOver5MilInUppercase places;

val it : string list = ["NEW YORK"; "TOKYO"]
```

深入了解实际组合，您会看到部分应用的 filter 和 map 函数被组合成一个单一函数，该函数以第一个函数的类型作为输入并返回第二个函数的类型。

```
> List.filter (fun p -> p.Population > 5000000);;

val it : (Place list -> Place list) = <fun:it@16-8>

> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@17-10>
```

```
> List.filter (fun p -> p.Population > 5000000)
>> List.map (fun p -> p.Name.ToUpper());;

val it : (Place list -> string list) = <fun:it@18-15>
```

尽管功能强大，但正向组合运算符实际上只是内部的一个简单函数。

```
> (>>);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:it@26-16>
```

正向组合运算符接受左侧类型为 `('a -> 'b)` 的一个函数和右侧类型为 `('b -> 'c)` 的另一个函数。然后它返回另一个函数 `('a -> 'c)`，该函数接受与第一个函数相同的类型，但返回与第二个函数相同的类型。

```
> let fc fun1 fun2 input = fun2 (fun1 input);;

val fc : ('a -> 'b) -> ('b -> 'c) -> 'a -> 'c
> (fc);;

val it : (('a -> 'b) -> ('b -> 'c) -> 'a -> 'c) = <fun:clo@28>
```

在内部，这两个函数通过简单地在彼此内部调用来组合。使用运算符时，参数函数被部分应用，但输入变量保持自由。这允许生成的函数在任何以后的时间以预期的输入类型进行调用。

## 反向组合 (<<)

反向组合运算符接受两个函数并将它们组合成一个单一函数，其中右侧函数首先应用于输入，然后左侧函数应用于该结果。正如您可能预料到的，这与正向组合完全相同，只是参数顺序相反。

看看如何使用反向组合运算符来制作与正向管道中显示的示例功能等效的示例。

```
> let findNamesOfPlacesOver5MilInUppercase =
    List.map (fun p: Place -> p.Name.ToUpper())
    << List.filter (fun p: Place -> p.Population > 5000000);;
val findNamesOfPlacesOver5MilInUppercase : (Place list -> string list)
> findNamesOfPlacesOver5MilInUppercase places;;
val it : string list = ["NEW YORK"; "TOKYO"]
```

部分应用的 filter 和 map 函数被一起组合。这与正向组合版本中的情况相同，只是参数顺序相反。然后将地点列表传递给此组合函数并返回结果。

正如您可能猜到的，反向组合运算符的签名与正向版本相同，只是参数顺序相反。

```
(<<);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:it@8>
```

与正向组合正好相反，左侧接受类型为 ('a -> 'b) 的左侧函数和类型为 ('c -> 'a) 的右侧函数。这些被组合成一个新函数，类型为 ('c -> 'b)，其中 'c 是右侧函数的输入类型，'b 是左侧函数的输出类型。

```
> let fb fun1 fun2 input = fun1 (fun2 input);;

val fb : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b
> (fb);;

val it : (('a -> 'b) -> ('c -> 'a) -> 'c -> 'b) = <fun:clo@9>
```

这与正向组合的方式完全相同。左侧和右侧的输入函数被部分应用到运算符的内部函数中，然后返回该函数。求值时，输入首先应用于右侧函数，然后将该结果应用于左侧函数。

## 应用管道和组合

构建数据管道时最需要牢记的是所涉及函数的输入和输出类型。当数据通过管道传入函数时，该数据必须具有该函数所期望的相同签名。同样，在组合两个函数时，第一个函数的输出类型必须与第二个函数的输入类型匹配。

如果您了解 C# 或 VB.NET 类型系统，这应该对您来说非常合乎逻辑。正如人们所说，方钉子塞不进圆孔里。然而，与其他 .NET 语言不同，F# 永远不会自动将您的数据转换为不同的类型。这甚至适用于用其他语言编写的类。类实例的向上转换和向下转换必须始终明确说明。此外，int 和 float 等不同的数值类型必须显式相互转换。在编写任何 F# 程序时牢记这一点都很有用，但在使用组合和管道时尤其重要。

## 从循环到管道

来自命令式编程世界，要从思考循环中的突变转变为思考函数管道中的转换，需要一定的视角转变。这种视角的转变在于关注您想在离散步骤中做什么，而不是如何一次性完成所有事情。

看看这个简单的示例，您正在尝试在几个度假胜地之间做决定。

```
type VacationLocation =
    { Name : string; Pop : int; Density : int; Nightlife : int }
let destinations =
    [ ( Name = "New York"; Pop = 9000000; Density = 27000; Nightlife = 9 )
      ( Name = "Munich"; Pop = 13000000; Density = 4300; Nightlife = 7 )
      ( Name = "Tokyo"; Pop = 13000000; Density = 15000; Nightlife = 3 )
      ( Name = "Rome"; Pop = 2700000; Density = 5500; Nightlife = 5 ) ]
let findVacationImperative data =
    let mutable outputList = [ ]
    for i = 1 to List.length data - 1 downto 0 do
        let current = data.[i]
        let size = current.Pop / current.Density
        if current.Nightlife >= 5 &&
            size > 200 &&
            current.Density <= 8000
        then
            outputList <- List.Cons(current.Name, outputList)
    outputList;
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_0.png)

代码片段 FindVacationImperative.fs

```
> findVacationImperative destinations;
val it : string list = ["Munich"; "Rome"]
```

在这个命令式版本中，数据集被传入，如果它通过一组谓词，则记录的名称值被添加到列表中。这里有很多事情您不需要去思考。首先，您需要显式构建和维护一个数据结构来存储数据。其次，程序流程必须通过反向循环和 if 语句显式控制。第三，所有这些逻辑都纠缠在一起，难以以有意义的方式提取。如果您只想找到满足某些条件的城市名称，为什么每个数据块的移动都必须显式说明？最终它变成了一团乱麻。

使用管道时，这个示例要清晰得多。要转换为管道，if 语句中的每个谓词都更改为 filter 语句。过滤后，我们使用 map 执行转换为仅城市名称。示例中的其他所有内容都可以丢弃。

```
let findVacationPipeline data =
    data
    |> List.filter (fun x -> x.Nightlife >= 5)
    |> List.filter (fun x -> x.Pop / x.Density >= 200)
```

![](img/1a8325e3442402ea66a50047eacf6e46_271_1.png)


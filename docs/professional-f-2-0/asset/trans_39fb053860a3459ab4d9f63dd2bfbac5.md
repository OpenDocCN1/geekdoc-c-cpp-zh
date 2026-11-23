
首先，考虑一个将文档分解为 Node 和 Leaf 元素的主动模式，展示文档的基本主动结构：

```
let (|Node|Leaf|) (node : #System.Xml.XmlNode) =
    if node.HasChildNodes then
        Node (node.Name, seq { for x in node.ChildNodes -> x })
    else
        Leaf (node.InnerText)
```

由于此主动模式的参数可以是 XmlNode 或其任何子类型，因此类型描述符前加了 '#' 前缀以指示子类型可用性（如第 9 章所述）。

在模式匹配语句中使用此模式匹配规则变得相对简单，使我们能够以漂亮的缩进形式打印任何 XML 文档的内容：

```
let printXmlNode =
    let rec printXmlNode indent node =
        match node with
        | Leaf (text) ->
            printfn "%s%s" indent text
        | Node (name, nodes) ->
            printfn "%s%s" indent name
            nodes |> Seq.iter (printXmlNode (indent + " "))
    printXmlNode "" node
```

正如所料，由于树结构非常适合通过树节点进行递归下降遍历，外部 printXml 函数由一个内部递归感知函数组成以执行实际工作，在下降过程中穿插一个 'indent' 字符串（仅由空白字符组成），以输出格式良好的文本到控制台。

当然，仅将叶子和节点分解本身并无用处，更有用的是将 <person> 元素及其子元素提取为 F# 中易于使用的结构。鉴于 <person> 元素的结构相对简单，最容易想象将数据提取为元组，具体为 string * string * int * seq<string> 元组类型，表示人的性别、姓名、年龄以及他们说的语言列表。通过主动模式提取此数据将如下所示：

```
let (|Node|Leaf|Person) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = System.Int32.Parse(node.Item("age").InnerText)
        let pLangNodes = node.Item("languages")
        let pLangs =
            seq { for l in pLangNodes.ChildNodes -> l.InnerText }
        Person (pName, pGender, pAge, pLangs)
    else if node.HasChildNodes then
        Node (node.Name, seq { for x in node.ChildNodes -> x })
    else
        Leaf (node.InnerText)
```

然后可以通过传统的模式匹配构造从 XML 中获取各个“部分”：

```
let printXml node =
    let rec printXmlIndent indent node =
        match node with
        | Person (n, g, a, ls) ->
            printfn "%sPerson: %s, %s, %d speaks %d langs" indent n g a (Seq.length ls)
        | Leaf (text) ->
            printfn "%s%s" indent text
        | Node (name, nodes) ->
            printfn "%s%s:" indent name
            nodes |> Seq.iter (printXmlIndent (indent + " "))
    printXmlIndent "" node
printXml xmlDoc
```

如果需要，可以从模式匹配和主动模式规则中删除 Leaf 子句，但 Node 子句必须保留，除非编写特定规则来匹配构成 XmlDocument 根 XmlNode 的 DocumentElement。一般来说，保留 Node 子句似乎是明智的，并配合一个强制递归下降更深入树中的匹配：

```
let (|Node|Person|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let pLangNodes = node.Item("languages")
        let plangs =
            seq { for l in pLangNodes.ChildNodes -> l.InnerText }
        Person (pName, pGender, pAge, plangs)
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
let printXml node =
    let rec printXmlIndent indent node =
        match node with
        | Person (n, g, a, ls) ->
            printfn "%sPerson: %s is %s, %d, and speaks %d languages" indent n g a (Seq.length ls)
        | Node (name, nodes) ->
            printfn "%s%s:" indent name
            nodes |> Seq.iter (printXmlIndent (indent + " "))
    printXmlIndent "" node
printXml xmlDoc
```

通常，仅在开发和调试期间才会打印到控制台——大多数时候，将数据作为元组序列或其他强类型对象从 XML 文档中提取出来更有用。这意味着重写模式匹配本身以返回元组序列：

![](img/1a8325e3442402ea66a50047eacf6e46_325_0.png)

```
let extract node =
    let rec extract node =
        match node with
        | Person (n, g, a, ls) ->
            Seq.singleton (n, g, a, ls)
        | Node (nodes) ->
            Seq.collect (fun n -> extract n) nodes
    extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

代码片段 XMLActivePatternDemo.fs

当然，到了某个阶段，元组可能希望成为功能完备的领域对象：

![](img/1a8325e3442402ea66a50047eacf6e46_325_1.png)

```
type Person(name : string, gender : string,
             age : int, langs : seq<string>) =
    member p.Name with get() = name
    member p.Gender with get() = gender
    member p.Age with get() = age
    member p.Languages with get() = langs
    override p.ToString() =
        String.Format("Person: {0} is {1}, {2}, and speaks {3}",
                      name, gender, age.ToString(), (Seq.reduce (fun s1 s -> s1 + ", and " + s) langs))
```

代码片段 XMLActivePatternDemo.fs

发生这种情况时，主动模式规则会考虑到这一点，返回 Person 对象而不是元组：

![](img/1a8325e3442402ea66a50047eacf6e46_325_2.png)

```
let (|Node|Person|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let pLangList = node.Item("languages")
        let pLangs =
            seq { for l in pLangList.ChildNodes -> l.InnerText }
        Person (new Person(pName, pGender, pAge, pLangs))
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
```

代码片段 XMLActivePatternDemo.fs

这反过来使从 XML 到领域对象序列的转换略有不同：

```
let extract node =
    let rec extract node =
        match node with
        | Person (p) ->
            Seq.singleton p
        | Node (nodes) ->
            Seq.collect (fun n1 -> extract n1) nodes
    extract node
let results = extract xmlDoc
for r in results do
    Console.WriteLine("Result: {0}", r)
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_0.png)

代码片段 XMLActivePatternDemo.fs

extract 函数的结果将是 seq<Person>，这大约是 F# 程序员所能期望的最直接的提取结果。当 XML 中可以出现多个领域对象时，事情变得稍微有趣一些（归功于 F# 的类型推断）；目前 F# 类型推断器假设 extract 从 XML 文档中生成 Person 对象序列。如果向系统中引入新的领域类型，例如：

```
type Ship(name : string, jumpCapable : bool) =
    member s.Name with get() = name
    member s.Jump with get() = jumpCapable
    override s.ToString() =
        String.Format("{0} {1}", name, jumpCapable.ToString())
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_1.png)

代码片段 XMLActivePatternDemo.fs

那么从 XML 中提取它就简单得多，正如我们所期望的那样：

```
let (|Node|Person|Ship|) (node : #System.Xml.XmlNode) =
    if node.Name = "person" then
        let pGender = node.Attributes.Item("gender").Value
        let pName = node.Item("name").InnerText
        let pAge = Int32.Parse(node.Item("age").InnerText)
        let plangNode = node.Item("languages")
        let plangs =
            seq { for i in plangNode.ChildNodes -> i.InnerText }
        Person (new Person(pName, pGender, pAge, plangs))
    else if node.Name = "ship" then
        let sName = node.Item("name").InnerText
        let sJump = node.Attributes.Item("jump").Value
        Ship (new Ship(sName,
            if (sJump = "true") then true else false))
    else if node.HasChildNodes then
        Node (seq { for x in node.ChildNodes -> x })
    else
        failwith ("Unexpected data: " + node.ToString())
```

![](img/1a8325e3442402ea66a50047eacf6e46_326_2.png)

代码片段 XMLActivePatternDemo.fs

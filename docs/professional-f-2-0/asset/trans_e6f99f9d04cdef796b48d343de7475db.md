

（如下所示）。这也有其他影响；例如，对dict返回的对象调用Add()会修改内部集合，而不是返回一个新对象。

编写F#代码时，大多数情况下，应优先使用Map函数创建映射，并使用dict创建与.NET FCL兼容的dictionary<>对象，以便与.NET生态系统的其余部分更轻松地进行互操作。（有关F#/.NET互操作性的详细信息，请参见第18章。）

## 映射访问

访问映射中的值有两种方式，与列表和数组类型一样，其中一种更像.NET风格，另一种更像F#风格。两者在概念上都依赖于使用键值对的“键”来查找键值对的“值”。

以.NET风格访问映射中的值涉及以传统方式使用内置Item属性，仿佛集合是一个以键类型作为参数的数组：

```
let ted = nicknames.["Ted"]
System.Console.WriteLine(ted)
```

另一种方法（函数式程序员更偏好的方法）涉及Map模块上定义的find函数：

```
let ted = Map.find "Ted" nicknames
System.Console.WriteLine(ted)
```

两种不同方法的原因将在第3部分“函数式编程”中变得更加清晰，届时将介绍和解释函数及函数组合；目前，只需认识到两种风格产生完全相同的结果，即与传入的字符串键匹配的值的Person对象，或者如果映射中找不到键，则抛出异常：

```
try
    let noone = nicknames.["Katie"]
    System.Console.WriteLine(noone)
with
| ex -> System.Console.WriteLine("Katie not found")
```

```
try
    let noone = Map.find "Katie" nicknames
    System.Console.WriteLine(noone)
with
| ex -> System.Console.WriteLine("Katie not found")
```

异常处理在第4章中讨论。

读完Option类型的章节后，可能会觉得F#应该支持某种查找操作，该操作返回一个Option实例，如果找到则返回Some(value)，如果键不存在则返回None，而不是在失败时抛出异常。持此观点的读者是正确的；同样，有两种不同的无异常查找形式可用，一种更像FCL风格，另一种更像F#风格：

```
let notfound = nicknames.TryFind("Katie")
System.Console.WriteLine(
    if notfound = None then "Not found"
    else notfound.Value.ToString()
)
```

```
let notfound = Map.tryFind "Katie" nicknames
System.Console.WriteLine(
if notfound = None then "Not found"
else notfound.Value.ToString()
)
```

> 更惯用的写法是对返回的Option使用模式匹配，如第6章所述。

此外，如果你想测试键是否存在于映射中，而不是返回与键对应的值，可以使用ContainsKey()实例方法或Map.tryFindKey函数。

### 映射函数

Map模块拥有多种可操作映射的函数，如下所示：

| Function | Description |
|---|---|
| add k v map | 将键值对(k, v)添加到映射中并返回新集合 |
| containsKey k map | 如果映射包含键k，则返回true |
| exists fn map | 如果映射中至少有一个键值对传递给fn后返回true，则返回true |
| filter fn map | 返回一个新映射，包含fn返回true的绑定 |
| find k map | 在映射中查找元素k，如果不存在则抛出异常 |
| findKey fn map | 查找使fn返回true的键，如果没有键匹配则抛出异常 |
| fold f s map | 在映射的每个键值对上执行fn，将累积状态s传递给每个函数并捕获返回的状态（以传递给下一对） |
| foldBack f s map | 类似于fold，但从映射末尾开始向前进行 |
| forall fn map | 如果映射中所有键值对的fn都计算为true，则返回true |
| isEmpty map | 如果映射为空，则返回true |
| iter fn map | 在映射的每个键值对上执行fn |
| map fn map | 通过在映射的每个键值对上执行fn来创建一个新映射 |
| ofArray ary | 返回由ary中的元素组成的新映射 |
| ofList lst | 返回由lst中的元素组成的新映射 |
| ofSeq seq | 返回由seq中的元素组成的新映射 |
| partition fn map | 构建两个映射（作为元组返回），第一个由fn返回true的键值绑定组成，第二个为其余绑定 |
| pick fn map | 返回映射中fn返回Some的第一个元素 |
| remove k map | 返回不包含键k给出的键值对的映射 |
| toArray map | 将映射转换为(key, value)元组的数组 |
| toList map | 将映射转换为(key, value)元组的列表 |
| toSeq map | 将映射转换为(key, value)元组的序列 |
| tryFind k map | 类似于find，但不抛出异常，而是返回一个option（Some或None） |
| tryFindKey fn map | 类似于findKey，但不抛出异常，而是返回一个option（Some或None） |
| tryPick fn map | 类似于pick，但不抛出异常，而是返回一个option（Some或None） |

其中大部分不言自明，尤其是与List和Array中同名方法进行比较，以及在第3部分介绍高阶函数之后。

## 集合

集合是F#中另一种不是作为内置类型实现，但拥有足够语法支持以使其“感觉”像内置类型（如映射）的示例。从根本上说，集合是一种强类型对象集合，强制执行“不允许重复”原则：

```
let setOfPeople = Set.ofList [ new Person("Ned", "Neward", 39);
 new Person("Ted", "Neward", 38);
 new Person("Ted", "Neward", 38); ]
```

```
for p in setOfPeople do
 System.Console.WriteLine(p)
```

运行时，只会显示一个对象，另外两个被判定为重复项并因此被丢弃。

返回的对象是一个Set<>，在此特定情况下为Set<Person>，与前面的映射一样，实现了.NET开发者对集合类型所期望的许多.NET FCL类型：具体来说，是IComparable、ICollection和IEnumerable。（有关F#中接口继承的详细信息，请参见第9章。）

它还实现了与序列对应的接口，因此在任何期望序列的地方，都可以传入相应的强类型集合来代替。

与映射一样，集合也可以使用set函数来构造，该函数接受一个列表并将其转换为集合：

```
let setOfNicknames = set [ "Ted"; "Theo"; "Tio";
            "Ted"; "Ted"; "Teddy" ]
for p in setOfNicknames do
    System.Console.WriteLine(p)
```

然而，对于set来说，返回的对象与Set.ofList（或Set.ofArray或Set.ofSeq，分别用于从数组或序列构造集合）返回的对象是完全相同的类型，因此两者之间没有实际区别。

区分集合与其他集合的一点是，放入集合中的类型必须以某种方式可比较，以便集合可以确定对象实例是否已存在于集合中。在F#中，这意味着相关类型必须实现IComparable接口（如第9章所述），因此任何不支持IComparable的类型（例如基类型System.Object）都无法放入集合；尝试这样做会生成错误，无论是在编译时还是运行时。

然而，鉴于集合中的对象是可比较的，集合可以提供一些有趣的附加功能，例如查找集合中所有项的最大值和最小值。这些功能既可作为Set<>对象上的实例方法，也可作为Set模块中的库方法。

再次像它的表亲映射一样，集合是一个不可变集合，这意味着任何修改集合的尝试都会导致创建并返回一个新集合。然而，更有趣的是，除了简单的添加和删除集合中的元素外，集合还支持各种“集合论”操作，例如交集、并集、差集以及超集和子集比较操作的测试，所有这些都得益于集合对其内容强加的“比较要求”。

一般来说，集合适用于领域对象，因为领域对象通常希望或需要在领域内保持唯一，而集合操作可以减少开发人员需要编写的代码。

## 摘要

F#为F#程序员提供了若干强大的复合类型，超出了底层.NET BCL提供的类型。列表是一等公民，也是收集同质值组的首选方式，但数组也得到完全支持。Option类型提供了一种更安全的方式来处理“无值”可能性，元组类型提供了一种更强大的方法来处理紧密分组的值集，而无需创建命名的独立类型。序列是对象的泛型流，可以是具体的有限数据集，也可以是按需生成的惰性值。映射和集合是集合类型，拥有一些有用的库支持，使它们看起来像语言支持的内置类型，并作为无需更改语言本身即可将额外功能分层到F#中的示例，此外它们本身也是有用的实体。


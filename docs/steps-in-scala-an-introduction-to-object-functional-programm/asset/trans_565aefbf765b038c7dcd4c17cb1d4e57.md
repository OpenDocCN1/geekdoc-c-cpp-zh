
<verse xml:space="preserve">当我看到你的眼睛</verse>
........................
</stanza>
</poem>

凡是由类似 `<title>` 的开始标签和类似 `</title>` 的结束标签所界定的内容都是一个 *元素*，而开始标签和结束标签之间的内容即为该元素的内容。一般而言，此处会忽略空白字符，但不能忽略，因此我们明确指定应予以保留。有些标签没有内容。此类标签以 `<` 开头，但以 `/>` 结尾。

几乎所有 XML 应用程序都假设数据以层次数据模型组织，即数据以树状结构组织。例如，考虑一组用于描述人员的标签。对任何人员的描述都将形成一组 XML 标签结构，该结构将形成一个层次结构，也就是通用的树结构。

XML 元素可能具有 *属性*。属性是以名称-值对形式附加到元素开始标签上的信息片段。例如，`xml:space` 是一个标准 XML 属性，其可能的值为 “default” 和 “preserve”。请注意，所有属性的值都必须用引号括起来。另外，在编写歌曲（即特殊类型的诗歌）时，通常会有副歌诗节和/或诗节。使用属性，我们可以像下面这样描述副歌：

```
<verse refrain="yes">Sha la la la la la</verse>
```

Unicode 是 XML 的默认字符集。几乎每个合法的 Unicode 字符都可以出现在 XML 文档中。然而，并非所有字符都可以在所有不同情况下使用。元素名称以及任何其他 XML 名称都可以包含任何字母数字字符。这包括拉丁字母表中使用的字母、希腊字母、西里尔字母、汉字表意文字等。此外，还包括 0 到 9 的数字、任何其他表示数字的符号、下划线 (_)、连字符 (-) 和句号 (.)。

少数字符的使用是保留的，因此它们不能用于其他任何目的。如果绝对有必要使用这些字符，则应使用 *实体引用*。下表总结了最常见的实体引用：

| 字符 | < | & | > | " | ' |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 实体引用 | &lt; | &amp; | &gt; | &quot; | &apos; |

如果绝对有必要在另一个 XML 文档中逐字包含一些 XML 标记，则可以使用 CDATA 节。CDATA 节以 <![CDATA[ 开头，以 ]]> 结尾。此外，顺便提一下，注释以 <!- 开头，以 -> 结尾。

通常，XML 文档以以下形式的一行开头：

```
<?xml version="1.1" standalone="yes"?>
```

或以下形式：

```
<?xml version="1.1" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN"
"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
```

DOCTYPE 信息取决于所使用的文档类型定义（DTD）。在第二个示例中，标头是 SVG 文件的标头。SVG 是一种用于描述二维图形的 XML 应用程序。为相对简单的 XML 应用程序指定 DTD 并非困难的任务，不过，有兴趣了解更多有关 DTD（尤其是）和 XML（一般）的读者应查阅一本好的参考书（例如，参见 [30]）。

要求设计一个新的 XML 应用程序，该应用程序定义的一个或多个元素已在其他某个 XML 应用程序中定义，这并非不可思议。同时，要求每个新的 XML 应用程序都应包含唯一名称是没有意义的。为了解决这个问题，XML 的设计者引入了命名空间机制。大致来说，命名空间是一种用于区分来自不同应用程序的元素和属性的机制。此外，命名空间可用于将特定应用程序的相关元素和属性分组，以便软件应用程序能够识别它们。通常，命名空间是通过为每个元素和属性加上前缀来指定的，该前缀由 xmlns:label 属性映射到 URI。URI 是统一资源标识符，包括 URL（统一资源定位符，包括 Web 地址等）和 URN（统一资源名称）。

## 5.2 基本 XML 内容操作

在 Scala 程序中拥有 XML 内容的最简单方法是将一些 XML 内容直接赋值给变量。以下代码片段展示了如何实现：

```
var poem =
  <poem>
  <title> Magic Everywhere </title>
  <poet realname="yes"> Yannis Papadopoulos </poet>
  <stanza>
  <verse> There's magic everywhere </verse>
  </stanza>
  </poem>
println(poem)
```

此处我们纯粹出于美观原因，将 XML 内容另起一行。XML 内容并非存储为长字符串，而是作为 scala.xml.Elem 类的实例存储。该类的定义大致如下：

```
class Elem(val prefix: String,
 val label: String,
 val attributes: MetaData,
 val scope: NamespaceBinding,
 val child: Node*) extends Node { . . . }
```

此处 prefix 是命名空间前缀，可以为 null，但不能为空字符串；label 是元素名称；attributes 是属性链表（参见第 99 页的练习 3.3）；scope 是包含命名空间绑定的作用域；child 是该节点的子节点。MetaData 类保存一个属性（即属性名称及其值）和一个属性链表。MetaData 类的每个实例要么是

```
UnprefixedAttribute(key,value,Null)
```

的实例，要么是

```
PrefixedAttribute(namespace_prefix,key,value,Null)
```

的实例，或者只是 Null，即空属性列表。在解释了 Elem 类字段的用法后，了解如何将 XML 内容编码为 Elem 对象将很有趣。以下代码片段展示了如何将表示诗歌的 XML 内容表示为 Elem 对象：

```
import scala.xml._
var poem2 =
 Elem(null, "poem", Null, TopScope,
 Elem(null, "title", Null, TopScope,
 Text("Magic Everywhere")),
 Elem(null, "poet",
 new UnprefixedAttribute("realname","yes", Null),
 TopScope, Text("Yannis Papadopoulos")),
 Elem(null, "stanza", Null, TopScope,
 Elem(null, "verse", Null, TopScope,
 Text("There's magic everywhere"),
 Elem(null, "verse", Null, TopScope,
 Text("When I see your blue eyes"))
 )
)
```

我们介绍了在 Scala 程序中轻松使用 XML 内容的两种不同方式，然而问题是：这两种方式之间有任何区别吗？唯一的判断方法是打印变量并检查输出。在第一种情况下，输出将完全如下所示：

```
<poem>
<title> Magic Everywhere </title>
......
</poem>
```

然而，在第二种情况下，输出将截然不同：

```
<poem><title>Magic Everywhere</title><poem realname="yes"> . . .
```

换句话说，元素内容前后的空白字符已被删除，整个内容被打印在一行上。虽然这不易于人类阅读，但应牢记 XML 是为机器而非人类设计处理的。

目前，只能通过使用 Elem 对象定义来动态创建 XML 内容。幸运的是，可以通过在 XML 内部的花括号中括起任何 Scala 表达式，将 Scala 表达式嵌入到纯 XML 内容中。例如，以下代码展示了如何将 Scala 表达式与 XML 内容混合：

```
var title = "Magic "
poem =
<poem>
<title>{title + "Everywhere"}</title>
......
</poem>
```

显然，这个示例不够动态，但以下代码片段更具动态性（你能猜出两种情况下的结果吗）：

```
var z = if (n > 9) { Some(Text("Darkness")) } else { None }
poem =
<poem>
<title subtitle={z}>Magic Everywhere</title>
......
</poem>
```

如果 n 大于 9，则结果的第二行将转换为

```
<title subtitle="In the Dark">Magic Everywhere</title>
```

另一方面，如果 n 小于或等于 9，则同一行将如下所示：

```
<title >Magic Everywhere</title>
```

显然，如果 z 求值为 None，则不会包含该属性，因为没有值的属性没有意义。在第二种情况下，将包含该属性，因为它采用有效值。

如果出于某种原因，我们需要在标签或属性中使用花括号，则必须写两次花括号，如下所示：

```
scala> var x = <tt> { { x+ } }</tt>
x: scala.xml.Elem = <tt> { x+ }</tt>
```

在某些情况下，还有其他一些类可能很有用。当需要在某处使用不包含标签和子元素的原始文本时，应使用 Atom 类。以下是一个简单的用法示例：

```
<year>{ new Atom(1942) }</year>
```

如上所述，所有 XML 内容处理应用程序都会忽略 <!- 和 --> 符号之间的所有内容。Comment 类可用于在 XML 内容中嵌入注释。例如，以下代码

```
{new Comment("This is a comment!")}
```

将生成此注释：

```
<!--This is a comment-->
```

同样，可以使用 EntityRef 类来指定实体引用。如果在代码中使用以下代码片段

```
{new EntityRef("lt")}
```

结果将是符号 &lt; &lt;。当绝对有必要保持某个实体原样时，应使用 Unparsed 类。最后，应使用 Group 类来创建元素列表。以下是一个无意义的用法示例：

```
{new Group(List(new Atom(3),new Comment ("OK")))}
```

练习 5.1 你能说出这个示例会产生什么结果吗？

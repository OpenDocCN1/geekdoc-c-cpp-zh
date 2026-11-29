

```
xquery version "3.1";

let $article :=
map {
    "title": "On Teaching XQuery to Digital Humanists",
    "author": "https://orcid.org/0000-0003-0328-0792",
    "identifier": "10.4242/BalisageVol13.Anderson01"
}

return $article("title")
```

这将给出《向数字人文研究者教授 XQuery》，正如预期的那样——即 `title` 条目的值。这种语法让你想起我们如何向函数传递参数了吗？将从映射中查找值的语法与调用单参数函数（例如 `fn:string-length ()`）的语法进行比较：

| 函数类型 | 示例 |
|---|---|
| 普通函数 | `fn:string-length ("title")` |
| 映射函数 | `$article("title")` |

第一个表达式要求获取字符串 title 的长度，第二个表达式则在我们的映射中查询键为 title 的条目。换句话说，两个示例都将 "title" 用作参数。区别在于，在一个示例中，$article 是包含映射的变量，而在另一个示例中，我们正在调用一个内置函数。但相似之处很重要：两个示例都将 "title" 用作参数。向函数传递参数的语法与在映射中查找条目的语法之间的这种相似性是刻意为之的：在 XQuery 中，映射实际上是一种特殊的函数，因为它们将一组键与值关联起来。将我们映射中存储的数据或像 $article 这样的变量视为函数可能看起来很奇怪，但事实确实如此：映射就是函数，因此绑定到映射的变量也是函数！这个概念和语法起初可能难以理解，但请别担心。在你逐步理解映射的过程中，仍然可以成功地使用映射。

查询映射有一种简写语法，它使用 *查找运算符*，即问号 (?)。查找运算符允许你在映射（或表示映射的变量）后直接指定键。例如，`$article?title` 是上述函数调用语法 `$article("title")` 的查找运算符等价写法。你还可以使用 *通配符运算符* (*) 来返回映射中所有键的值：`$article?*` 返回 `10.4242/BalisageVol13.Anderson01, https://orcid.org/0000-0003-0328-0792, On Teaching XQuery to Digital Humanists.`

oXygen/Saxon 用户注意：如果在使用映射或数组函数时遇到错误，请尝试添加相应的函数命名空间：对映射函数使用 `declare namespace map = "http://www.w3.org/2005/xpath-functions/map";`，对数组函数使用 `declare namespace array = "http://www.w3.org/2005/xpath-functions/array";`。使用 BaseX 或 eXist 时无需声明映射和数组命名空间，因为它们已被静态声明。

通常，使用查找运算符时，可以直接在运算符后输入条目的键。但在某些有限的情况下，需要将条目的键用括号和引号括起来。只有当条目的键包含空格或标点符号时，才有此必要。4

| 映射查找语法类型 | 示例 |
| :--- | :--- |
| 函数调用 | `$article("title")` |
| 查找运算符（简写） | `$article?title` |
| 查找运算符（详细） | `$article?("title with <funky @characters")` |

你也可以使用变量而非字面值来查找条目。如果我们要查找的条目的键存储在一个变量中，例如 `$key-to-look-up`，我们可以查询映射中带有此键的条目：

```
xquery version "3.1";
let $key-to-look-up := "title"
let $Article :=
map {
    "title": "On Teaching XQuery to Digital Humanists",
    "author": "https://orcid.org/0000-0003-0328-0792",
    "identifier": "10.4242/BalisageVol13.Anderson01"
}
return $Article($key-to-look-up)
```

请注意，像这样通过变量查找键时，不能使用查找运算符语法，例如 `$Article?$key-to-look-up`。必须使用函数调用语法。

函数调用与查找运算符查询映射的方法之间有一个显著区别。函数调用语法适用于单个项目，而查找运算符可以处理序列。因此，如果你有一组参数（因为你可能想一次查找多个条目），则需要使用查找运算符而不是函数调用语法。例如，如果将序列 ("identifier", "author") 绑定到 $keys 变量，则必须在 return 子句中使用查找语法：$Article?($keys)。（如果尝试将查找运算符与序列一起使用，例如 $Article? ("identifier", "author")，则会报错。）

最后这一点：在给定的映射中，一个键只能使用一次。换句话说，映射中的每个条目都必须具有唯一的键。这样，在查找键时就可以检索单个条目。如果你的文章已被翻译并有两个标题，该怎么办？你可以使用两个键，title-english 和 title-chinese。或者，你可以将两个标题都放入一个数组中，我们稍后将学习这一点。目前，让我们举第三个例子：将标题条目的键改为复数形式 titles，并将其值从原始英文标题更改为包含两个标题作为其条目的映射。

```
map {
    "titles": map {
        "english": "On Teaching XQuery to Digital Humanists",
        "chinese": "如何給數位人文研究者教 XQuery"
    }
}
```

要使用查找运算符查找中文标题，可以使用以下表达式：

```
$article?titles?chinese.
```

如果你不知道映射的结构，但想查找特定键的值，会发生什么？在映射中，没有 XPath 的 descendant-or-self 轴的等价物来返回映射层次结构中任何位置出现的给定名称的所有条目；映射查找运算符将你限制在逐层下降：`?titles?chinese`。但是，有一个名为 `map:find()` 的函数，允许你在映射的任意级别查找键。在这种情况下，你可以使用 `map:find()` 来返回中文标题，而无需知道它位于 titles 映射中。

```
let $titles :=
  map {
    "titles": map {
      "english": "On Teaching XQuery to Digital Humanists",
      "chinese": "如何向數位人文學家教授XQuery"
    }
  }
return map:find($titles, "chinese")
```

请注意，`map:find()` 返回一个数组，我们将在下面详细介绍这一概念。在这种情况下，你将收到一个只有一个成员的数组：["如何向數位人文學家教授XQuery"]。但是，如果映射中不同位置有多个同名键，那么你作为结果收到的数组将有多个成员。作为提示，你可以使用 `array:flatten()` 将返回的数组转换为序列。展平数组允许你将其成员作为序列中的项目继续处理，使用你已经熟悉的典型 XQuery 技术。

映射可以捕获复杂的嵌套结构，但我们建议将映射的使用限制在小数据片段上，因为 XML 更擅长处理深层嵌套结构，XML 模式更擅长对其进行约束，而 XPath 在查询它们方面更丰富。此外，映射中的条目是无序的，因此你不能指望 XQuery 处理器确保英文标题始终位于中文标题之前。同样，你也无法请求，例如，映射中的第三个条目。

总而言之，我们可以使用映射在轻量级数据结构中存储信息片段，并可以通过键的值查找放入映射中的值。

## 7.2.3 数组

XQuery 中的另一种数据结构是数组，在许多方面，数组是映射的伴侣，但数组具有一些类似于序列的属性。与序列一样，数组按顺序将一组项目保持在一起，你可以通过它们在集合中的位置来检索这些项目。然而，与序列不同的是，当你将两个或多个数组放在一起时，数组不会展平。这使得数组能够处理比序列更复杂、更嵌套的数据结构。⁵

构建数组有两种方法。第一种方法是使用直接构造函数，它与构建序列非常相似。你只需在一组逗号分隔的值周围加上一组方括号即可。还记得上面的国家示例吗？“中国”、“俄罗斯”、“日本”、“墨西哥”、“加拿大”、“美国。”让我们将这些国家名称转换为一个数组。

```
xquery version "3.1";

let $countries := [ "China", "Russia", "Japan", "Mexico", "Canada", "United States"]
return $countries
```

构建数组的另一种方法是使用 array 关键字，后跟一组包含项目的花括号：

```
array { "China", "Russia", "Japan", "Mexico", "Canada", "United States" }
```

在许多情况下，这些构建数组的方法是相同的。但是，在某些罕见情况下，它们的行为会有所不同，特别是在将序列作为数组的成员添加时。请查看


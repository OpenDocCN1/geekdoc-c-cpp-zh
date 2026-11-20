

虽然 XML 表面上与 HTML 相似，但你会发现两个关键区别：

- HTML 中使用的标签指示显示的数据格式，而 XML 文档中的标签指示数据的含义。例如，HTML 有诸如 `<B>` 和 `<I>` 之类的标签，用于指示数据是粗体还是斜体。相比之下，包含图书信息的 XML 文档可能具有诸如 `<Title>` 和 `<Author>` 之类的标签，用于提供图书的标题和作者。

- HTML 文档中使用的标签是固定不变的，而你可以在 XML 文档中随意创建想要使用的任何标签。如果你要创建关于汽车的 XML 文档，可以使用诸如 `<Make>`、`<Model>` 和 `<Year>` 之类的标签。但如果你要创建关于大学开设课程的 XML 文档，可以使用诸如 `<Course>`、`<Title>`、`<Instructor>`、`<Room>` 和 `<Schedule>` 之类的标签。

## 属性

与使用子元素不同，你可以使用属性为元素提供数据。属性是写在元素开始标签内的名称-值对。下面是一个 Movie 元素示例，它使用属性而非子元素来记录年份：

```
<Movie year="1994">
<Title>It's a Wonderful Life</Title>
<Price>14.95</Price>
</Movie>
```

无论你使用属性还是子元素，很大程度上是个人偏好的问题。许多 XML 纯粹主义者说，你应该避免使用属性，或者仅将其用于标识数据（如识别号或代码）；另一些人则建议随意使用属性。就我的经验而言，偶尔使用几个属性无伤大雅，但大部分情况下我都避免使用它们。

## XML 声明

每个 XML 文件都应以 XML 声明开头，用于标识所使用的 XML 版本。对于大多数 XML 文档，声明应如下所示：

```
<?xml version="1.0"?>
```

请注意，XML 声明不需要结束标签。XML 声明应是文件的第一行。

## movies.xml 文件

供你参考，清单 5-1 显示了 movies.xml 文件，本章后面出现的程序将使用该文件。

### 清单 5-1：movies.xml 文件

```
<?xml version="1.0"?>
<Movies>
<Movie year="1946">
<Title>It's a Wonderful Life</Title>
<Price>14.95</Price>
</Movie>
<Movie year="1974">
<Title>Young Frankenstein</Title>
<Price>16.95</Price>
</Movie>
<Movie year="1977">
<Title>Star Wars</Title>
<Price>17.95</Price>
</Movie>
<Movie year="1997">
<Title>The Princess Bride</Title>
<Price>16.95</Price>
</Movie>
<Movie year="1999">
<Title>Glory</Title>
<Price>14.95</Price>
</Movie>
<Movie year="1997">
<Title>The Game</Title>
<Price>14.95</Price>
</Movie>
<Movie year="1998">
<Title>Shakespeare in Love</Title>
<Price>19.95</Price>
</Movie>
<Movie year="2009">
<Title>Zombieland</Title>
<Price>18.95</Price>
</Movie>
<Movie year="2010">
<Title>The King's Speech</Title>
<Price>17.95</Price>
</Movie>
<Movie year="2013">
<Title>Star Trek Into Darkness</Title>
<Price>19.95</Price>
</Movie>
</Movies>
```

## 使用 DTD

XML 文档可以包含 DTD，它明确规定了 XML 文档中可以出现哪些元素以及元素出现的顺序。DTD 代表文档类型定义（Document Type Definition），但这不会出现在考试中。

例如，关于电影的 XML 文档的 DTD 可能规定，每个 Movie 元素必须包含 Title 和 Price 子元素以及名为 year 的属性。它还可以规定，根元素必须命名为 Movies，并由任意数量的 Movie 元素组成。

DTD 的主要目的是阐明 XML 文档的结构，以便文档的用户知道如何解释它。DTD 的另一个同样重要的用途是验证文档，以确保其没有任何结构错误。例如，如果你创建一个为电影指定了两个标题的 Movies XML 文档，可以使用 DTD 来检测该错误。

你可以将 XML 文档的 DTD 与 XML 数据存储在同一文件中，但更常见的是将 DTD 存储在单独的文件中。这样，你可以使用 DTD 来管理同一类型的多个 XML 文档的格式。要指示包含 DTD 的文件名，请向 XML 文档添加 `<!DOCTYPE>` 声明。示例如下：

```
<!DOCTYPE Movies SYSTEM "movies.dtd">
```

在此处，XML 文件被标识为 Movies 文档，其 DTD 可在文件 movies.dtd 中找到。将此标签添加到 movies.xml 文件开头附近，紧跟在 `<?xml>` 标签之后。

清单 5-2 显示了清单 5-1 中所示的 movies.xml 文件的 DTD 文件。

### 清单 5-2：movies.xml 文件的 DTD 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!ELEMENT Movies (Movie*)>
<!ELEMENT Movie (Title, Price)>
<!ATTLIST Movie year CDATA #REQUIRED>
<!ELEMENT Title (#PCDATA)>
<!ELEMENT Price (#PCDATA)>
```

DTD 中的每个 ELEMENT 标签都定义了文档中可以出现的一种元素类型，并指示该元素类型的内容可以包含什么。ELEMENT 标签的一般形式如下：

```
<!ELEMENT element (content)>
```

使用表 5-1 中列出的规则来表达内容。

| 内容 | 描述 |
| :--- | :--- |
| element* | 指定的元素可以出现 0 次或多次。 |
| element+ | 指定的元素可以出现 1 次或多次。 |
| element? | 指定的元素可以出现 0 次或 1 次。 |
| element1\|element2 | 可以出现 element1 或 element2。 |
| element1, element2 | 先出现 element1，随后出现 element2。 |
| #PCDATA | 允许文本数据。 |
| ANY | 允许任何子元素。 |
| EMPTY | 不允许任何类型的子元素。 |

例如，我在清单 5-2 中显示的第一个 ELEMENT 标签表示，Movies 元素由零个或多个 Movie 元素组成。第二个 ELEMENT 标签表示，Movie 元素由一个 Title 元素后跟一个 Price 元素组成。第三和第四个 ELEMENT 标签表示，Title 和 Price 元素由文本数据组成。

![](img/a7a3ea72276c112c1453bb006c12f3e8_825_0.png)

如果这种表示法让你隐约觉得眼熟，那是因为它源自正则表达式。

ATTLIST 标签提供每个属性的名称。其一般形式如下：

```
<!ATTLIST element attribute type default-value>
```

对该标签的详细说明如下：

- element 指定属性可以出现在其标签中的元素。
- attribute 提供属性的名称。
- type 指定可以作为属性值出现的内容。类型可以是表 5-2 中列出的任意一项。
- default 提供默认值，并指示属性是必需还是可选。default 可以是表 5-3 中列出的任意一项。

### 表 5-2

| 元素 | 属性值... |
|---|---|
| CDATA | 可以是任何字符串。 |
| (string1\|string2...) | 可以是列出的字符串之一。 |
| NMTOKEN | 必须是名称标记，即由字母和数字组成的字符串。 |
| NMTOKENS | 必须是由空格分隔的一个或多个名称标记。 |
| ID | 是必须唯一的名称标记。换句话说，文档中没有其他元素可以为此属性具有相同的值。 |
| IDREF | 必须与文档中其他位置使用的 ID 值相同。 |
| IDREFS | 是由空格分隔的 IDREF 值列表。 |

### 表 5-3 属性默认值

| 默认值 | 可选或必需？ |
|---|---|
| #REQUIRED | 必需。 |
| #IMPLIED | 可选。 |
| value | 可选。如果省略了属性，则使用此值。 |
| #FIXED value | 可选。但是，如果包含，则必须是此值；如果省略，则默认使用此值。 |

以下是 movies.dtd 中的 ATTLIST 标签声明：

```
<!ATTLIST Movie year CDATA #REQUIRED>
```

此声明表示该属性属于 Movie 元素，名为 year，可以是任何类型的数据，并且是必需的。

下面是一个指定可能值列表及默认值的 ATTLIST 标签：

```
<!ATTLIST Movie genre (SciFi|Action|Comedy|Drama) Comedy>
```

这种形式的 ATTLIST 标签允许你创建类似于枚举的属性，包含一组可接受的值列表。

## 以两种方式处理 XML：DOM 和 SAX

通常，你可以在 Java 程序中使用以下两种方法之一来处理 XML 文档：

- DOM：代表文档对象模型（Document Object Model）。DOM 的基本思想是将整个 XML 文档从文件读入内存，其中文档作为结构化为树的对象集合存储。然后，你可以随意处理树的元素（称为节点）。如果更改任何节点，可以将文档写回文件。


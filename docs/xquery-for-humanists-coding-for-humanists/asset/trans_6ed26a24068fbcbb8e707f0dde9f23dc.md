

与距离选择密切相关的是*范围选择*。范围选择允许你指定匹配项是希望出现在相同句子或段落中，还是不同句子或段落中。进行范围选择的四个选项是*同一句子*、*不同句子*、*同一段落*和*不同段落*。假设你想查找同一句子中出现的"Hobbes"和"Rawls"。你可以这样写：`$text contains text "Rawls" ftand "Hobbes" same sentence.`

范围选择还可以帮助你消除术语歧义。例如，荷兰历史上有两位名为"Kohlbrugge"的著名知识分子——一位是神学家，另一位是博物学家。如果你想搜索前者而非后者，可以编写一个搜索，要求同一段落中同时出现"Kohlbrugge"和"theology"，但不出现"naturalist"：`$text contains text ("Kohlbrugge" ftand "theologian" ftand ftnot "naturalist") same paragraph.`

我们将要介绍的最后一个位置过滤器是*窗口选择*。窗口选择允许你在匹配项周围打开一个窗口。通过控制窗口的大小，你可以指定匹配项之间必须有多近。在大多数情况下，窗口选择的功能与距离选择类似，但语法更加精简。让我们使用窗口选择重新编写上面针对"wink"和"light"的搜索。

```
$poem contains text ("light" ftand "wink") window 6 words
```

不过，更自然的写法是在一个句子的窗口内搜索"light"和"wink"的实例。与范围选择类似，你可以将比较单位指定为*单词*、*句子*或*段落*。我们可以将表达式重写如下：

```
$poem contains text ("light" ftand "wink") window 1 sentences
```

该表达式如预期返回`true()`。由此可见，窗口选择提供了一种搜索相关术语的简便方法。如果你需要更多控制，还可以将它们与距离选择结合，为搜索构建非常强大的约束。

## 10.2.5 权重

在上面的评分讨论中，我们指出，包含查询术语一次的单页文档比包含该术语十次的百页文档具有更高的相关性。如果那一次出现在脚注中，而百页文档的标题或多个章节标题中有匹配项呢？这会使我们的判断倾向于较长的文档。如果语料库是 PDF 文档集合，这种做法可能比较困难，因为 PDF 中文本不同部分之间通常缺乏结构区分；但如果你的文档是 TEI 等 XML 格式，你就有关于文本不同部分的丰富结构线索，而 XPath 让你可以轻松选择标题或脚注。XQuery Full Text 利用这一选项，允许你通过 XPath 表达式对搜索进行加权。

要对 contains text 表达式的某部分赋予更大权重，请添加权重声明，后跟一个数值，该数值将用作项目基础分数的乘数。例如，`title contains text ("Taipei" weight (2))` 会使 <title> 元素中包含术语"Taipei"的命中项得分翻倍。

下面的示例将这一想法应用于两份档案文档，我们假设它们是更大文档集合的一部分，我们正在搜索其中仅与 Taipei 相关的文档。我们将对标题中包含"Taipei"的文章赋予比仅在正文中包含更大的权重，乘数为 10：

```
let $documents :=
<documents>
<document>
<title>The Secretary of State to the Consul at
Taipei (Edgar)</title>
<body>88. Urtel 150 May 6. Dept notes ur statement
"question being asked locally" etc. Pls identify
persons raising this question.</body>
</document>
<document>
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
<body>539. Col. Dau returned from Taipei (Embtel
500, Mar. 9) Mar. 11 and his view situation
telegraphed War Department with request
information be transmitted to State
Department.</body>
</document>
</documents>
```

```
let $query-term := "Taipei"
for $document score $score in $documents/document
[
    title contains text (($query-term) weight (10))
    or
    body contains text (($query-term))
]
order by $score descending
return <hit score="{ fn:format-number($score, '0.00') }">
{ $document/title }</hit>
```

结果如下：

```
<hit score="0.79">
<title>The Secretary of State to the Consul at Taipei
(Edgar)</title>
</hit>
<hit score="0.03">
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
</hit>
```

如果没有额外的加权，第一篇文章的得分只有 0.08，这仍然使其优于第二篇。但赋予标题的额外权重无疑会将第一篇文章推至该主题大量文档的顶部。

现在我们已经探讨了加权，需要转向 XQuery Full Text 探讨的最后一个主题，即匹配选项。

## 10.2.6 匹配选项

在本章前面，我们指出 XQuery Full Text 不区分大小写，而子字符串搜索区分大小写。我们还暗示，XQuery Full Text 的内置功能使你无需使用正则表达式特殊字符（如果要按字面意思使用它们，这些字符需要小心处理或“转义”）。然而，关于这个主题还有更多可说的。在本小节中，我们将探讨 XQuery Full Text 中用于微调匹配的选项——即匹配选项。我们将看到，可以更改默认设置，使搜索对大小写差异敏感。我们还可以向搜索引入通配符，忽略停用词，甚至在某些语言中搜索词干形式的单词。总的来说，XQuery Full Text 中共有七个匹配选项。推荐标准还为 XQuery 处理器引入实现特定选项提供了一种机制，因此你应在特定处理器的文档中查找有关其他匹配选项的信息。

让我们从最简单的匹配选项之一开始，以熟悉语法。case 选项允许你指定希望搜索如何处理大小写差异。与所有选项一样，case 选项默认采用某种搜索方式——即不区分大小写。但是，我们可以轻松地将该默认值切换为区分大小写。

```
"Have you read The Crimson Petal and the White?"
contains text "crimson petal" using case sensitive
```

该表达式现在返回 false()，因为搜索文本仅包含大写标记“Crimson Petal”，而我们的搜索使用了小写标记。case 可用的选项有：case insensitive、case sensitive、lowercase 和 uppercase。前两个不言自明，但后两个需要澄清。这些选项分别在尝试匹配搜索文本之前，对搜索词应用 fn:lower-case() 和 fn:upper-case()。如果你希望将结果仅限于搜索标记的大写形式，这可能会很有帮助。

"I said 'STOP SHOUTING!'" contains text "shouting" using uppercase

使用此选项还可以防止误报。假设你正在十九世纪小说中寻找"shanghaiing"的示例，即强行将毫无戒心的水手带上船的做法。你希望屏蔽对上海城市的引用，而偏爱"shanghai"等动词形式。

"We boarded a steamship to Shanghai." contains text "shanghai" using lowercase

一般来说，lowercase 和 uppercase 选项可能在为你的语料库构建搜索界面时找到最佳用例。你可以让用户开启或关闭这类限制，以便更好地控制他们的查询。

一个密切相关的匹配选项是 diacritics 选项。可用的选项只有两个：diacritics insensitive 和 diacritics sensitive。XQuery Full Text 在处理变音符号时默认不敏感。因此，这个表达式返回 `true()`："Félix Guattari was a co-author of Anti-Oedipus" contains text "Felix"，但这个表达式返回 `false()`："Félix Guattari was a co-author of Anti-Oedipus" contains text "Felix" using diacritics sensitive。与所有默认匹配选项一样，如果你想使匹配选项明确，也可以添加 using diacritics insensitive。

第三个匹配选项是 wildcard 选项。通配符允许你匹配标记和短语，即使你缺少某些信息，或者想要捕获单词的多种形式。在使用 wildcard 选项进行搜索时，可以使用句点 (.) 表示单个通配符字符。如果你希望将"analyze"的美式拼写和英式拼写都计为匹配项，可以使用句点来表示对其"s"或"z"拼写的无所谓："Shall we analyse this text?" contains text "analye." using wildcards。

还有几个限定符可供你使用，以便更精确地指定匹配条件。句点后的问号 (?) 表示通配符字符是可选的。这在


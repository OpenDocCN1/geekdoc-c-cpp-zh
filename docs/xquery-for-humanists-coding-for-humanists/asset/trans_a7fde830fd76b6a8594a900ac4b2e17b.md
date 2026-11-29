

## Chapter 8

- 1. 正如我们在本书开头所指出的，一些资深程序员对 XQuery 感到沮丧的主要原因是，他们没有花时间去探索函数式编程。他们不断地撞上函数式范式所施加的限制，却不明白这些限制为何存在，因此变得可以理解地恼火。如果你已经是一名程序员，我们希望本章能防止你成为那些缺乏指导的程序员之一。

- 2. 出于这个原因，将变量称为标识符可能更好，因为它们不会改变。但我们将继续使用传统的称呼，因为它也出现在官方 XQuery 规范中。

- 3. 有关正则表达式的全面书籍，请参阅 Jeffrey Friedl，*精通正则表达式*，第 3 版（Sebastopol, CA: O’Reilly Media, 2009）。

- 4. 事实上，XQuery 的 for 子句据称被设计成类似于命令式编程语言中的 `for` 循环。

- 5. 当然，如果我们真的需要一个计数器，可以通过在 FLWOR 表达式中添加 `at $i` 来获取，将其重写为 `for $seq at $i in 1 to 6`。如前所述，此处的关键字 `at` 会创建一个位置变量，包含序列中某项的位置。

- 6. 请参阅 www.w3.org/TR/xquery-31/#dt-bindings-sequence。

- 7. 具体来说，如果将段落中单词序列绑定到变量 `$words`，则表达式 `fn:sum($words ! string-length()) div fn:count($words)` 将得出答案。如果你想研究一个现实世界（但更复杂）的折叠函数示例，请查看 Luhn 算法的 XQuery 实现：https://gist.github.com/CliffordAnderson/5879867。什么是 Luhn 算法？你是否曾好奇过，网站在与银行核对之前如何知道你的信用卡号码是有效还是无效？这就是 Luhn 算法在实践中的应用；请参阅 https://en.wikipedia.org/wiki/Luhn_algorithm。我们的 XQuery 实现依赖于 `fn:fold-left()` 函数。

- 8. 此处我们将实际结果四舍五入到最近的百分位，因为实际数字有十八位小数。没有内置函数可以让我们四舍五入到最近的百分位。要将数字四舍五入到百分位，首先将其乘以 100，应用 `fn:round()` 函数（该函数四舍五入到最接近的没有小数部分的数字），然后再除以 100。

- 9. 这些数字是字母的 Unicode 码点——Unicode 标准赋予每个字符的唯一数字，用于排序等用途。

- 10. 也可以使用正则表达式来捕获首尾字母，而无需将其转换为码点。

- 11. 这不计算相邻元素之间的文本节点；这样会增加九个节点，但不会改变对函数的递归调用次数。

- 12. 有关 TEI 中规范化和标准化的更多信息，请参阅 https://tei-c.org/release/doc/tei-p5-doc/en/html/CO.html#COEDREG。

- 13. 提醒一下，本书不会详细介绍正则表达式，但请参阅上述关于该主题的参考著作：Friedl, 《精通正则表达式》。

## Chapter 9

- 1. 请参阅 www.w3.org/TR/XQuery-update-10。

- 2. 请参阅 www.w3.org/TR/XQuery-update-30。

- 3. 如果你需要回顾节点标识和进行节点比较，请参见第五章。

- 4. 请参阅 www.w3.org/TR/XQuery-update-30/#id-transform-with。如上所述，XQuery Update Facility 3.0 未成为推荐标准，并且并非每个 XQuery 处理器都实现了它。

- 5. 例如，在 BaseX 中，你必须输入命令 set WRITEBACK true，以便将更改提交回输入文件。

- 6. 这些条件的完整列表请参见 www.w3.org/TR/xquery-update-10/#id-errors。

- 7. 改编自 www.folgerdigitaltexts.org 的 Folger Digital Texts 版本。未给出常规引用，因为练习的重点是查找并添加正确的行号。

## Chapter 10

- 1. 有关完整规范，请参见 www.w3.org/TR/XPath-full-text-30。在我们推荐用于本书的处理器中，只有 BaseX 实现了全文规范。eXist 拥有其自身的特定于实现的全文搜索设施，在本书的配套网站中有所讨论。Saxon 没有全文搜索功能。话虽如此，所有三种实现都为下面前几个部分讨论的字符串搜索和模式匹配功能提供了出色的支持。

- 2. 请参见 www.w3.org/TR/xpath-functions-31/#string-match。

- 3. 将段落拆分为句子的“天真”方法示例，请参见 Joseph Wicentowski，“One Paragraph, Many Sentences”，joewiz.org，2013 年 6 月 29 日，https://joewiz.org/2013/06/29/one-paragraph-many-sentences/，以及生成的 XQuery 代码：https://gist.github.com/joewiz/5889711。有关正则表达式模式匹配“高亮”示例，请参见 Joseph Wicentowski，“XQuery’s Missing Third Function”，https://joewiz.org，2013 年 7 月 6 日，https://joewiz.org/2013/07/06/xqueries-missing-third-function/，以及生成的 XQuery 代码：https://gist.github.com/joewiz/59377897。

- 4. 实际上，XQuery Full Text 未指定处理器的标记化规则；这些规则取决于实现，这意味着你可能会在不同处理器之间遇到细微差异。

- 5. 请参见 www.w3.org/TR/xpath-full-text-30/#logical_ftoperators。

- 6. 所述文章摘自《美国对外关系系列》的在线版本；请参见 https://history.state.gov/historicaldocuments/frus1949.09/d372 和 https://history.state.gov/historicaldocuments/frus1947v07/d351。该系列的源 TEI XML 可在 https://github.com/HistoryAtState/frus 获取。

- 7. 请参见 www.w3.org/TR/xpath-full-text-30/#ftstemoption。

- 8. 请参见 www.w3.org/TR/xpath-full-text-30/#ftstopwordoption。

- 9. 有关 XQuery 和 XPath 全文 1.0 推荐标准，请参见 www.w3.org/TR/xpath-full-text-10。

## Chapter 11

- 1. 请参见 http://xqdoc.org。

- 2. 有关这些标记的完整描述，请参见 http://xqdoc.org/xqdoc_comments_doc.html。

- 3. 这是 Saxon 在 oXygen XML Editor 中生成的错误。

- 4. 请参见 www.w3.org/TR/xquery-31/#id-errors。

- 5. 请参见 https://github.com/wcandillon/xqlint。linter 的概念可以追溯到 Unix 和 C 编程语言。根据 Wikipedia 中的条目，“该术语源自羊毛中发现的不想要的纤维和绒毛的名称。”请参见 https://en.wikipedia.org/wiki/Lint_(software)。典型的 linter 不仅会标记实际错误，还会警告你可能导致错误的不良编码实践。

- 6. 请参见 https://twitter.com/wcandillon/status/447391001553154049。

- 7. 请注意，eXist 的 eXide 和 Atom 包使用 XQLint 来补充 eXist 的原生验证，因此你可以立即获得带有 XQLint 提示的反馈，无需单独运行它。

- 8. 请参见 www.w3.org/TR/xpath-functions-31/#func-error。

- 9. 请参见 www.w3.org/TR/xpath-functions-31/#ERRFORE0000。

- 10. 请参见 www.w3.org/TR/xquery-31/#id-dt-catch。

- 11. 请参见 www.w3.org/TR/xpath-functions-30/#ERRFODC0002。

## Chapter 12

- 1. Priscilla Walmsley 的出色 FuncTX 库是这一规则的显著例外。

- 2. 将基于 XQuery 的应用程序或库分发为易于安装的包的拟议标准是 XPath Packaging System。EXPath 包的文件扩展名为 .xar。有关规范，请参见 http://expath.org/spec/pkg，并查看 XQuery 处理器的文档，以了解对该格式的支持以及浏览可用包的方法。

- 3. 你可能会发现你的 XQuery 处理器能够调用另一种语言的函数。我们不会在这里介绍这些技术，但如果你计划编写需要直接与另一种语言交互的库，应该查看 XQuery 处理器的文档。

- 4. 因此，这种异步通信风格的名称为 AJAX，即异步 JavaScript 和 XML。

- 5. JSON 现在是由 ECMA 维护的标准；请参见 https://ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf。

- 6. JSON 对象和 XQuery 映射之间存在一些差异。在 JSON 对象中，键必须是字符串，而 XQuery 允许键为整数或其他数据类型。如果你计划与 JavaScript 互操作，应谨慎对待 XQuery 中较宽松的限制。此外，虽然 XQuery 映射和数组可以愉快地存储来自 XDM 的任何数据类型的值（包括 XML 节点和函数），但 JSON 不原生支持许多 XDM 数据类型。例如，XML 节点将被序列化为 JSON 字符串。

- 7. 在 JSON 中，只有引号、反斜杠和某些控制序列需要转义。转义正斜杠也是可选的，因此你有时可能会遇到 URL 中带有转义正斜杠的 JSON 字符串。

- 8. 请参见 www.w3.org/TR/xpath-functions-31/#func-json-doc。

- 9. 请参见 https://en.wikipedia.org/wiki/Unix_time。

- 10. 有关构造函数的完整列表，请参见 www.w3.org/TR/xpath-functions-31/#constructor-functions-for-xsd-types。

- 11. 请参见 www.w3.org/TR/xpath-functions-31/#formatting-dates-and-times。

- 12. 我们感谢 Gunther Rademacher 提出此建议；请参见 https://twitter.com/_Gunther_/status/770338857984327680。

- 13. 正如本段中斜体术语的数量所暗示的那样，序列化在 XQuery 和 XSLT 中非常重要，以至于有其自己的规范：XQuery 和 XSLT 序列化 3.1，发布于 www.w3.org/TR/xslt-xquery-serialization-31。该规范列出了各种序列化方法及其伴随选项。总而言之，主要的序列化方法是 XML、HTML、JSON、文本和“adaptive”——后者是 XDM 项目类型完整范围的原生表示。缩进选项允许你指定结果是否应重新格式化或“pretty-printed”——即添加额外的空格和换行符——以提高结果的可读性。在 Web 上下文中，使用 media-type 选项甚至可以帮助你的 XQuery 告诉访问者的 Web 浏览器是显示原始 XML 还是将结果呈现为 HTML。


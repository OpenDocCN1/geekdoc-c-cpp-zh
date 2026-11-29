
## 术语表

**Ajax** 是 *异步 JavaScript 和 XML* 的缩写，是一种 JavaScript Web 编程风格：向服务器发出请求，并在不离开当前网页的情况下，稍后处理响应（通常为 XML，但不一定非得是 XML）。

**数组** 一组值，从 0 开始索引。真正的 JavaScript 数组具有 *length* 属性，如果脚本为其赋值，数组会扩展或收缩。

**字符** 一个命名的符号，例如 PLUS SIGN（加号）、MUSICAL SYMBOL F CLEF（音乐符号 F 谱号）、CHEROKEE LETTER QUV（切罗基字母 QUV）或 WHITE CHESS KNIGHT（白色国际象棋骑士）。不要将字符与 *字形* 混淆，字形是字符的图形表示。例如，两个不同的字母 LATIN CAPITAL LETTER P（拉丁大写字母 P）和 CYRILLIC CAPITAL LETTER ER（西里尔大写字母 ER）都可以用字形 P 表示；类似地，不同的字符 GREEK CAPITAL LETTER SIGMA（希腊大写字母 SIGMA）和 N-ARY SUMMATION（N 元求和）都可以用字形 Σ 表示。

**字符集** 字符的集合，每个字符都标记有一个唯一的整数，称为其 *码点*。例如，在 Unicode 字符集中，字符 CYRILLIC SMALL LETTER YU（西里尔小写字母 YU）的码点为 44E（十六进制）。当今常用的字符集有 Unicode、ASCII 和 ISO-8859-1。

**构造函数** 创建新对象的函数。

**DOM** 是 *文档对象模型* 的缩写，它将网页的结构和内容表示为一个 JavaScript 对象。

**事件** 诸如页面加载、按钮按下或按键之类的动作，脚本可能希望对其作出响应。

**表达式** 一段会被求值的代码。

**函数** 可被调用的代码，通常带有参数。与某些语言不同，JavaScript 将函数视为可以赋给变量并作为参数传递给其他函数的值。

**循环** 一段会被多次执行的代码，直到某个条件变为真（或假——但仔细想想，这基本上是一回事）。

**对象** 由命名属性组成的值。

**原型** 一个持有属性的对象，这些属性旨在由多个相似对象共享。

**脚本** 一系列旨在作为单个单元执行的语句。

**语句** 脚本中的一个执行单元。JavaScript 语句包括空语句、变量声明、求值、块、*if*、*for*、*while*、*continue*、*break*、*return*、*with*、*switch*、*throw* 和 *try*。

**字符串** 文本值。字符串可以看作符号或字符的序列。因此它们具有长度，并且字符串中的单个字符可以通过从零开始的数字索引访问。

**类型** 特定的一组值。JavaScript 中的所有值都属于六种类型之一：undefined、null、Boolean、number、string 或 object。

**Unicode** 一种国际标准化字符集，包含数十万个字符。它是 JavaScript 的原生字符集。

**变量** 值的命名“容器”。变量可以通过为其赋新值来更新。

![](img/8b2f777e78c0b5f77130ace12a52e3b1_100_0.png)

## 参考文献

- [Cro01] Douglas Crockford。JavaScript：世界上最被误解的编程语言。http://javascript.crockford.com/javascript.html，2001。访问于 2008 年 5 月 24 日。
- [Cro02] Douglas Crockford。JSLint：JavaScript 验证器。http://www.jslint.com/，2002。访问于 2008 年 8 月 4 日。
- [Cro08a] Douglas Crockford。JavaScript：好的部分。O'Reilly Media，2008。
- [Cro08b] Douglas Crockford。JavaScript：世界上最被误解的编程语言已成为世界上最流行的编程语言。http://javascript.crockford.com/popular.html，2008。访问于 2008 年 5 月 24 日。
- [ECM99] ECMA。标准 ECMA-262，ECMAScript 语言规范，第 3 版。ECMA International，1999 年 12 月。http://www.ecma-international.org/publications/standards/Ecma-262.htm。
- [Fla06] David Flanagan。JavaScript：权威指南，第 5 版。O'Reilly Media，2006。
- [Sco05] Michael L. Scott。编程语言实用学。Morgan Kaufmann，2005。
- [Spo06] Joel Spolsky。你的编程语言能做到这一点吗？http://www.joelonsoftware.com/items/2006/08/01.html，2006。访问于 2008 年 5 月 31 日。
- [Uni06] Unicode 联盟。*Unicode 标准，第 5.0 版*。Addison-Wesley Professional，2006。
- [Uni08] Unicode, Inc.。Unicode 字符代码表。http://www.unicode.org/charts，2008。访问于 2008 年 6 月 13 日。

## 索引

- 活动对象，31，51
- Ajax，73
- 参数，30
- 算术运算符，*参见数值运算符*
- 数组，21
- 赋值，19
- 异步 JavaScript 和 XML，*参见 Ajax*
- 布尔表达式，14
- 布尔运算符，14
- *break 语句*，23，25
- 闭包，37
- 码点，16
- 注释，5，56
- 条件执行，*参见 if 语句*
- 构造函数，46
- *continue 语句*，25
- CSS，65
- 文档对象模型，*参见 DOM*
- DOM，57
  - 事件，*参见事件*
- DRY，35
- 动态 HTML，56
- 转义序列，17
- 事件，58，65
  - 处理程序，65，66，78，80
  - 对象，67
  - onblur，68
  - onclick，66
  - onkeypress，68
  - onmousedown，69
  - onmousemove，69
  - onmouseout，69
  - onmouseover，69
  - onmouseup，69
  - onreadystatechange，77
- 表达式，13
  - 布尔，*参见布尔表达式*
  - 条件，23
  - 数值，*参见数值表达式*
  - 字符串，*参见字符串表达式*
    - 转义序列，*参见转义序列*
- *for 语句*，7，24
- 函数，29，56
  - 参数，*参见参数*
  - 作为参数，35
  - 函数体，29
  - 内置
    - alert，2，4，7，51
    - clearInterval，73
    - clearTimeout，73
    - parseFloat，51，63
    - parseInt，51
    - prompt，4，7
    - setInterval，72
    - setTimeout，72
    - toLowerCase，4
    - toUpperCase，4
  - 调用者，30
    - 闭包，参见闭包
    - 参数，参见参数
    - 结果，参见 return 语句
  - 函数语句，35
- 全局对象，51
- 十六进制，16
- HTML，56
- if 语句，22
- Infinity，51
- 整数，16
- 循环，7，23
- 内存泄漏，43
- NaN，16，51
- null，13，19，43，45
- 数值表达式，14
- 数值运算符，15
- 对象，7，41
  - 内置，49，71
    - Array，49，51
    - Boolean，49，51
    - Date，49，51
    - document，51，58
    - Error，49
    - Function，4，49，51
    - Math，4，15，49
    - navigator，71
    - Number，49
    - Object，49，51
    - RegExp，49
    - screen，51，71
    - String，49
    - window，51，71
    - XMLHttpRequest，75
  - 构造函数，参见构造函数
  - 全局对象，参见全局对象
  - 字面量，41，43
  - 表示法，41
  - 属性，41
  - 原型，参见原型
  - 值，43
- 运算符
  - 算术，参见数值运算符
  - 布尔，参见布尔运算符
  - 数值，参见数值运算符
  - 字符串，参见字符串运算符
- 参数，29
- 原型，44
- 正则表达式，49
- 保留字，21
- return 语句，30
- 作用域，31
  - 作用域链，33，51
- 语句，22
  - break，参见 break 语句
  - continue，参见 continue 语句
  - 声明，22
  - 表达式，22
  - for，参见 for 语句
  - 函数语句，参见函数语句
  - if 语句，参见 if 语句
  - return，参见 return 语句
  - while，参见 while 语句
- 字符串，16
- 字符串表达式，16
- 字符串运算符，18
- *switch 语句*，23
- *switch 语句*，78
- *this*，46，67
- 类型转换，18
- undefined，13，19，21，31，51
  - undefined
    - 参数，31
    - 从函数返回，30
- Unicode，16
- 变量，19
  - 局部，32
  - 顶层，32，51
- *while 语句*，23


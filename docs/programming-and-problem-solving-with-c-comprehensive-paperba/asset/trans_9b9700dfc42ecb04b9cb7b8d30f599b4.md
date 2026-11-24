

## 10.8 引用类型

根据图 10.7，只剩下一个内置类型：引用类型。与指针变量一样，引用变量包含其他变量的地址。语句

```
int& intRef;
```

声明 intRef 是一个可以包含 int 变量地址的变量。以下是声明引用变量的语法模板：

```
ReferenceVariableDeclaration

{ DataType& Variable ;
  DataType& Variable , &Variable ... ; }
```

虽然引用变量和指针变量都包含数据对象的地址，但它们之间存在两个根本区别。首先，解引用和取地址运算符（*和 &）不用于解引用引用变量。引用变量声明后，编译器会不可见地解引用该引用变量的每一次出现。如果你对引用变量使用 * 或 &，它反而会应用到该变量引用的对象上。

### 使用引用变量

```
int gamma = 26;
int& intRef = gamma;
// intRef is a reference
// variable that points
// to gamma

intRef = 35;
// gamma == 35

intRef = intRef + 3;
// gamma == 38
```

### 使用指针变量

```
int gamma = 26;
int* intPtr = &gamma;
// intPtr is a pointer
// variable that points
// to gamma

*intPtr = 35;
// gamma == 35

*intPtr = *intPtr + 3;
// gamma == 38
```

有些程序员喜欢将引用变量视为另一个变量的别名。在前面的代码中，我们可以将 intRef 视为 gamma 的别名。在声明中初始化 intRef 后，我们对 intRef 所做的一切实际上都发生在 gamma 上。

引用变量和指针变量之间的第二个区别在于，编译器将引用变量视为常量指针。因此，该变量的值在初始化后不能重新赋值。也就是说，我们不能将 intRef 赋值为指向另一个变量。任何此类尝试都只是将新值赋给 intRef 指向的变量。还应注意，引用变量不能初始化为 0 或 NULL；引用必须指向实际存在的东西。相比之下，指针可以设置为 NULL 以指示它不指向任何东西。

到现在，你可能已经注意到，C++ 语言中和号（&）有多种含义。为了避免错误，识别这些不同含义至关重要。下表总结了和号的不同用法。请注意，前置运算符位于其操作数之前，中置运算符位于其操作数之间，后置运算符位于其操作数之后。

| 位置 | 用法 | 含义 |
|---|---|---|
| 前置 | &Variable | 取地址操作 |
| 中置 | Expression & Expression | 按位与操作（参见附录 B） |
| 中置 | Expression && Expression | 逻辑与操作 |
| 后置 | DataType& | 数据类型（具体为引用类型）例外：要声明两个引用类型变量，& 必须附加到每个变量名：int &var1, &var2; |

## 问题解决案例研究

### 文本风格分析

问题：本章早些时候，我们重写了“富有的叔叔”案例研究程序，将模块实现为函数。原程序的案例研究后续练习引起了你的兴趣，因此你决定修改并增强该程序。你不再计算字符组的百分比，而只显示计数。你还将确定平均单词长度和平均句子长度。因为你刚刚学习过枚举类型，所以你决定使用这些构造重新设计。

讨论：第 7 章中案例研究后续练习的答案表明，新行数、标点符号和空格的数量可以很好地近似单词数量。但是，如果这些字符连续出现，则只应将第一个计为单词结束符号。你可以使用一个布尔变量 endOfWord，在找到单词结束符号时将其设置为 true。仅当 endOfWord 为 false 时才递增单词计数器，之后将 endOfWord 设置为 true。读取字母数字字符时，将 endOfWord 设置为 false。

输入：从键盘读取名称的文件上的文本。

输出：一个表格，给出从键盘读取名称的文件，显示以下值：

- 字母数字字符总数
- 大写字母数量
- 小写字母数量
- 数字数量
- 被忽略的字符数量
- 单词数量
- 句子数量
- 平均单词长度
- 平均句子长度

main 和 OpenFiles 模块与软件维护案例研究中的修改版本几乎相同，将发生变化的是 IncrementCounters 模块。

增加计数器：在“富有的叔叔”程序中，你使用 if 和 Switch 语句的组合来确定字符属于哪个类别。在修订版程序中，你将使用带有枚举类型标签的 Switch 语句。类别包括大写、小写、数字、单词结束、句子结束和忽略。

```
enum Features {UPPER, LOWER, DIGIT, EOW, EOS, IGNORE};
```

此模块是必须设置 endOfWord 开关的地方。声明时应将其设置为 false，找到单词结束符号时设置为 true，找到字母数字字符时重置为 false。为了使此过程正常工作，endOfWord 必须标记为静态变量。请回顾，静态变量是从一次调用到下一次调用都保持其值的局部变量。

| IncrementCounters (输入/输出 counters, character) | 第 1 级 |
|---|---|
| 将 (静态) endOfWord 设置为 false | |
| SWITCH (Decode(character)) | |
| UPPER : 递增 counters 大写 | |
| 将 endOfWord 设置为 false | |
| LOWER : 递增 小写 | |
| 将 endOfWord 设置为 false | |
| DIGIT : 递增 数字 | |
| 将 endOfWord 设置为 false | |
| EOW : IF NOT endOfWord | |
| 递增 word | |
| 将 endOfWord 设置为 true; | |
| EOS: 递增 sentence | |
| IGNORE: 递增 ignore | |

解码：此模块接受一个字符，并返回其所属类别的枚举类型。我们可以使用原始版本的部分算法，添加单词结束和句子结束的代码。

| Decode(输入: character) | |
|---|---|
| 输出: 函数值--Features | |
| IF isupper(character) | |
| 返回 UPPER | |
| ELSE IF islower(character) | |
| 返回 LOWER | |
| ELSE IF isdigit(character) | |
| 返回 DIGIT | |
| ELSE SWITCH (character) | |
| '.' : | |
| '?' : | |
| 't' : 返回 EOS | |
| . . . | |
| . . . | |
| . . . | |
| . . . | |
| . . . | |
| 'n' : 返回 EOW; | |
| 返回 IGNORE; | |

请注意，可以在最后一个 else 子句中使用 Switch 语句，因为字符可以用作标签。如果前两个都不匹配，控制流将进入第三个情况，其旁边有一个 return，导致执行跳转到 Switch 语句的末尾。第四到第七个标签也是如此，它们流入最后一个标签，其旁边有一个 return。

当你查看此算法时，你会意识到句子结束标记也是单词结束标记！然而，你也希望保持计数分开。你决定在 CalculateAndPrint 模块中通过将句子数添加到单词数来处理此问题。

| CalculateAndPrint (输入/输出: table, 输入: counters) | 第 1 级 |
|---|---|
| 将 totalAlphaNum 设置为 counters.uppercase + counters.lowercase + counters.digit | |
| 在表上打印 "字母数字字符总数: " totalAlphaNum | |
| 在表上打印 "大写字母数量: " counters.uppercase | |
| 在表上打印 "小写字母数量: " counters.lowercase | |
| 在表上打印 "数字数量: " counters.digit | |
| 在表上打印 "被忽略的字符数量: " counters.ignore | |
| 将 counters.word 设置为 counters.word + counters.sentence | |
| 在表上打印 "单词数量: " counters.word | |
| 在表上打印 "句子数量: " counters.sentence | |
| 在表上打印 "平均单词长度: " float(totalAlphaNum)/counters.word | |
| 在表上打印 "平均句子长度: " float(counters.word)/counters.sentence | |

"CalculateAndPrint" 有点长。我们将该函数命名为 PrintTable 代替。


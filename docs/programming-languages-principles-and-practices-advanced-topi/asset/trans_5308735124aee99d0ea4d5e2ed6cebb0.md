

```
sentence => noun-phrase verb-phrase . (rule 1)
    => article noun verb-phrase . (rule 2)
    => the noun verb-phrase . (rule 3)
    => the girl verb-phrase . (rule 4)
    => the girl verb noun-phrase . (rule 5)
    => the girl sees noun-phrase . (rule 6)
    => the girl sees article noun . (rule 2)
    => the girl sees a noun . (rule 3)
    => the girl sees a dog . (rule 4)
```

图 6.3 使用图 6.2 的语法进行的推导

相反，我们可以从句子“the girl sees a dog.”开始，沿着图 6.3 的推导逆向推导，直到得到 sentence，从而证明该句子在该语言中是合法的。

图 6.2 的简单语法已经体现了编程语言语法的大部分特性。请注意，不能仅仅因为 sentence 是合法的就认为它在现实生活中有意义。例如，“the dog pets the girl.”是一个无意义但合法的句子。请注意，此示例还包含一个微妙的错误：句首的冠词应大写。这种属性（称为位置属性）很难使用上下文无关文法表示。此外，我们在前面的句子中在词符之间加了空格，但语法并未指定这些空格是否必要（我们本可以轻易地写成“thegirlseesadog.”）。这个问题留给扫描器处理，扫描器会消耗空白字符并识别单个词符或单词，如前一节所述。（另见练习 6.9。）最后，语法也未指定输入格式的其他要求，例如句子后面应跟某种终止符（如换行符或文件结束标记）。偶尔，我们需要在语法中明确此后一种条件，编写如下规则：

```
input -> sentence $
```

以表示句子后面应跟某种结束标记。该标记由美元符号表示，可能需要也可能不需要显式生成。

让我们花点时间，对迄今讨论的主题制定一些非正式定义。

上下文无关文法由一系列语法规则组成。这些规则又由左侧的单个短语结构名称、元符号“->”以及右侧的项目序列组成，右侧项目可以是符号或其他短语结构名称。短语结构的名称（如 sentence）称为非终结符，因为它们会被分解为更多短语结构。单词或词符符号也称为终结符，因为它们无法再分解。语法规则也称为产生式，因为它们使用推导“产生”语言的字符串。如果产生式仅使用元符号“->”和“|”给出，则称为巴克斯-瑙尔范式（BNF）。（有时也允许使用括号来分组。）

上下文无关文法还有一个特殊的非终结符，称为起始符号，如前所述。该非终结符代表被定义的整个顶层短语（如句子或程序），是所有推导开始的符号。上下文无关文法定义了一种语言，称为**文法的语言**。这种语言是所有以起始符号开始并以终结符字符串结束的推导所能得到的终结符字符串集合。

图 6.2 包含七个终结符（“girl”、“dog”、“sees”、“pets”、“the”、“a”、“and”和“.”）、六个非终结符和六个产生式。该文法定义的语言也是有限的，意味着该语言中只能推导出有限个句子（参见练习 6.8），但一般来说，由文法定义的语言并非有限。

通常，上下文无关文法中的产生式数量与非终结符数量相同，尽管可以通过分别写出每个选择来消除“|”元符号，例如：

```
noun → girl
noun → dog
```

在这种情况下，每个非终结符对应的产生式数量等于选择的数量。

为什么这样的文法是**上下文无关**的？简单的原因是，非终结符单独出现在产生式的左侧。这意味着，无论非终结符出现在何处，都可以用右侧的任何选择替换它。换句话说，不存在仅允许某些替换发生的**上下文**。例如，在刚才讨论的文法中，只有当主语是“girl”时才使用动词“pets”是有意义的；这可以被视为一种上下文敏感性。我们可以通过允许上下文字符串出现在语法规则的左侧来编写上下文相关文法。一些作者认为上下文敏感性纯粹是句法问题。然而，我们将采用这样的观点：任何无法使用上下文无关文法表达的内容都是语义问题，而非句法问题。（即使某些*可以*表示为上下文无关文法的内容，通常也最好留给语义描述，因为它们涉及编写许多额外的产生式；参见练习 6.30。）

作为上下文敏感性的示例，请回顾，在前面的文法中，句首的冠词应大写。一种做法是将第一条规则重写为：

```
sentence → beginning noun-phrase verb-phrase .
```

然后添加上下文相关规则：

```
beginning article → The | A
```

现在推导过程如下所示：

```
sentence => beginning noun-phrase verb-phrase . (new rule 1)
=> beginning article noun verb-phrase . (rule 2)
=> The noun verb-phrase . (new context-sensitive rule)
=> ...
```

上下文无关文法已被形式语言理论家广泛研究，现在已被充分理解，因此用 BNF 形式表示任何编程语言的语法是自然而然的。确实，这样做使编写该语言的翻译器更加容易，因为分析阶段可以自动化，如你将在第 6.6 节中学到的。

上下文无关文法在编程语言中的一个典型简单示例是图 6.4 中给出的带加法和乘法的简单整数算术表达式描述。

```
expr → expr + expr | expr * expr | ( expr ) | number
number → number digit | digit
digit → 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```

图 6.4 简单整数算术表达式文法

请注意规则的递归性质：表达式可以是两个表达式的和或积，每个表达式本身也可以是和或积。当然，最终此过程必须通过选择 number 选项来停止，否则我们永远无法得到终结符字符串。

还要注意，number 规则中的递归用于生成重复的数字序列。例如，数字 234 的构造过程如图 6.5 所示。

```
number => number digit
=> number digit digit
=> digit digit digit
=> 2 digit digit
=> 23 digit
=> 234
```

图 6.5 使用图 6.4 的文法对数字 234 进行的推导

如前一节所述，此过程实际上可以由扫描器执行，因为它只处理字符序列。事实上，上述文法的终结符仅为单字符词符，如 + 和 9，且忽略空白问题。我们将在第 6.7 节回到此问题，但为求简单，我们暂时忽略扫描问题。

作为 BNF 文法的更复杂示例，图 6.6 显示了 C 语言 BNF 描述的开头部分。

```
translation-unit → external-declaration
| translation-unit external-declaration
external-declaration → function-definition | declaration
function-definition → declaration-specifiers declarator
declaration-list compound-statement
| declaration-specifiers declarator compound-statement
| declaration-list compound-statement
| declarator compound-statement
declaration → declaration-specifiers ';'
| declaration-specifiers init-declarator-list ';'
init-declarator-list → init-declarator
```

图 6.6 C 语言的部分 BNF（改编自 Kernighan 和 Ritchie [1988]）（续）


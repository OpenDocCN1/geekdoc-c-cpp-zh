

为了体会编码过程的滋味，让我们根据规则开发几个方法。第一个是subprogramBody，它处理由顶层规则定义的短语。EBNF规则出现在方法头上方的注释中。

```
/*
subprogramBody =
    subprogramSpecification "is"
    declarativePart
    "begin" sequenceOfStatements
    "end" [ <procedure> identifier ] ";"
*/
private void subprogramBody(){
    subprogramSpecification();
    accept(Token.IS, "'is' expected");
    declarativePart();
    accept(Token.BEGIN, "'begin' expected");
    sequenceOfStatements();
    accept(Token.END, "'end' expected");
    if (token.code == Token.ID){
        token = scanner.nextToken();
    }
    accept(Token.SEMI, "'semicolon expected'");
}
```

可以看出，这个方法通常调用accept方法来处理终结符（或标记），并调用另一个解析方法来处理非终结符（或短语）。其中有一个if语句，用于处理EBNF中[]符号括起来的可选标识符。

我们接下来的两个方法协作来处理基本声明。

```
/*
declarativePart = { basicDeclaration }
*/
private void declarativePart(){
    while (basicDeclarationHandles.contains(token))
        basicDeclaration();
}

/*
basicDeclaration = objectDeclaration | numberDeclaration
                | typeDeclaration | subprogramBody
*/
private void basicDeclaration(){
    switch (token.code){
        case NumberID:
            numberOrObjectDeclaration();
            break;
        case Token.TYPE:
            typeDeclaration();
            break;
        case Token.PROC:
            subprogramBody();
            break;
        default: fatalError("error in declaration part");
    }
}
```

声明部分由零个或多个基本声明组成。因此，`declarativePart`方法必须在一个循环中调用`basicDeclaration`方法。只要当前标记是基本声明处理程序集合的成员，这个循环就会继续运行，这些处理程序是可以开始一个基本声明的四种不同类型的标记。然后，`basicDeclaration`方法根据句柄或当前标记决定处理哪种类型的基本声明。自然，每个声明的实际处理就是将工作推给另一个解析方法。

我们在此展示的最后一个解析方法属于表达式处理部分。一个简单表达式由一个可选的一元加法运算符后跟一个项组成。然后，该项后面跟着零个或多个二元加法运算符和项的对。

```
/*
simpleExpression =
[ unaryAddingOperator ] term { binaryAddingOperator term }
*/
private void simpleExpression(){
    if (addingOperator.contains(token))
        token = scanner.nextToken();
    term();
    while (addingOperator.contains(token)){
        token = scanner.nextToken();
        term();
    }
}
```

同样，语法中的一个选项转化为方法中的一个`if`语句。在这里，实际上有两个选项（两个一元加法运算符），但通过测试当前标记是否属于一组标记来简化代码。同样的技术用于控制进入`while`循环，以处理第一个项之后的零个或多个项目。还要注意，在找到每个可选标记后，通过调用`Scanner`方法`nextToken()`将其从输入流中消耗掉。这将保证解析方法`term`在开始处理时看到适当的标记。

其余解析方法的开发留给读者作为练习。虽然这些方法数量众多，但它们的结构简单且相当规则。你可以以自顶向下的方式编写它们，如果你想在完成所有方法之前测试代码，可以为许多方法使用桩。如果你这样做，请务必使用只练习你已完成的方法的示例TinyAda程序。然后，你应该使用练习其错误检测能力的TinyAda程序来测试任何已完成的方法。

## 练习

- 6.1
  - (a) C编程语言通过为字符使用单引号、为字符串使用双引号来区分字符常量和字符串常量。因此，'c'是字符c，而"c"是由单个字符c组成的长度为1的字符串。你认为做出这种区分的原因是什么？这有用吗？
  - (b) 另一方面，Python对字符和字符串都使用双引号（因此，"c"既可以是字符也可以是字符串，具体取决于上下文）。讨论这两种方法的优缺点。
- 6.2 在以下一种或多种语言中设计一个测试，以确定注释是否被视为空白：(a) C，(b) Java，(c) Ada，和 (d) Python。执行测试的结果是什么？
- 6.3 讨论在识别标记时忽略或要求“空白”（即空格、行尾和制表符）的优缺点。
- 6.4 许多编程语言（如C）不允许嵌套注释。为什么会有这个要求？Modula-2和少数其他语言允许嵌套注释。这有什么用处？
- 6.5
  - (a) 描述由以下正则表达式表示的字符串：
    [0-9]+((E|e)(\+|-)?[0-9]+)?
  - (b) 为C标识符编写一个正则表达式，该标识符由字母、数字和下划线字符_组成，并以字母或下划线开头。
- 6.6
  - (a) 在编程语言中，数值常量可以是有符号或无符号的（例如，123是无符号整数常量，但-123是有符号整数常量）。然而，有符号常量存在一个相关问题。描述它。（提示：考虑涉及减法的表达式。）
  - (b) 你能想到解决(a)部分问题的办法吗？
- 6.7 重写图6.1的扫描器程序，将扫描整数字面量的代码封装为一个函数。
- 6.8 在图6.2的简化英语语法中，只有有限多个合法句子。有多少个？为什么？
- 6.9
  - (a) 假设在图6.2的语法中完全忽略空白（如FORTRAN中那样），以至于句子可以写成例如"thegirlseesadog"。这个语法仍然可以解析吗？解释一下。
  - (b) 假设名词theorist和orator被添加到语法中，再次回答上一个问题。
- 6.10 将图6.6的BNF规则转换为EBNF。
- 6.11 向简单整数算术表达式的(a) BNF、(b) EBNF和(c) 语法图（图6.9、6.10和6.11）中添加减法和除法。确保赋予它们适当的优先级。

6.12 向图6.9或6.10的算术BNF或(b) EBNF中添加整数取余和幂运算。对取余运算使用%，对幂运算使用^。回顾一下，取余运算是左结合的，并与乘法具有相同的优先级，但幂运算是右结合的（并且优先级高于乘法，因此2 ^ 2 ^ 3 = 256，而不是64）。

6.13 一元负号可以以多种方式添加到图6.17或图6.18的算术表达式语法中。为每种情况修订BNF和EBNF，使其满足所述规则：
- (a) 每个表达式中最多允许一个一元负号，并且它必须出现在表达式的开头，因此-2 + 3是合法的（且等于1），-2 + (-3)是合法的，但-2 + -3不合法。
- (b) 在数字或左括号前最多允许一个一元负号，因此-2 + -3和-2 * -3是合法的，但--2和-2 + -3不合法。
- (c) 在数字和左括号前允许任意多个一元负号，因此上述所有情况都是合法的。

- 6.14 使用图6.17的语法，为以下算术表达式绘制分析树和抽象语法树：
  - (a) ((2))
  - (b) 3 + 4 * 5 + 6 * 7
  - (c) 3 * 4 + 5 * 6 + 7
  - (d) 3 * ((4 + 5)) * (6 + 7)
  - (e) (2 + (3 + (4 + 5)))

6.15 完成为6.2节英语语法编写的自顶向下递归识别器的伪代码，该工作已在6.6节开始。

6.16 将上一题的伪代码转换为C或你选择的其他编程语言的可运行识别器程序。（提示：这将需要一个扫描器将文本分离为标记字符串。）

6.17 修改上一题的程序，使其随机生成语法中的合法句子。（这将需要使用随机数生成器。）

6.18 修改图6.24的自顶向下递归计算器程序，使其使用图6.26的语法和图6.1的扫描器（这样计算器也能适当跳过空格）。

6.19 向(a)图6.24的计算器程序或(b)你对上一题的答案中添加减法和除法。

6.20 将练习6.12中描述的取余和幂运算添加到(a)图6.24的程序、(b)你对练习6.18的答案或(c)你对练习6.19的答案中。

6.21 修订图6.24的程序或你对前三道题中任意一道的答案（取余运算除外），以生成浮点答案，并使用以下修订的语法规则（EBNF）接受浮点常量：

```
... (rules for expr and term as before)
factor -> ( expr ) | decimal-number
decimal-number -> number [ . number ]
... (rules for number and digit as before)
```


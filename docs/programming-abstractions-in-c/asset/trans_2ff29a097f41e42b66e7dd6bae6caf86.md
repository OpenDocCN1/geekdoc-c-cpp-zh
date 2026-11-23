

表达式则为以下之一：

- 一个项
- 由运算符分隔的两个表达式

这种非正式定义可以直接翻译成以下语法，程序员称之为 BNF，即 Backus-Naur Form，以其发明者 John Backus 和 Peter Naur 命名：

```
E → T
E → E op E

T → integer
T → identifier
T → ( E )
```

在该语法中，像 E 和 T 这样的大写字母称为非终结符，代表一个抽象的语言类，例如表达式或项。特定的标点符号和斜体单词代表终结符，即出现在令牌流中的那些符号。显式终结符，例如最后一条规则中的括号，必须在输入中完全按原样出现。斜体单词代表符合其一般描述的令牌的占位符。因此，记法 integer 表示扫描器作为令牌返回的任何数字字符串。每个终结符对应扫描器流中恰好一个令牌。非终结符通常对应一个完整的令牌序列。

与本章前面“表达式的递归定义”一节中介绍的定义表达式的非正式规则一样，语法可用于生成解析树。就像那些规则一样，这种语法按原样编写是歧义的，可以为同一令牌序列生成多个不同的解析树。再次，问题在于该语法未考虑运算符的优先级，因此在构建解析器时不立即有用。

## 无优先级的解析

在考虑如何向语法添加优先级之前，有助于以更简单的方式思考绕过此问题。如果语言中没有优先级呢？这会让解析变得更容易吗？抛弃优先级并不像看起来那么疯狂。20世纪60年代，Ken Iverson 设计了一种名为 APL（A Programming Language 的缩写）的语言。与使用标准优先级规则不同，APL 运算符都具有相同的优先级，并严格按从右到左的顺序执行。因此，表达式

```
2 * x + y
```

在 APL 中被解释为如果写成

```
2 * (x + y)
```

这种优先级规则以其发明者命名，称为 Iversonian 优先级，至少在此情况下与传统的数学解释相悖。要在 APL 中恢复传统含义，你必须写成

```
(2 * x) + y
```

对于使用 Iversonian 优先级的语言，解析问题被证明要容易得多，主要是因为表达式的语法可以写成既无歧义又易于解析的形式：

```
E → T       T → integer
E → T op E  T → identifier
            T → ( E )
```

这种语法与前一节中介绍的歧义语法几乎相同。唯一的区别是规则

```
E → T op E
```

该规则规定，任何运算符的左操作数必须是一个简单项。

基于 Iversonian 表达式语法编写解析器只需将语法直接翻译成代码即可。对于每个非终结符，你编写一个遵循语法结构的函数。例如，读取表达式的任务分配给一个名为 readE 的函数，其结构遵循表达式的规则。要解析两种表达式形式中的任何一种，readE 函数必须首先调用 readT 函数读取一个项，然后检查下一个令牌是否为运算符。如果是，readE 会递归调用自身以读取运算符后面的表达式，并从各部分创建一个复合表达式节点。如果令牌不是运算符，readE 会调用 saveToken 将该令牌放回正在扫描的输入中，以便在递归结构的更高级别中读取。以类似的方式，readT 函数实现定义项的语法规则。readT 的代码首先读取一个令牌并确定它是表示整数、标识符还是带括号的表达式。如果是，readT 返回相应的表达式。如果令牌不符合这些可能性中的任何一种，则表达式非法。

结构为由语法指导的递归自调用函数集合的解析器称为递归下降解析器。用于具有 Iversonian 优先级的表达式的递归下降解析器的 readE 和 readT 函数出现在图 17-8 中。isOperator 函数只是检查其参数是否为定义的运算符之一。

![](img/0b1a45d6f24e03accf8c3b950de16661_762_0.png)

## 向解析器添加优先级

虽然前一节中介绍的 Iversonian 解析器说明了递归下降解析的技术，但它不以传统方式解释表达式，这有点令人不满意。不幸的是，编写支持传统数学优先级的无歧义语法超出了本文的范围。尽管如此，你仍可以将优先级的概念明确地纳入递归下降解析器的设计中。

作为起点，你可以通过编写一个函数来定义运算符的优先级，该函数为每个合法运算符返回一个数值优先级，如下所示：

```
int precedence(string token) {
    if (token == "") return 1;
    if (token == "+" || token == "-") return 2;
    if (token == "*" || token == "/") return 3;
    return 0;
}
```

为每个运算符分配优先级值后，你可以扩展 readE 的定义，使其将当前优先级作为参数。只要它遇到的运算符优先级高于当前优先级，readE 就可以创建相应的复合表达式节点，然后循环回去检查下一个运算符。当 readE 遇到输入末尾或其优先级小于或等于当前级别优先级的运算符时，它只需返回到下一更高级别，在那里生效的优先级更低。因此，修订后的 readE 函数的代码如下：

```
Expression *readE(TokenScanner & scanner, int prec) {
    Expression *exp = readT(scanner);
    string token;
    while (true) {
        token = scanner.nextToken();
        int newPrec = getPrecedence(token);
        if (newPrec <= prec) break;
        Expression *rhs = readE(scanner, newPrec);
        exp = new CompoundExp(token, exp, rhs);
    }
    scanner.saveToken(token);
    return exp;
}
```

parser.cpp 模块的完整代码出现在图 17-9 中。parser.h 接口未列出，但导出 parser.cpp 中的每个函数。

## 图 17.9 解析器模块的实现

```
/*
 * File: parser.cpp
 * *
 * Implements the parser.h interface.
 */
#include <iostream>
#include <string>
#include "error.h"
#include "exp.h"
#include "parser.h"
#include "strlib.h"
#include "tokenscanner.h"
using namespace std;

/*
 * Implementation notes: parseExp
 * *
 * This code just reads an expression and then checks for extra tokens.
 */
Expression *parseExp(TokenScanner & scanner) {
    Expression *exp = readE(scanner, 0);
    if (scanner.hasMoreTokens()) {
        error("parseExp: Found extra token: " + scanner.nextToken());
    }
    return exp;
}

/*
 * Implementation notes: readE
 * *
 * Usage: exp = readE(scanner, prec);
 * *
 * This version of readE uses precedence to resolve the ambiguity in
 * the grammar. At each recursive level, the parser reads operators and
 * subexpressions until it finds an operator whose precedence is greater
 * than the prevailing one. When a higher-precedence operator is found,
 * readE calls itself recursively to read in that subexpression as a unit.
 */
Expression *readE(TokenScanner & scanner, int prec) {
    Expression *exp = readT(scanner);
    string token;
    while (true) {
        token = scanner.nextToken();
        int newPrec = precedence(token);
        if (newPrec <= prec) break;
        Expression *rhs = readE(scanner, newPrec);
        exp = new CompoundExp(token, exp, rhs);
    }
    scanner.saveToken(token);
    return exp;
}


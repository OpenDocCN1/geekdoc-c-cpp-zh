
在同一程序中，这些字符串字面量引用同一个字符串实例。例如，以下代码产生的输出为

```
class Test
{
    static void Main() {
        object a = "hello";
        object b = "hello";
        System.Console.WriteLine(a == b);
    }
}
```

是 True，因为这两个字面量引用同一个字符串实例。

> 约瑟夫·阿尔巴哈里 此优化称为字符串驻留。字符串驻留的好处之一是减小已编译程序集的大小，因为重复的字符串字面量被提取出来。

在前面的示例中，a 和 b 被声明为 object 类型，这强制后续比较使用 object 的引用类型相等语义。如果 a 和 b 被声明为 string 类型，则比较将绑定到 string 的 == 运算符，当字符串内容相同时该运算符求结果为 true——即使它们引用不同的底层对象。

## 2.4.4.6 null 字面量

null-literal:
null

null 字面量可以隐式转换为引用类型或可空类型。

> 埃里克·利珀特 null 字面量表达式本身没有类型。

## 2.4.5 运算符和标点符号

有几种运算符和标点符号。运算符用于表达式中，以描述涉及一个或多个操作数的操作。例如，表达式 a + b 使用 + 运算符将两个操作数 a 和 b 相加。标点符号用于分组和分隔。

- 运算符或标点符号：以下之一
- { } [ ] ( ) . , : ;
- + - * / % & | ^ ! ~
- = < > ? ?? :: ++ -- && ||
- -> == != <= >= += -= *= /= %=
- &= |= ^= <<= >>= =>

- *右移*：
- > >

- *右移赋值*：
- > > =

在 *右移* 和 *右移赋值* 产生式中的竖线用于指示，与句法语法中的其他产生式不同，标记之间不允许存在任何字符（甚至不允许空白字符）。这些产生式受到特殊处理，以便能够正确处理 *类型参数列表*（§10.1.3）。

## 2.5 预处理指令

> **比尔·瓦格纳** 本节展示了 C 语言的传统如何深刻影响现代开发。我极少（如果有的话）使用任何预处理指令——但我只能想象，如果 C# 没有包含一组强大的预处理指令，会引发多大的批评风暴。

预处理指令提供了有条件地跳过源文件部分、报告错误和警告条件以及划分源代码不同区域的功能。“预处理指令”这一术语仅用于与 C 和 C++ 编程语言保持一致。在 C# 中，没有单独的预处理步骤；预处理指令作为词法分析阶段的一部分进行处理。

- *预处理指令*：
- *预处理声明*
- *预处理条件*
- *预处理行*
- *预处理诊断*
- *预处理区域*
- *预处理 pragma*

可用的预处理指令如下：

- #define 和 #undef，分别用于定义和取消定义条件编译符号（§2.5.3）。
- #if、#elif、#else 和 #endif，用于有条件地跳过源代码的部分（§2.5.4）。
- #line，用于控制错误和警告的行号（§2.5.7）。
- #error 和 #warning，分别用于发出错误和警告（§2.5.5）。
- #region 和 #endregion，用于显式标记源代码的部分（§2.5.6）。
- #pragma，用于向编译器指定可选的上下文信息（§2.5.8）。

预处理指令始终占据源代码的单独一行，并且始终以 # 字符和预处理指令名称开头。# 字符之前以及 # 字符与指令名称之间可以出现空白字符。

包含 #define、#undef、#if、#elif、#else、#endif 或 #line 指令的源行可以以单行注释结尾。包含预处理指令的源行不允许使用分隔注释（/* */ 风格的注释）。

预处理指令不是标记，也不是 C# 句法语法的一部分。但是，预处理指令可用于包含或排除标记序列，并以此方式影响 C# 程序的含义。例如，编译以下程序时

```
#define A
#undef B

class C
{
    #if A
        void F() {}
    #else
        void G() {}
    #endif

#if B
    void H() {}
#else
    void I() {}
#endif
}
```

生成的标记序列与以下程序完全相同

```
class C
{
    void F() {}
    void I() {}
}
```

因此，尽管这两个程序在词法上有很大不同，但在语法上是相同的。

## 2.5.1 条件编译符号

由 `#if`、`#elif`、`#else` 和 `#endif` 指令提供的条件编译功能通过预处理表达式（§2.5.2）和条件编译符号进行控制。

> *条件编译符号*：
> 除 **true** 或 **false** 之外的任何 *标识符或关键字*

条件编译符号有两种可能的状态：*已定义* 或 *未定义*。在源文件的词法处理开始时，除非条件编译符号已通过外部机制（例如命令行编译器选项）显式定义，否则它是未定义的。处理 `#define` 指令时，该指令中命名的条件编译符号在该源文件中变为已定义状态。该符号保持已定义状态，直到针对同一符号处理 `#undef` 指令，或直到到达源文件末尾。这意味着，一个源文件中的 `#define` 和 `#undef` 指令对同一程序中的其他源文件没有影响。

在预处理表达式中引用时，已定义的条件编译符号具有布尔值 **true**，未定义的条件编译符号具有布尔值 **false**。不要求在预处理表达式中引用条件编译符号之前显式声明它们。相反，未声明的符号只是未定义，因此其值为 **false**。

条件编译符号的命名空间与 C# 程序中的所有其他命名实体不同且独立。条件编译符号只能在 `#define` 和 `#undef` 指令以及预处理表达式中引用。

## 2.5.2 预处理表达式

预处理表达式可以出现在 `#if` 和 `#elif` 指令中。运算符 `!`、`==`、`!=`、`&&` 和 `||` 在预处理表达式中是允许的，并且可以使用括号进行分组。

```
pp-expression:
    pp-or-expression
    pp-or-expression   whitespace   |
    whitespace   pp-and-expression
```

```
pp-or-expression:
    pp-and-expression
```

```
pp-and-expression:
    pp-equality-expression
    pp-and-expression   whitespace   &&
    whitespace   pp-equality-expression
```

```
pp-equality-expression:
    pp-unary-expression
    pp-equality-expression   whitespace   ==
    whitespace   pp-unary-expression
    pp-equality-expression   whitespace   !=
    whitespace   pp-unary-expression
```

```
pp-unary-expression:
    pp-primary-expression
    !   whitespace   pp-unary-expression
```

```
pp-primary-expression:
    true
    false
    conditional-symbol
    (   whitespace   pp-expression   whitespace   )
```

在预处理表达式中引用时，已定义的条件编译符号具有布尔值 true，未定义的条件编译符号具有布尔值 false。

预处理表达式的求值始终产生布尔值。预处理表达式的求值规则与常量表达式（§7.19）的规则相同，只不过只能引用条件编译符号作为用户定义实体。

## 2.5.3 声明指令

声明指令用于定义或取消定义条件编译符号。

```
pp-declaration:
    whitespace   #   whitespace   define
    whitespace   conditional-symbol   pp-new-line
    whitespace   #   whitespace   undef
    whitespace   conditional-symbol   pp-new-line
```

```
pp-new-line:
    whitespace   single-line-comment   new-line
```

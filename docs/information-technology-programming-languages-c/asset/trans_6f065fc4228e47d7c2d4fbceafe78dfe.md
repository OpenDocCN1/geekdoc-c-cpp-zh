

```
#define mkstr(a) # a
#define in_between(a) mkstr(a)
#define join(c, d) in_between(c hash_hash d)
char p[] = join(x, y);   // equivalent to char p[] = "x # y";
```

扩展在各个阶段产生：

```
join(x, y)
in_between(x hash_hash y)
in_between(x ## y)
mkstr(x # y)
"x # y"
```

换句话说，展开 `hash_hash` 会产生一个新标记，由两个相邻的井号组成，但这个新标记不是 `##` 运算符。—— 示例结束]

## 19.3.4 重新扫描和进一步替换 [cpp.rescan]

- 1 在替换列表中的所有参数都已替换，并且 # 和 ## 处理完成后，所有占位符预处理标记都会被删除。然后，将生成的预处理标记序列连同源文件中随后的所有预处理标记一起重新扫描，以查找更多要替换的宏名称。

- 2 如果在扫描替换列表时（不包括源文件其余部分的预处理标记）找到了正在替换的宏的名称，则不会替换它。此外，如果任何嵌套替换遇到了正在替换的宏的名称，则也不会替换它。这些未被替换的宏名称预处理标记不再可用于进一步替换，即使它们在以后（重新）检查的上下文中本应被替换。

- 3 生成的完全宏替换后的预处理标记序列，即使看起来像预处理指令，也不会作为预处理指令进行处理，但其中所有 pragma 一元运算符表达式将按下文 19.9 中规定的方式进行处理。

## 19.3.5 宏定义的作用域 [cpp.scope]

- 1 宏定义一直有效（与块结构无关），直到遇到相应的 #undef 指令为止（如果没有遇到，则直到翻译单元结束）。翻译阶段 4 之后，宏定义不再有意义。

- 2 形式如下的预处理指令

```
# undef identifier new-line
```

会导致指定的标识符不再被定义为宏名称。如果指定的标识符当前未定义为宏名称，则该指令被忽略。

- 3 [示例：此功能最简单的用法是定义“清单常量”，例如
```
#define TABSIZE 100
int table[TABSIZE];
```
— 示例结束]

- 4 [示例：以下定义了一个函数式宏，其值为其参数的最大值。它的优点是适用于参数的任何兼容类型，并生成内联代码，无需承担函数调用的开销。它的缺点是会对其中一个参数求值两次（包括副作用），并且如果多次调用，生成的代码比函数更多。它也没有地址可取，因为它没有。
```
#define max(a, b) ((a) > (b) ? (a) : (b))
```
括号确保参数和生成的表达式绑定正确。—— 示例结束]

- 5 [示例：为了说明重定义和重新检查的规则，序列

```
#define x 3
#define f(a) f(x * (a))
#undef f
#define x 2
#define g f
#define z [0]
#define h g~
#define m(a) a(w)
#define w 0,1
#define t(a) a
#define p() int
#define q(x) x
#define r(x,y) y ## x
#define str(x) # x

f(y+1) + f(f(z)) % t(g)(0) + t(1);
g(x+(3,4)-w) | h 5) & m
((f)m)(m);
p() i[q()] = { q(1), r(2,3), r(4,), r(,5), r(,) };
char c[2][6] = { str("hello"), str() };

```

产生

```
f(2 * (y+1)) + f(2 * (f(2 * (x[0]))) % f(2 * (0)) + t(1);
f(2 * (2+(3,4)-0,1)) | f(2 * (-5)) & f(2 * (0,1))m(0,1);
int i[] = { 1, 23, 4, 5, };
char c[2][6] = { "hello", "" };

```

— 示例结束]

- 6 [示例：为了说明创建字符串字面量和连接标记的规则，序列

```
#define str(s) # s
#define xstr(s) str(s)
#define debug(s, t) printf("x" # s "= %d, x" # t " = %s", \
x ## s, x ## t)
#define INCFILE(n) vers ## n
#define glue(a, b) a ## b
#define xglue(a, b) glue(a, b)
#define HIGHLOW "hello"
#define LOW "world"

debug(1, 2);
fputs(str(strcmp("abc\0d", "abc", '\4') // this goes away
== 0) str(: \0\n), s);
#include xstr(INCFILE(2).h)
glue(HIGH, LOW)
xglue(HIGH, LOW)

```

产生

```
printf("%s "%s " %d, x, x2);
fputs("strcmp<\abc\0d", \abc<\', '\4' == 0 " : \0\n", s);
#include "vers2.h" (after macro replacement, before file access)
"hello" , "world"
"hello" , "world"

```

或者，在连接字符串字面量之后，

```
printf("%s=%d, x2=%s", x1, x2);

```

```cpp
fputs("strncmp("\abc\0d", "\abc", "\4") == 0: %\n", s);
#include "vers2.h"        (after macro replacement, before file access)
"hello";
"hello, world"
```

宏定义中 # 和 ## 标记周围的空格是可选的。—— 示例结束]

- 7 [示例：为了说明占位符预处理标记的规则，序列
```
#define f(x,y,z) x # y # z
int j[] = { t(1,2,3), t(4,5), t(6,7), t(8,9),
            t(10,..), t(,11), t(,12), t(,..) };
```
产生
```
int j[] = { 123, 45, 67, 89,
            10, 11, 12, };
```
— 示例结束]

- 8 [示例：为了演示重定义规则，以下序列是有效的。
```
#define OBJ_LIKE    (1-1)
#define OBJ_LIKE    /* white space */ (1-1) /* other */
#define FUNC_LIKE(a) ( a )
#define FUNC_LIKE(a ) ( /* note the white space */ \
                        a /* other stuff on this line
                        */ )
```
但以下重定义是无效的：
```
#define OBJ_LIKE    (0)     // different token sequence
#define OBJ_LIKE    (1 - 1) // different white space
#define FUNC_LIKE(b) ( a )  // different parameter usage
#define FUNC_LIKE(b) ( b )  // different parameter spelling
```
— 示例结束]

- 9 [示例：最后，为了展示可变参数列表宏功能：
```
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define showlist(...) puts(__VA_ARGS__)
#define report(test, ...) ((test) ? puts(#test) : printf(__VA_ARGS__))
debug("Flag");
debug("X = %d\n", x);
showlist("The first, second, and third items.");
putchar('>'); putchar('>'); putchar('>');
```
产生
```
fprintf(stderr, "Flag");
fprintf(stderr, "X = %d\n", x);
puts("The first, second, and third items.");
(>>>) puts("x is %d but y is %d", x, y));
```
— 示例结束]

## 19.4 行控制

- 1 如果存在，#line 指令的字符串字面量应为字符串字面量。

- 2 当前源行的行号比在处理源文件到当前标记时，翻译阶段 1 (5.2) 中读取或引入的换行符数量多 1。

- 3 形式如下的预处理指令

```
# line digit-sequence new-line
```

会导致实现表现得好像以下源行序列以行号由数字序列指定（解释为十进制整数）的源行开始。如果数字序列指定零或大于 2147483647 的数字，则行为未定义。

- 4 形式如下的预处理指令

```
# line digit-sequence " s-char-sequence_opt " new-line
```

以类似方式设置推定的行号，并将推定的源文件名更改为字符串字面量的内容。

- 5 形式如下的预处理指令

```
# line pp-tokens new-line
```

（不匹配上述两种形式之一）是允许的。指令中 line 之后的预处理标记将像普通文本一样进行处理（当前定义为宏名称的每个标识符都将被其替换列表的预处理标记替换）。如果所有替换后生成的指令不匹配上述两种形式之一，则行为未定义；否则，将按适当方式处理结果。

## 19.5 错误指令

- 1 形式如下的预处理指令

```
# error pp-tokens_opt new-line
```

会导致实现生成包含指定预处理标记序列的诊断消息，并使程序格式错误。

## 19.6 Pragma 指令

- 1 形式如下的预处理指令

```
# pragma pp-tokens_opt new-line
```

会导致实现以实现定义的方式行为。该行为可能导致翻译失败，或导致翻译器或生成的程序以不符合标准的方式行为。实现不认识的任何 pragma 都将被忽略。

## 19.7 空指令

- 1 形式如下的预处理指令

```
# new-line
```

无效。

## 19.8 预定义宏名称

以下宏名称应由实现定义：

```
__cplusplus
```

整数字面量 201703L。

```
__DATE__
```

源文件的翻译日期：形式为 "Mmm dd yyyy" 的字符串字面量，其中月份名称与 asctime 函数生成的相同，如果 dd 的值小于 10，则 dd 的第一个字符为空格。如果翻译日期不可用，则应提供一个实现定义的有效日期。

152) 本国际标准的未来版本打算将此宏的值替换为更大的值。不符合标准的编译器应使用至少五位十进制数字的值。


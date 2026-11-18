

noexcept-specifier:
noexcept ( constant-expression )
noexcept
throw ( )

## A.14 预处理指令

preprocessing-file:
group_opt

group:
group-part
group group-part

group-part:
control-line
if-section
text-line
# conditionally-supported-directive

control-line:
# include       pp-tokens new-line
# define        identifier replacement-list new-line
# define        identifier lparen identifier-list_opt ) replacement-list new-line
# define        identifier lparen ... ) replacement-list new-line
# define        identifier lparen identifier-list , ... ) replacement-list new-line
# undef         identifier new-line
# line          pp-tokens new-line
# error         pp-tokens_opt new-line
# pragma        pp-tokens_opt new-line
# new-line

if-section:
if-group elif-groups_opt else-group_opt endif-line

if-group:
# if      constant-expression new-line group_opt
# ifdef   identifier new-line group_opt
# ifndef  identifier new-line group_opt

elif-groups:
elif-group
elif-groups elif-group

elif-group:
# elif    constant-expression new-line group_opt

else-group:
# else    new-line group_opt

endif-line:
# endif   new-line

text-line:
pp-tokens_opt new-line

conditionally-supported-directive:
pp-tokens new-line

lparen:
a ( character not immediately preceded by white-space

```
identifier-list:
  identifier
  identifier-list , identifier
replacement-list:
  pp-tokens_opt
pp-tokens:
  preprocessing-token
  pp-tokens preprocessing-token
new-line:
  the new-line character
defined-macro-expression:
  defined identifier
  defined ( identifier )
h-preprocessing-token:
  any preprocessing-token other than >
h-pp-tokens:
  h-preprocessing-token
  h-pp-tokens h-preprocessing-token
has-include-expression:
  __has_include ( < h-char-sequence > )
  __has_include ( " q-char-sequence " )
  __has_include ( string-literal )
  __has_include ( < pp-tokens > )
```

## 附录 B（信息性）实现数量 [implimits]

1 由于计算机是有限的，C++ 实现能够成功处理的程序大小必然受到限制。每个实现都应在已知的情况下记录这些限制。此文档可以在存在固定限制时引用它们，说明如何根据可用资源计算可变限制，或说明固定限制不存在或未知。

2 这些限制可能会约束下述或其他数量。每个数量后面括号中的数字被推荐作为该数量的最小值。然而，这些数量仅为指导方针，不决定合规性。

- (2.1) — 复合语句、迭代控制结构和选择控制结构的嵌套层级 [256].
- (2.2) — 条件包含的嵌套层级 [256].
- (2.3) — 在声明中修改类、算术或不完整类型的指针、数组和函数声明符（任意组合） [256].
- (2.4) — 完整表达式内带括号表达式的嵌套层级 [256].
- (2.5) — 内部标识符或宏名称中的字符数 [1 024].
- (2.6) — 外部标识符中的字符数 [1 024].
- (2.7) — 一个翻译单元中的外部标识符 [65 536].
- (2.8) — 在一个块中声明的具有块作用域的标识符 [1 024].
- (2.9) — 一个声明中引入的结构化绑定 [256].
- (2.10) — 一个翻译单元中同时定义的宏标识符 [65 536].
- (2.11) — 一个函数定义中的参数 [256].
- (2.12) — 一个函数调用中的实参 [256].
- (2.13) — 一个宏定义中的参数 [256].
- (2.14) — 一个宏调用中的实参 [256].
- (2.15) — 一个逻辑源行中的字符 [65 536].
- (2.16) — 字符串字面量中的字符（连接后） [65 536].
- (2.17) — 对象的大小 [262 144].
- (2.18) — #include 文件的嵌套层级 [256].
- (2.19) — switch 语句的 case 标签（不包括任何嵌套 switch 语句的 case 标签） [16 384].
- (2.20) — 单个类中的数据成员 [16 384].
- (2.21) — 一个 lambda 表达式中的 lambda 捕获 [256].
- (2.22) — 单个枚举中的枚举常量 [4 096].
- (2.23) — 单个成员规范中嵌套类定义的层级 [256].
- (2.24) — 由 atexit() 注册的函数 [32].
- (2.25) — 由 at_quick_exit() 注册的函数 [32].
- (2.26) — 直接和间接基类 [16 384].
- (2.27) — 单个类的直接基类 [1024].
- (2.28) — 在单个类中声明的成员 [4096].
- (2.29) — 类中的最终覆盖虚函数，无论是否可访问 [16 384].
- (2.30) — 类的直接和间接虚基类 [1024].
- (2.31) — 类的静态成员 [1024].
- (2.32) — 类中的友元声明 [4096].
- (2.33) — 类中的访问控制声明 [4096].
- (2.34) — 构造函数定义中的成员初始化器 [6 144].
- (2.35) — 一个花括号初始化列表中的初始化子句 [16 384].
- (2.36) — 一个标识符的作用域限定 [256].
- (2.37) — 嵌套的外部规范 [1 024].
- (2.38) — 递归 constexpr 函数调用 [512].
- (2.39) — 在核心常量表达式中求值的完整表达式 [1 048 576].
- (2.40) — 模板声明中的模板实参 [1 024].
- (2.41) — 递归嵌套的模板实例化，包括模板实参推导期间的替换（17.8.2） [1 024].
- (2.42) — 每个 try 块的处理程序 [256].
- (2.43) — 占位符的数量（23.14.11.4） [10].

## 附录 C（信息性）兼容性 [diff]

### C.1 C++ 和 ISO C [diff.iso]

1 本小节按本文档的章节列出了 C++ 和 ISO C 之间的差异。

### C.1.1 第 5 章：词法约定 [diff.lex]

#### 5.11

**更改：** 新关键字

C++ 中添加了新关键字；参见 5.11。

**理由：** 添加这些关键字是为了实现 C++ 的新语义。

**对原始功能的影响：** 对明确定义功能的语义进行更改。任何将这些关键字中的任何一个用作标识符的 ISO C 程序都不是有效的 C++ 程序。

**转换难度：** 语法转换。转换单个特定程序很容易。转换大量相关程序需要更多工作。

**使用广泛程度：** 常见。

#### 5.13.3

**更改：** 字符字面量的类型从 `int` 更改为 `char`。

**理由：** 这是为了改进重载函数实参类型匹配所必需。例如：

```
int function( int i );
int function( char c );
function( 'x' );
```

最好是此调用匹配 function 的第二个版本，而不是第一个。

**对原始功能的影响：** 对明确定义功能的语义进行更改。依赖于 `sizeof('x') == sizeof(int)` 的 ISO C 程序在 C++ 程序中的表现将不相同。

**转换难度：** 简单。

**使用广泛程度：** 依赖于 `sizeof('x')` 的程序可能很少见。

**小节 5.13.5：**

**更改：** 字符串字面量变为 const。

字符串字面量的类型从“char 数组”更改为“const char 数组”。`char16_t` 字符串字面量的类型从“某整数类型数组”更改为“const char16_t 数组”。`char32_t` 字符串字面量的类型从“某整数类型数组”更改为“const char32_t 数组”。宽字符串字面量的类型从“wchar_t 数组”更改为“const wchar_t 数组”。

**理由：** 这可以避免调用不合适的重载函数，该函数可能期望能够修改其参数。

**对原始功能的影响：** 对明确定义功能的语义进行更改。

**转换难度：** 语法转换。修复方法是添加一个强制类型转换：

```
char * p = "abc";       // valid in C, invalid in C++
void f(char*) { }
char* p = (char*)"abc"; // OK: cast added
f(p);
f((char*)"def");        // OK: cast added
```

```
}
```

**使用广泛程度：** 有合理理由将字符串字面量视为指向可能可修改内存的指针的程序可能很少见。

### C.1.2 第 6 章：基本概念 [diff.basic]

#### 6.1

**更改：** C++ 没有像 C 那样的“暂定定义”。

例如，在文件作用域中，

```
int i;
int i;
```

在 C 中有效，在 C++ 中无效。如果初始化器限制为 C 的语法形式，这使得定义互相引用的文件局部静态对象变得不可能。例如，

```
struct X { int i; struct X* next; };
static struct X a;
static struct X b = { 0, &a };
static struct X a = { 1, &b };
```

**理由：** 这避免了为基本类型和用户定义的类型制定不同的初始化规则。

**对原始功能的影响：** 删除语义明确定义的功能。

**转换难度：** 语义转换。在 C++ 中，一组互相引用的文件局部静态对象中的一个对象的初始化器必须调用函数来实现初始化。

**使用广泛程度：** 很少。

#### 6.3

**更改：** 在 C++ 中，struct 是一个作用域，而在 C 中不是。

**理由：** 类作用域对 C++ 至关重要，而 struct 是一个类。

**对原始功能的影响：** 对明确定义功能的语义进行更改。

**转换难度：** 语义转换。

**使用广泛程度：** C 程序极其频繁地使用 struct，但只有在 struct、枚举或枚举常量名称在 struct 外部被引用时，此更改才会被注意到。后者可能很少见。

#### 6.5 [also 10.1.7]

**更改：** 文件作用域中显式声明为 const 且未显式声明为 extern 的名称具有内部链接，而在 C 中它将具有外部链接。

**理由：** 因为在 C++ 中，const 对象在翻译期间可用作值，此功能敦促程序员为每个 const 对象提供显式初始化器。此功能允许用户将 const 对象放入被多个翻译单元包含的源文件中。

**对原始功能的影响：** 对明确定义功能的语义进行更改。

**转换难度：** 语义转换。

**使用广泛程度：** 很少。

#### 6.6.1

**更改：** main 函数不能被递归调用，也不能取其地址。

**理由：** main 函数可能需要特殊操作。

**对原始功能的影响：** 删除语义明确定义的功能。

**转换难度：** 微不足道：创建一个中介函数，例如 mymain(argc, argv)。

**使用广泛程度：** 很少。

#### 6.9

**更改：** C 在多个地方允许“兼容类型”，而 C++ 不允许。


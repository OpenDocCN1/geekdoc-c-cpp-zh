

## § 7.5

} // has C language linkage.

extern "C" void f5() {
extern void f4(); // OK: Name linkage (internal)
// and function type linkage (C
// language linkage) gotten from
// previous declaration.
}

extern void f4(); // OK: Name linkage (internal)
// and function type linkage (C
// language linkage) gotten from
// previous declaration.
}

void f6() {
extern void f4(); // OK: Name linkage (internal)
// and function type linkage (C
// language linkage) gotten from
// previous declaration.
}

— 示例结束] 在确定类成员名称和类成员函数的函数类型的语言链接时，会忽略 C 语言链接。[示例：

```
extern "C" typedef void FUNC_c();
class C {
void mf1(FUNC_c*); // the name of the function mf1 and the member
// function's type have C++ language linkage; the
// parameter has type pointer to C function
FUNC_c mf2; // the name of the function mf2 and the member
// function's type have C++ language linkage
static FUNC_c* q; // the name of the data member q has C++ language
// linkage and the data member's type is pointer to
// C function
};

extern "C" {
class X {
void mf(); // the name of the function mf and the member
// function's type have C++ language linkage
void mf2(void(*)()); // the name of the function mf2 has C++ language
// linkage; the parameter has type pointer to
// C function
};
};

```

— 示例结束]

5 如果两个声明将同名且参数类型列表（8.3.5）相同的函数声明为同一命名空间的成员，或者将同名对象声明为同一命名空间的成员，且这些声明为名称赋予不同的语言链接，则程序格式错误；如果声明出现在不同的翻译单元中，则不需要诊断。除具有 C++ 链接的函数外，没有链接规范的函数声明不得出现在该函数的第一个链接规范之前。

在看到显式链接规范后，可以在没有链接规范的情况下声明函数；较早声明中显式指定的链接不受此类函数声明的影响。

- 6 最多只能有一个特定名称的函数具有 C 语言链接。两个具有 C 语言链接且函数名称相同（忽略限定它的命名空间名称）的声明，如果出现在不同的命名空间作用域中，则指代同一个函数。两个具有 C 语言链接且名称相同（忽略限定它的命名空间名称）的变量声明，如果出现在不同的命名空间作用域中，则指代同一个变量。具有 C 语言链接的实体不得与全局作用域中的实体声明为同一名称，除非两个声明表示同一实体；如果声明出现在不同的翻译单元中，则不需要诊断。具有 C 语言链接的变量不得与具有 C 语言链接的函数声明为同一名称（忽略限定各自名称的命名空间名称）；如果声明出现在不同的翻译单元中，则不需要诊断。[ 注：程序中只能出现一个具有给定名称且具有 C 语言链接的实体的定义（参见 3.2）；这意味着此类实体不得在多个命名空间作用域中定义。— 注结束 ] [ 示例：

```
int x;
namespace A {
extern "C" int f();
extern "C" int g() { return 1; }
extern "C" int h();
extern "C" int x(); // ill-formed: same name as global-space object x
}
namespace B {
extern "C" int f(); // A::f and B::f refer to the same function
extern "C" int g() { return 1; } // ill-formed, the function g
// with C language linkage has two definitions
}
int A::f() { return 98; } // definition for the function f with C language linkage
extern "C" int h() { return 97; } // definition for the function h with C language linkage
// A::h and ::h refer to the same function
```

[ 示例结束 ]

- 7 直接包含在链接规范中的声明，在确定声明名称的链接以及它是否为定义时，被视为包含 extern 说明符（7.1.1）。此类声明不得指定存储类。[ 示例：

```
extern "C" double f(); // error
extern double f(); // declaration
extern "C" int i; // definition
int i;
} // error
extern "C" static void g(); // error
```

[ 示例结束 ]

- 8 [ 注：因为语言链接是函数类型的一部分，当解引用指向 C 函数的指针（例如）时，它所指的函数被视为 C 函数。— 注结束 ]

- 9 从 C++ 到其他语言定义的对象以及从其他语言到 C++ 定义的对象的链接是实现定义的且依赖于语言。只有当两种语言实现的对象布局策略足够相似时，才能实现此类链接。

## 7.6 属性

### 7.6.1 属性语法和语义

属性为各种源代码构造（如类型、变量、名称、块或翻译单元）指定附加信息。

```
attribute-specifier-seq:
    attribute-specifier-seq_opt attribute-specifier
attribute-specifier:
    [ [ attribute-list ] ]
    alignment-specifier
alignment-specifier:
    alignas ( type-id )
    alignas ( assignment-expression )
attribute-list:
    attribute-opt
    attribute-list , attribute-opt
    attribute-list , attribute ...
attribute:
    attribute-token attribute-argument-clause_opt
attribute-token:
    identifier
    attribute-scoped-token
attribute-scoped-token:
    attribute-namespace :: identifier
attribute-namespace:
    identifier
attribute-argument-clause:
    ( balanced-token-seq )
balanced-token-seq:
    balanced-token-opt
    balanced-token-seq balanced-token
balanced-token:
    ( balanced-token-seq )
    [ balanced-token-seq ]
    { balanced-token-seq }
    any token other than a parenthesis, a bracket, or a brace
```

[ 注：对于每个单独的属性，将指定 balanced-token-seq 的形式。— 注结束 ]

在属性列表中，省略号只能在该属性的规范允许时出现。后跟省略号的属性是展开包（14.5.3）。不包含任何属性的属性说明符序列没有效果。属性列表中属性标记出现的顺序无关紧要。如果属性标记中包含满足标识符（2.11）语法要求的关键字（2.12）或替代标记（2.6），则将其视为标识符。不会对属性标记中包含的任何标识符执行名称查找（3.4）。属性标记确定对属性参数子句（如果有）的附加要求。属性作用域标记的使用是有条件支持的，行为由实现定义。[注：每个实现应为属性作用域标记中的属性命名空间选择一个独特的名称。— 注结束]

- 4 每个属性说明符序列据说归属于某个实体或语句，由其出现的语法上下文标识（第 6 条、第 7 条、第 8 条）。如果归属于某个实体或语句的属性说明符序列包含不允许应用于该实体或语句的属性，则程序格式错误。如果属性说明符序列归属于友元声明（11.3），则该声明应为定义。不得有属性说明符序列归属于显式实例化（14.7.2）。

- 5 对于本国际标准未指定的属性标记，行为由实现定义。

- 6 两个连续的左方括号标记只能在引入属性说明符时出现。[注：如果两个连续的左方括号出现在不允许属性说明符的位置，则即使括号与替代语法产生式匹配，程序也是格式错误的。— 注结束] [示例：

```
int p[10];
void f() {
  int x = 42, y[5];
  int p[[x { return x; }()]]; // error: malformed attribute on a nested
                              // declarator-id and not a function-style cast of
                              // an element of p
  y[[ { return 2; }()] = 2;   // error even though attributes are not allowed
                              // in this context.
}
```

— 示例结束]

### 7.6.2 对齐说明符

[dcl.align]

- 1 对齐说明符可以应用于变量或类数据成员，但不得应用于位字段、函数参数、catch 子句的形式参数（15.3）或使用 register 存储类说明符声明的变量。对齐说明符也可以应用于类或枚举类型的声明。带有省略号的对齐说明符是展开包（14.5.3）。

- 2 当对齐说明符的形式为 alignas( assignment-expression ) 时：

  - assignment-expression 应为整型常量表达式
  - 如果常量表达式求值为基本对齐，则声明实体的对齐要求应为指定的基本对齐
  - 如果常量表达式求值为扩展对齐且实现在声明上下文中支持该对齐，则声明实体的对齐应为该对齐
  - 如果常量表达式求值为扩展对齐且实现在声明上下文中不支持该对齐，则程序格式错误
  - 如果常量表达式求值为零，则对齐说明符无效
  - 否则，程序格式错误。

- 3 当对齐说明符的形式为 alignas( type-id ) 时，其效果应与 alignas( alignof( type-id ) )（5.3.6）相同。

- 4 当为实体指定多个对齐说明符时，对齐要求应设置为指定的最严格对齐。




## 注释

在函数声明的上下文中，存储类说明符用于指定链接属性。选定的两个是 **extern** 和 **static**（分别代表外部链接和内部链接），使得任何其他存储类说明符的出现都毫无意义。

## C++

> **_auto_** 或 **_register_** 说明符只能应用于在块（6.3）中声明的对象名称或函数参数（8.4）。

如果这些存储类说明符出现在其他上下文中，C++ 翻译器不需要发出诊断。使用 C++ 翻译器开发的源代码如果由 C 翻译器处理，可能包含约束违规。

## 常见实现

对函数定义中出现的 **register** 存储类的一种可能解释是，将其作为提示，告诉翻译器将函数体的机器代码保留在处理器的指令缓存中。然而，对缓存的显式程序控制支持才刚刚开始出现在商用处理器中。

## 编码指南

有关在函数声明中包含存储类说明符 **static**、**extern** 或无存储类说明符的编码指南问题，将在其他地方讨论。

如果声明符包含参数类型列表，则每个参数的声明都应包含一个标识符，但特殊情况除外：参数列表仅由单个类型为 **void** 的参数组成，在这种情况下不应包含标识符。

## 注释

函数定义中参数类型列表的语法与函数声明中使用的语法相同，无需指定标识符。但是，对于函数定义，需要标识符，否则无法访问传递到该位置的任何参数值（使用省略号不涉及显式指定类型信息）。

## C++

> 标识符可以可选地作为参数名提供；如果出现在函数定义（8.4）中，它命名一个参数（有时称为“形式参数”）。[注：特别是，参数名在函数定义中也是可选的，...
>
> [注：未使用的参数无需命名。例如，
> void print(int a, int)
> {
>  printf("a = %d\n", a);
>  }
> --end 注]

使用 C++ 翻译器开发的源代码可能包含未命名参数，如果由 C 翻译器处理，将导致约束违规。

后面不得跟声明列表。

## 注释

只有当函数声明符的形式是旧式时，才能跟随声明列表。

### 1827

如果声明符包含标识符列表，则声明列表中的每个声明都应至少有一个声明符，这些声明符只能声明标识符列表中的标识符，并且标识符列表中的每个标识符都应被声明。

## 注释

声明列表声明出现在参数列表中的标识符，且仅声明这些标识符。由于存在大量包含此类定义的源代码，因此需要对 _旧式_ 函数定义提供标准支持。此约束并不禁止某些实用性存疑的声明。例如：

```
void f_1(p)
enum {x, y} /* x & y appear in a declaration-specifier, not in a declarator list. */
{
/* ... */ p;
}
void f_2(g)
struct {
int zi; /* z is declared, but is not in the declarator list. */
} *p;
/* ... */
```

## C90

要求标识符列表中的每个标识符都必须被声明，这是 C99 中的新要求。在 C90 中，未声明的标识符默认具有 int 类型。

由 C90 翻译器翻译时未发出诊断的源文件，现在可能会导致 C99 翻译器生成诊断。

## C++

C++ 不支持函数定义的声明列表形式。

## 常见实现

许多 C99 实现可能会提供 C90 兼容选项，该选项将成功翻译包含函数的源文件，这些函数的参数定义包括在声明列表中未显式声明的标识符。

## 示例

Fortran 允许在定义函数参数之前引用它们，并且在数组边界中指定长度之前声明数组参数是既定做法。将此类 Fortran 源代码翻译成 C 语言时，需要颠倒参数顺序，或使用 _旧式_ 定义。

```
extern void f_proto(int, double [][*]);
extern void f_old();
/*
 * C requires identifiers to be declared before they are referenced.
 */
void f_proto(int p_length, double p_1[p_length][p_length])
{
/* ... */
}
void f_old(p_1, p_length) /* Parameter order follows Fortran conventions. */
int p_length;
double p_1[p_length][p_length];
/* ... */
```

/* Hanging on to a bit more type information... */
/**
void f_alternative(double *p_1, int p_length)
{
double (*loc_p_1)[p_length] = (double (*)[p_length])p_1;
}
```

声明为 typedef 名称的标识符不得重新声明为参数。

## 注释

传统上，C 源代码使用仅检查输入流中下一个标记的解析器进行语法处理（即，语法可以使用 LALR(1) 工具（如 yacc 和 bison）进行处理）。此 C 约束意味着，翻译器不需要处理以下代码：

```
typedef int I;
int f() /* Constraint violation. */
int I;
{ /* ... */ }
```

这需要超过一个标记的前瞻来回答问题：f 是一个带名为 I 的参数的 _旧式_ 函数，还是 f 是一个带类型为 int 的参数但没有标识符名称的原型声明？

## C++

此要求适用的函数定义形式在 C++ 中不受支持。

声明列表中的声明不得包含 register 以外的存储类说明符，也不得

## 注释

此要求大大简化了可由常用解析器生成器处理的语法的创建，而不会出现任何语法产生规则冲突。

## C++

C++ 标准将此规定为标准正文中的要求（8.3.5p7）。

## 语义

### 1831

函数定义中的声明符指定正在定义的函数的名称及其参数的标识符。

## 注释

用文字说明语法中指定的内容。返回类型由一些声明说明符和声明符的部分给出。

## C++

C++ 标准没有明确对函数定义做出此关联（8.4）。

## 用法

有关参数类型的信息在其他地方给出（参见表 1003.1）。

## 表 1831.1：函数定义中参数类型的出现情况（占所有函数定义中参数的百分比）。基于本书基准程序的翻译形式。

| 类型 | % | 类型 | % | 类型 | % | 类型 | % |
|---|---|---|---|---|---|---|---|
| struct * | 44.4 | void * | 3.4 | long | 1.6 | struct * * | 1.2 |
| int | 14.7 | union * | 3.1 | int * | 1.5 | enum | 1.2 |
| 其他类型 | 6.8 | unsigned long | 2.7 | unsigned char * | 1.5 | const char * | 1.1 |
| unsigned int | 5.1 | unsigned int * | 2.7 | char * | 1.3 | long * | 1.0 |
| char * | 4.7 | unsigned char * | 1.6 | unsigned short | 1.2 | | |

### 1832

如果声明符包含参数类型列表，则该列表还指定所有参数的类型；

## 注释

每个参数都具有此列表中指定的类型，而不是任何复合类型（可能因先前声明的出现而创建）中对应参数的类型。

## C++

如果参数列表为空，C++ 标准将函数定义为不接受任何参数（8.3.5p2）。

## 示例

```
extern int glob;
extern void f(int);
void f(const int p)
{ /* p has type const int in this function body. */
}

void g(void)
{
f(glob); /* Composite type of f is function taking a parameter of type int. */
}
```

138) 意图是函数定义中的类别不能从 typedef 继承：

```
typedef int F(void); // type F is "function with no parameters
// returning int"
F f, g; // f and g both have type compatible with F
F f { ... . . . } // WRONG: syntax/constraint error
F g() { /* ... . . . */ } // WRONG: declares that g returns a function
int f(void) { /* ... . . . */ } // RIGHT: f has type compatible with F
int g() { /* ... . . . */ } // RIGHT: g has type compatible with F
F (*p)(); // p is a pointer to a function
F *(e)(void); // e is a parameter to a function
int (*e)(void) { ... . . . } // e points to a function that has type F
F e(p); // Fp points to a function that has type F
F *FP;
```


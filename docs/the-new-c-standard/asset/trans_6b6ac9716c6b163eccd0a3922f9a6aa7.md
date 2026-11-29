

## C++

不完整的数组类型可以被完成。但完成后的类型不称为复合类型，且被视为不同的类型：

3.9p7

> … 这两个点处的数组类型（“未知边界的 T 数组”和“N 个 T 的数组”）是不同的类型。

C++ 标准承认对象可以同时用完整和不完整的数组类型声明，并有以下例外：

3.5p10

> 在所有类型调整之后（在此期间 typedef（7.1.3）会被替换为其定义），所有指向给定对象或函数的声明所指定的类型应当相同，但数组对象的声明可以指定因主数组边界（8.3.4）的存在或缺失而不同的数组类型。

否则，如果其中一个类型是可变长度数组，则复合类型为该类型。

## Commentary

VLA 大小视为 *

这种情况只能发生在数组类型出现在函数原型作用域时。在此作用域中，VLA 类型被视为大小被替换为 *。其中一个数组类型具有常量大小的情况由前一条规则覆盖；剩余的可能性是另一个 VLA 类型或不完整的数组类型。在这两种情况下，只要元素类型兼容，VLA 类型都将与它们兼容。

数组类型不应兼容

## C90

对 VLA 类型的支持是 C99 中的新特性。

## C++

可变长度数组类型是 C99 中的新特性。C++ 库定义了容器类（23），但这是一个非常不同的实现概念。

## Example

以下内容的复合类型：

```c
extern int i(int m, int p4[m]);
extern int i(int n, int p4[n]);
```

为：

```c
extern int i(int m, int p4[*]); /* Parameter names are irrelevant. */
```

- 如果只有一个类型是带参数类型列表的函数类型（函数原型），则复合类型是带参数类型列表的函数原型。

函数复合类型

## Commentary

另一个类型可能是旧式函数声明。如果另一个类型也是函数原型，则兼容性要求意味着只有当参数具有指向函数的类型（即旧式函数声明）时，才能提供额外信息。此问题在其他地方有更详细的讨论。

复合类型中的参数限定符

## C++

所有 C++ 函数都必须使用原型声明。包含不带参数信息的函数声明的程序被假定不接受任何参数。

```c
1    extern void f();

2

3    void g(void)
4    {
5        f(); // Refers to a function returning void and having no parameters
6             /* Non-prototype function referenced */
7    }

8

9    void f(int p)  /* Composite type formed, call in g linked to here */
10                // A different function from int f()
11                // Call in g does not refer to this function
12   { /* ... */ }
```

### 其他语言

大多数语言要么要求给出参数类型，要么要求不给出参数类型。C 语言允许两种函数声明方式，这很不寻常。C++ 和 Java 都要求始终给出参数类型。

- 647 — 如果两个类型都是带参数类型列表的函数类型，则复合参数类型列表中每个参数的类型是对应参数的复合类型。

### Commentary

这是一个递归定义。如果参数具有指向函数的类型，则会为其参数构造一个复合类型，以此类推。标准中其他地方的措辞规定，参数的复合类型是其类型的未限定版本。

16.10 复合类型中的参数限定符

### C++

C++ 允许根据参数类型重载函数。实现不得形成复合类型，即使 C 程序员可能认为这些类型具有相同的效果：

```c
1    /*
2     * A common, sloppy, coding practice. Don't declare
3     * the prototype to take enums, just use int.
4     */
5    extern void f(int);

6

7    enum ET {E1, E2, E3};

8

9    void f(enum ET p) /* composite type formed, call in g linked to here */
10                    // A different function from void f(int)
11                    // Call in g does not refer here
12   { /* ... */ }

13

14   void g(void)
15   {
16       f(E1); // Refers to a function void (int)
17              /* Refers to definition of f above */
18   }
```

### Example

因此，可以逐步构建最终函数原型的图景：

```c
1    void f();
2    void f(int p1[], const int p2, float *        p3);
3    void f(int p1[2],        int p2,   float *        p3);

4

5    /*
6     * Composite type is: void f(int p1[2], int p2, float *p3);
7     */
```

```c
void f(int p1[], const int p2, float * volatile p3);
/*
 * Composite type is unchanged.
 */
```

这些规则递归地应用于两个类型所派生的类型。

## Commentary

这些规则可应用的可能类型（尚未在前面覆盖的）是数组、结构体、联合体和指针。虽然不可能声明不完整类型的数组，但指向函数的指针的数组会创建递归声明，需要由这些规则处理。

## C++

C++ 标准没有这样的递归应用规则。

## Other Languages

支持派生类型嵌套的语言通常会递归地应用任何适用的规则。

对于在作用域中声明的、先前声明的该标识符可见的带有 *内部或外部链接* 的标识符，47 如果先前声明指定了 *内部或外部链接*，则后续声明中该标识符的类型将变为 *复合类型*。

## Commentary

对象类型（变为 *复合类型*）的任何更改都不会影响对其访问的处理方式。在第一次声明之后、第二次声明之前访问对象的任何操作，在遇到后续声明后都会以相同的方式行为。

标识符（具有函数类型）的引用在后续声明后可能不同。这种情况发生在参数类型与其提升类型不兼容时（*函数类型的复合类型*问题也在其他地方讨论）。例如：

```c
extern void f();

void g_1(void)
{
  f('w');
}

extern void f(char);

void g_2(void)
{
  f('x');
}
```

对 *f* 的第一次调用使用 *f* 的第一个旧式声明提供的信息。在此第一次调用点，行为是未定义的（假设函数定义使用原型定义）。在 *g_2* 中对 *f* 的第二次调用点，*复合类型*与定义匹配，行为是定义的。

## C90

C90 标准中的措辞：

## C++

两个相同（第 3 条）且在不同作用域中声明的名称，如果满足以下条件，则应表示同一个对象、引用、函数、类型、枚举常量、模板或命名空间：
— 两个名称都具有外部链接，或者两个名称都具有内部链接且在同一翻译单元中声明；且
— 两个名称都引用同一命名空间的成员，或同一类的成员（非通过继承）；且
— 当两个名称都表示函数时，为重载目的，函数类型相同；且

本段适用于在不同作用域中声明的名称；例如，文件作用域和块作用域的外部变量。

当同一作用域中为单个名称指定了两个或多个声明时，该名称被认为是重载的。推而广之，同一作用域中声明相同名称但类型不同的两个声明称为重载声明。只有函数声明可以重载；对象和类型声明不能重载。

以下 C++ 要求比 C 严格得多。类型必须相同，这消除了创建复合类型的需要。

在所有类型调整之后（在此期间 typedef（7.1.3）会被替换为其定义），所有指向给定对象或函数的声明所指定的类型应当相同，但数组对象的声明可以指定因主数组边界（8.3.4）的存在或缺失而不同的数组类型。违反此类型一致性规则不需要诊断。

C++ 中唯一的复合类型是复合指针类型（5.9p2）。这些类型仅用于关系运算符（5.9p2）、相等运算符（5.10p2，其中使用术语“公共类型”）和条件运算符（5.16p6）。C++ 复合指针类型适用于空指针和可能带限定符的 void 指针。

如果同一函数的声明没有相同的类型，则 C++ 链接时行为将是未定义的。涉及不同调整类型的每个函数声明都将被视为引用不同的函数。

```c
extern void f(const int);
extern void f(int); // Conforming C, composite type formed */
// A second (and different) overloaded declaration
```

## Example

以下示例说明了涉及创建复合类型的各种可能性（行为未定义，因为类型彼此不兼容）。

```c
extern int a[];
void f(void)
{
extern int a[3]; /* Composite type applies inside this block only. */
}
void g(void)
{
extern int a[4]; /*
* Compatible with file scope a[],
* composite type applies to this block.
```


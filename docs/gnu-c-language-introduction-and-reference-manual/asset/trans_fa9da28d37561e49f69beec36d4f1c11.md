

### 15.17 结构构造式

你可以通过在括号中写出类型，后跟在该类型的声明中有效的初始化器来构造结构值。例如，给定此声明，

```
struct foo {int a; char b[2];} structure;
```

你可以按如下方式创建 struct foo 值：

```
((struct foo) {x + y, 'a', 0})
```

这指定字段 a 的 x + y，字段 b 的元素 0 的字符 'a'，以及字段 b 的元素 1 的空字符。

构造式周围的括号不是必需的，但我们建议编写它们以使包含表达式的嵌套更清晰。

你也可以通过以下方式显示两者的嵌套：

```
((struct foo) {x + y, {'a', 0} })
```

这些都等同于编写以下语句表达式（参见第 19.15 节 [语句表达式]，第 117 页）：

```
({
  struct foo temp = {x + y, 'a', 0};
  temp;
})
```

你也可以在结构构造式中使用字段标签来指示你正在为哪些字段指定值，而不是使用字段的顺序来指定：

```
(struct foo) {.a = x + y, .b = {'a', 0}}
```

你也可以用这种方式创建联合值，但这并不特别有用，因为这等同于进行强制转换：

```
((union whois) {value})
```

等同于

```
((union whois) (value))
```

### 15.18 作为字段的未命名类型

结构或联合可以包含未命名的结构和联合作为字段。这是一个示例：

```
struct
{
  int a;
  union
  {
    int b;
    float c;
  };
  int d;
} foo;
```

你可以像访问与联合定义处于同一级别的独立字段一样访问 `foo` 中未命名联合的字段：

```
foo.a = 42;
foo.b = 47;
foo.c = 5.25; // Overwrites the value in foo.b.
foo.d = 314;
```

避免使用可能引起歧义的字段名。例如，使用此定义：

```
struct
{
    int a;
    struct
    {
        int a;
        float b;
    };
} foo;
```

无法判断 `foo.a` 指的是什么。当定义以这种方式存在歧义时，GNU C 会报告错误。

### 15.19 不完整类型

尚未完全定义的类型称为 _不完整类型_。当代码在定义类型之前进行前向引用（例如 `struct foo`）时，结构和联合类型是不完整的。当数组长度未指定时，数组类型是不完整的。

你不能使用不完整类型来声明变量或字段，也不能将其用作函数参数或返回类型。在不完整类型上使用 `sizeof` 和 `_Alignof` 运算符会报错。

但是，你可以定义指向不完整类型的指针，并使用这种指针类型声明变量或字段。通常，你可以对这种指针做任何事情，除了解引用它们。例如：

```
extern void bar (struct mysterious_value *);

void
foo (struct mysterious_value *arg)
{
  bar (arg);
}

...

{
  struct mysterious_value *p, **q;

  p = *q;
  foo (p);
}
```

这些示例是有效的，因为代码不试图理解 p 指向什么；它只是传递指针。（推测 bar 在某个其他文件中定义，该文件确实有 struct mysterious_value 的定义。）但是，解引用指针会报错；这需要结构类型的定义。

### 15.20 交织的不完整类型

当多个结构类型互相包含指向对方的指针时，你可以按任何顺序定义类型，因为指向稍后出现的类型的指针是不完整类型。因此，这是一个示例。

```
/* An employee record points to a group. */
struct employee
{
    char *name;
    ...
    struct group *group; /* incomplete type. */
    ...
};
```

```
/* An employee list points to employees. */
struct employee_list
{
    struct employee *this_one;
    struct employee_list *next; /* incomplete type. */
    ...
};
```

```
/* A group points to one employee_list. */
struct group
{
    char *name;
    ...
    struct employee_list *employees;
    ...
};
```

### 15.21 类型标签

struct（参见第 15 章 [结构]，第 74 页）、union（参见第 15.14 节 [联合]，第 83 页）或 enum（参见第 17 章 [枚举类型]，第 98 页）后面的名称称为类型标签。在 C 中，类型标签永远不会与变量名或函数名冲突；类型标签有独立的名称空间。因此，此代码中不存在名称冲突：

```
struct pair { int a, b; };
int pair = 1;
```

此代码中也不存在：

```
struct pair { int a, b; } pair;
```

其中 pair 既是结构类型标签又是变量名。

但是，struct、union 和 enum 共享同一标签名称空间，因此这是冲突：

```
struct pair { int a, b; };
enum pair { c, d };
```

这也是冲突：

```
struct pair { int a, b; };
struct pair { int c, d; };
```

当代码在块内定义类型标签时，标签的作用域仅限于该块（如同局部变量）。如果两个同一类型标签的定义位于不同的作用域中，它们不会冲突；相反，每个定义在其作用域内有效。例如，

```
struct pair { int a, b; };

void
pair_up_doubles (int len, double array[])
{
  struct pair { double a, b; };
  ...
}
```

有两个 struct pair 定义，它们不冲突。函数内部的定义仅适用于 pair_up_doubles 的定义内。在其作用域内，该定义会遮蔽外部定义。

如果 struct pair 出现在函数体内，在内部定义之前，它指的是外部定义——即此时唯一已见的定义。因此，在此代码中，

```
struct pair { int a, b; };

void
pair_up_doubles (int len, double array[])
{
  struct two_pairs { struct pair *p, *q; };
  struct pair { double a, b; };
  ...
}
```

结构 two_pairs 拥有指向外部 struct pair 定义的指针，这可能不是理想的。

为防止这种情况，你可以在函数体内编写 struct pair；作为没有变量的变量声明。这是类型标签 pair 的前向声明：它使类型标签局部于当前块，类型的详细信息将稍后给出。这是一个示例：

```
void
pair_up_doubles (int len, double array[])
{
  /* Forward declaration for pair. */
  struct pair;
  struct two_pairs { struct pair *p, *q; };
}
```

```
/* Give the details. */
struct pair { double a, b; };
...
}
```

但是，最佳实践是避免遮蔽类型标签。

## 16 数组

一个 *数组* 是一个保存一系列 *元素* 的数据对象，所有元素都具有相同的数据类型。每个元素由其在数组中的数值 *索引* 标识。

我们在本手册早期的示例程序中介绍了数字数组（参见第 4.2 节 [数组示例]，第 14 页）。但是，数组可以具有任何数据类型的元素，包括指针、结构、联合和其他数组。

如果你了解另一种编程语言，你可能会以为你对数组了如指掌，但 C 数组有特殊的特性，因此在本章中，我们收集了关于 C 中数组的所有信息。

C 数组的元素在内存中连续分配，中间没有间隙。每个元素都按其数据类型要求进行对齐（参见附录 A [类型对齐]，第 216 页）。

### 16.1 访问数组元素

如果变量 `a` 是数组，`a` 的 *第 n 个* 元素是 `a[n]`。你可以使用该表达式来访问元素的值或为其赋值：

```
x = a[5];
a[6] = 1;
```

由于变量 `a` 是左值，`a[n]` 也是左值。

数组中最低有效索引是 0，*不是* 1，最高有效索引比元素数量少 1。

C 语言不检查数组索引是否越界，因此如果代码使用超出范围的索引，它将访问数组外部的内存。

> 警告：在 C 中仅使用有效索引值是程序员的责任。

C 中的数组索引不是原始操作：它是通过指针算术和解引用定义的。现在我们知道 *什么* `a[i]` 做，我们可以问 *如何* `a[i]` 完成其工作。

在 C 中，`x[y]` 是 `*(x+y)` 的缩写。因此，`a[i]` 实际上意味着 `*(a+i)`。参见第 14.11 节 [指针和数组]，第 69 页。

当带有数组类型的表达式（如 `a`）作为较大 C 表达式的一部分出现时，它会自动转换为指向该数组第 0 个元素的指针。例如，表达式中的 `a` 等同于 `&a[0]`。因此，`*(a+i)` 计算为 `*(&a[0]+i)`。

现在我们可以分析该表达式如何为我们提供数组所需的元素。它创建指向 `a` 第 0 个元素的指针，按 `i` 的值推进，并解引用该指针。

编写该表达式的另一种等效方式是 `(&a[0])[i]`。

### 16.2 声明数组

要进行数组声明，请在被声明的名称后写入 `[*长度*]`。此结构在变量、函数参数、函数值类型（值不能是数组，但可以是指向数组的指针）、结构字段或联合替代的声明中均有效。




```
int i;
...
for (i = 0; i < size; i++)
    ... access (array, i) ...
...
return 0;
```

```
/* Control comes here from access
if it does the goto. */
failure:
    return -1;
}
```

要在嵌套函数定义之前声明它，请使用 auto（对于函数声明而言否则无意义；参见第 20.10 节 [auto and register]，第 126 页）。例如，

```
bar (int *array, int offset, int size)
{
    auto int access (int *, int);
    ...
    ... access (array, i) ...
    ...
    int access (int *array, int index)
    {
    ...
    }
    ...
}
```

## 22.7.4 内联函数定义

要将函数声明为内联，请在其定义中使用 inline 关键字。下面是一个简单的函数，它接受指向 int 的指针并递增其中存储的整数——该函数被声明为内联。

```
struct list
{
    struct list *first, *second;
};
```

```
inline struct list *
list_first (struct list *p)
{
    return p->first;
}
```

```
inline struct list *
list_second (struct list *p)
{
    return p->second;
}
```

优化编译可以将内联函数的函数体替换为对它的任何调用。这称为对函数进行 *内联*。它使包含调用的代码运行得更快，如果内联函数较小，则速度提升显著。

下面是一个使用 `list_second` 的函数：

```
int
pairlist_length (struct list *l)
{
  int length = 0;
  while (1)
  {
    length++;
    l = list_second (l);
  }
  return length;
}
```

将 `list_second` 的代码替换到 `pairlist_length` 的定义中，实际上会得到以下代码：

```
int
pairlist_length (struct list *l)
{
  int length = 0;
  while (1)
  {
    length++;
    l = l->second;
  }
  return length;
}
```

由于 `list_second` 的定义没有说明 `extern` 或 `static`，该定义仅用于内联。它不会生成可在运行时调用的代码。如果函数的所有调用都未被内联，则另一个模块中必须有同名函数的定义供其调用。

向内联函数定义添加 `static` 意味着该函数定义仅限于此编译模块。此外，如果有未被内联的调用，则在必要时会生成运行时代码。如果所有调用都被内联，则函数定义不会生成运行时代码，但你可以使用选项 `-fkeep-inline-functions` 强制生成运行时代码。

同时指定 `extern` 和 `inline` 意味着该函数是外部的，并生成运行时代码以供其他单独编译的模块调用，同时也支持内联。你可以在其他模块中将函数定义为不带 `extern` 的 `inline`，以便对这些模块中同一函数的调用进行内联。

为什么有些调用不会被内联？首先，内联是一种优化，因此非优化编译不会进行内联。

出于技术原因，某些调用无法被内联。此外，函数定义中的某些用法会使其不适合内联替换。这些用法包括：可变参数函数、使用 alloca、使用计算 goto（参见第 21.14 节 [Labels as Values]，第 116 页）以及使用非局部 goto。选项 -Winline 会在标记为 inline 的函数不适合内联时请求警告。警告会说明是什么障碍使其不适合。

仅仅因为一个调用可以被内联，并不意味着它应该被内联。GNU C 编译器会权衡成本和收益，以决定内联特定调用是否有利。

你可以通过为函数指定 'always_inline' 属性，强制对给定函数的所有可内联调用进行内联，即使在非优化编译中也是如此，如下所示：

```
/* Prototype. */
inline void foo (const char *)__attribute__((always_inline));
```

这是 GNU C 扩展。参见附录 D [Attributes]，第 221 页。

在编译器可以确定这样做正确且可取的特殊情况下，即使未声明为 inline，函数调用也可能被内联。例如，当静态函数仅被调用一次时，它很可能会被内联。使用 -flto（链接时优化）时，任何函数都可能被内联。要绝对防止特定函数被内联，请在函数定义中指定 __attribute__((__noinline__))。

## 22.8 已过时的函数特性

函数定义的这些特性在旧程序中仍在使用，但你今天不应该这样编写代码。如果你刚开始学习 C，可以跳过本节。

### 22.8.1 较旧的 GNU C 内联

在 GCC 5 版本之前，GNU C 对内联函数的规范将函数定义上的 extern inline 定义为对其调用进行内联但不生成可在运行时调用的函数代码。相比之下，不带 extern 的 inline 指定为函数生成运行时代码。实际上，ISO 不兼容地颠倒了这两种情况的含义。我们在 GCC 5 版本中更改了 GCC 以采用 ISO 规范。

许多程序仍然使用具有先前 GNU C 含义的这些情况。你可以使用选项 -fgnu89-inline 指定使用这些含义。你也可以使用 __attribute__ ((gnu_inline)) 为单个函数指定此含义。示例如下：

```
inline __attribute__ ((gnu_inline))
int
inc (int *a)
{
  (*a)++;
}
```

### 22.8.2 旧式函数定义

C 语法传统上允许在函数声明中省略数据类型，前提是它指定了存储类或限定符。然后类型默认为 int。例如：

```
static foo (double x);
```

这会将返回类型默认为 int。这是不良做法；如果你看到，请修复它。

旧式（或“K&R”）函数定义是 20 世纪 80 年代编写函数定义的方式。它如下所示：

```
rettype
function (parmnames)
    parm_declarations
{
    body
}
```

在 parmnames 中，仅列出参数名称，用逗号分隔。然后 parm_declarations 声明它们的数据类型；这些声明看起来就像变量声明。如果参数在 parmnames 中列出但没有声明，则它会被隐式声明为 int。

如今没有理由以这种方式编写定义，但在旧的 GNU 程序中仍能看到它们。

旧式可变参数函数定义如下所示：

```
#include <varargs.h>

int
add_multiple_values (va_alist)
    va_dcl
{
    int argcount;
    int counter, total = 0;

    /* Declare a variable of type va_list. */
    va_list argptr;

    /* Initialize that variable. */
    va_start (argptr);

    /* Get the first argument (fixed). */
    argcount = va_arg (argptr, int);

    for (counter = 0; counter < argcount; counter++)
    { /* Get the next additional argument. */
        total += va_arg (argptr, int);
    }

    /* End use of the argptr variable. */
    va_end (argptr);

    return total;
}
```

请注意，旧式可变参数函数定义没有固定参数变量；所有参数都必须使用 `va_arg` 获取。

## 23 兼容类型

在 C 中，只有当两个声明指定 *兼容* 类型时，重复声明函数或变量才是有效的。此外，某些指针操作要求操作数具有兼容的目标类型。

在 C 中，两种不同的原始类型永远不兼容。对于定义的类型 *struct*、*union* 和 *enum* 也是如此：两个单独定义的类型除非以完全相同的方式定义，否则不兼容。

但是，有少数几种情况不同类型可以兼容：

- 每种枚举类型都与某个整数类型兼容。在 GNU C 中，整数类型的选择取决于最大的枚举值。
- 如果元素类型兼容且大小（当指定时）匹配，则数组类型兼容。
- 如果指针目标类型兼容，则指针类型兼容。
- 如果返回类型兼容且参数类型逐个兼容，则指定参数类型的函数类型兼容。此外，它们必须都一致是否使用 ... 来允许额外参数。
- 如果返回类型兼容，则不指定参数类型的函数类型兼容。
- 如果返回类型兼容且指定的参数类型未受参数提升影响（参见第 24.3 节 [Argument Promotions]，第 155 页），则指定参数类型的函数类型与省略参数类型的函数类型兼容。

为了使类型兼容，它们必须在类型限定符上一致。因此，*const int* 和 *int* 不兼容。由此可知，*const int** 和 *int** 也不兼容（它们是指向不兼容类型的指针）。

如果两种类型在忽略限定符的情况下兼容，我们称它们为 *近乎兼容*。（如果它们是数组类型，我们忽略元素类型上的限定符。）如果指针的目标类型近乎兼容，则指针比较是有效的。同样，条件表达式的两个分支可以是指向近乎兼容目标类型的指针。

如果两种类型在忽略限定符的情况下兼容，并且第一种类型具有第二种类型的所有限定符，则我们说第一种类型与第二种类型 *向上兼容*。指针赋值要求被赋值指针的目标类型与右操作数（新值）的目标类型向上兼容。


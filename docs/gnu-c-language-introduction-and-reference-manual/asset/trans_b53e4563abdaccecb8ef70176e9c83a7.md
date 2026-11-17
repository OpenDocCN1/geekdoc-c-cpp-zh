
最内层循环。这意味着连续访问会访问连续的内存位置，从而优化处理器内存缓存的使用。例如：

```
int total = 0;
float average;

for (int state = 0; state < NSTATES; ++state)
{
  for (int year = 0; year < nyears; ++year)
  {
    total += statepop[state][year];
  }
}
average = total / nyears;
```

C 对多维数组的布局与 Fortran 的布局不同。在 Fortran 中，多维数组不是数组的数组；相反，多维数组是一种原始特性，且第一个索引在连续内存位置之间变化最快。因此，C 中 50x114 数组的内存布局与 Fortran 中 114x50 数组的内存布局相匹配。

## 16.8 构造数组值

你可以通过将元素写在花括号内，并在其前加上带括号的数组类型说明符来构造数组。无需指定数组长度，因为元素数量决定了长度。构造函数如下所示：

```
(eltype[]) { elements };
```

下面是一个示例，它构造一个字符串指针数组：

```
(char *[]) { "x", "y", "z" };
```

其效果等同于使用相同的初始化器声明一个数组，如下所示：

```
char array[] = { "x", "y", "z" };
```

然后使用该数组。

如果所有元素都是简单常量表达式，或由其组成，则复合字面量可以强制转换为指向其第零个元素的指针，并用于初始化文件作用域变量（参见第 20.6 节 [文件作用域变量]，第 124 页），如下所示：

```
char ***foo = (char **) { "x", "y", "z" };
```

foo 的数据类型是 char **，这是一种指针类型，而不是数组类型。该声明等同于定义然后使用数组类型变量：

```
char *nameless_array[] = { "x", "y", "z" };
```

```
char **foo = &nameless_array[0];
```

## 16.9 可变长度数组

在 GNU C 中，你可以像声明其他数组一样声明可变长度数组，但其长度不是常量表达式。存储在声明点分配，并在包含声明的块作用域退出时释放。例如：

```
#include <stdio.h> /* Defines FILE. */
#include <string.h> /* Declares str. */

FILE *
concat_fopen (char *s1, char *s2, char *mode)
{
  char str[strlen (s1) + strlen (s2) + 1];
  strcpy (str, s1);
  strcat (str, s2);
  return fopen (str, mode);
}
```

（这使用了一些标准库函数；请参见《GNU C 库参考手册》中的“字符串和数组实用程序”章节。）

数组长度在存储分配时只计算一次，并为数组的作用域记住，以防它在 `sizeof` 中使用。

**警告**：如果大小可能非常大（超过 100,000），或在递归函数中，请不要分配可变长度数组，因为这可能导致栈溢出。请改为动态分配数组（参见第 15.3 节 [动态内存分配]，第 76 页）。

跳出或跳出数组名称的作用域会释放存储。不允许跳入作用域；这会给出错误消息。

你也可以将可变长度数组用作函数参数：

```
struct entry
tester (int len, char data[len][len])
{
  ...
}
```

通常，使用数组类型声明的函数参数实际上是指向已存在数组的指针。调用函数不会分配数组，因此使用此结构没有特别的栈溢出危险。

要先传递数组再传递长度，请在函数参数列表中使用前置声明（另一种 GNU 扩展）。例如，

```
struct entry
tester (int len; char data[len][len], int len)
{
  ...
}
```

分号前的 `int len` 是一个 _参数前置声明_，其目的是在解析 `data` 的声明时使名称 `len` 已知。

你可以在参数列表中编写任意数量的此类参数前置声明。它们可以用逗号或分号分隔，但最后一个必须以分号结尾，后面跟着“真实”的参数声明。每个前置声明必须在参数名和数据类型上与“真实”声明匹配。ISO C11 不支持参数前置声明。

## 17 枚举类型

一个 *枚举类型* 表示一组有限的整数值，每个值都有一个名称。它实际上等效于原始整数类型。

假设我们有一个要存储在整数变量中的可能情绪状态列表。我们可以使用枚举为这些备选值命名：

```
enum emotion_state { neutral, happy, sad, worried,
  calm, nervous };
```

（别管这是一种对情绪状态进行分类的简单方法；这只是一个代码示例。）

枚举内部的名称称为 *枚举常量*。枚举类型将它们定义为常量，其值为连续整数；*neutral* 是 0，*happy* 是 1，*sad* 是 2，依此类推。或者，你可以像这样显式指定枚举常量的值：

```
enum emotion_state { neutral = 2, happy = 5,
  sad = 20, worried = 10,
  calm = -5, nervous = -300 };
```

每个未指定值的枚举常量将获得值零（如果它在开头）或下一个连续整数。

```
/* neutral is 0 by default,
   and worried is 21 by default. */
enum emotion_state { neutral,
    happy = 5, sad = 20, worried,
    calm = -5, nervous = -300 };
```

如果枚举常量已过时，你可以通过在枚举常量的声明中包含属性来指定使用它应产生警告。带有此属性的 *happy* 如下所示：

```
happy __attribute__ ((deprecated ("Impossible under plutocratic rule"))) = 5,
```

请参见附录 D [属性]，第 221 页。

你可以使用枚举类型声明变量：

```
enum emotion_state feelings_now;
```

在 C 代码本身中，这等同于声明变量 *int*。（如果所有枚举值都是正数，则等效于 *unsigned int*。）但是，使用枚举类型声明在调试方面有优势，因为 GDB 知道应使用相应名称显示变量的当前值。如果变量的类型是 *int*，GDB 只能将值显示为数字。

跟在 *enum* 后面的标识符称为 *类型标签*，因为它区分不同的枚举类型。类型标签在单独的名称空间中，并且像 C 中大多数其他名称一样属于作用域。有关说明，请参见第 15.21 节 [类型标签]，第 88 页。

你可以像结构体或联合体类型标签一样预声明 *enum* 类型标签，如下所示：

```
enum foo;
```

在完成定义之前，枚举类型是不完整的。

你可以选择在枚举值列表末尾包含一个尾随逗号：

```
enum emotion_state { neutral, happy, sad, worried,
 calm, nervous };
```

这在某些宏定义中很有用，因为它使你能够在不知道哪个是最后一个的情况下组装枚举常量列表。额外的逗号绝不会改变枚举的含义。

## 18 定义 typedef 名称

你可以将数据类型关键字定义为任何类型的别名，然后在语法上像使用内置类型关键字（如 `int`）一样使用该别名。你使用 `typedef` 来完成此操作，因此这些别名也称为 *typedef 名称*。

`typedef` 后面跟着看起来就像变量声明的文本，但它不是声明变量，而是定义数据类型关键字。

下面是如何将 `fooptr` 定义为类型 `struct foo *` 的 typedef 别名，然后声明 `x` 和 `y` 为该类型的变量：

```
typedef struct foo *fooptr;
```

```
fooptr x, y;
```

该声明等同于以下声明：

```
struct foo *x, *y;
```

你可以为任何类型定义 typedef 别名。例如，这使 `frobcount` 成为类型 `int` 的别名：

```
typedef int frobcount;
```

这并不定义与 `int` 不同的新类型。相反，`frobcount` 是类型 `int` 的另一个名称。一旦变量被声明，声明使用哪个名称就无关紧要了。

但是，`frobcount` 和 `int` 之间存在语法差异：typedef 名称不能与 `signed`、`unsigned`、`long` 或 `short` 一起使用。它必须独自指定类型。因此你不能这样写：

```
unsigned frobcount f1; /* Error! */
```

但你可以这样写：

```
typedef unsigned int unsigned_frobcount;
```

```
unsigned_frobcount f1;
```

换句话说，typedef 名称不是 *关键字*（如 `int`）的别名。它代表一个 *类型*，该类型可以是 `int` 类型。

typedef 名称与函数和变量在同一名称空间中，因此你不能为 typedef 和函数，或 typedef 和变量使用相同的名称。当 typedef 在代码块内声明时，它仅在该块内有效。

**警告**：避免定义以 `'_t'` 结尾的 typedef 名称，因为其中许多都有标准含义。

你可以将 typedef 名称重新定义为与其首次定义完全相同的类型，但不能将 typedef 名称重新定义为不同的类型，即使两种类型兼容。例如，这是有效的：

```
typedef int frobcount;
typedef int frobzcount;
typedef frobcount frozcount;
typedef frozcount frobcount;
```
